# Habitudes · 03 — Code de la couche métier

Erik Mora León · M1 Sciences cognitives · Développement logiciel

- [`activity_controller.py`](#doc-004)
- [`controller.py`](#doc-005)
- [`errors.py`](#doc-006)
- [`lifecycle_controller.py`](#doc-007)
- [`models.py`](#doc-008)
- [`progression_controller.py`](#doc-009)
- [`reminder_controller.py`](#doc-010)
- [`repository.py`](#doc-011)
- [`structure_controller.py`](#doc-012)

---

<a id="doc-004"></a>

# activity_controller.py

Fichier source · `03_Couche_metier/activity_controller.py`

```python
from calendar import monthrange
from datetime import date, datetime, time, timedelta, timezone
from uuid import UUID
from zoneinfo import ZoneInfo

from fastapi.encoders import jsonable_encoder

from . import progression_controller as xp
from .controller import Context
from .errors import DomainError, conflict, invalid
from .models import ActivityWindow, CreditWindow, Habit, LogChange, LogInput, LogOperation, Occurrence, StepLog

EDIT_WINDOW = timedelta(days=7)
PLANNING_DAYS = 7


def local_instant(day: date, at: time, zone: ZoneInfo) -> datetime:
    # A UTC round trip detects gaps, and fold=0 selects the first repeated time.
    local = datetime.combine(day, at)
    while True:
        instant = local.replace(tzinfo=zone, fold=0).astimezone(timezone.utc)
        if instant.astimezone(zone).replace(tzinfo=None) == local:
            return instant
        local = local.replace(second=0, microsecond=0) + timedelta(minutes=1)


def configuration_for(habit: Habit, day: date):
    return max((item for item in habit.schedules if item.schedule.effective_date <= day),
               key=lambda item: (item.schedule.effective_date, item.schedule.version),
               default=habit.schedules[0])


def successful(occurrence: Occurrence) -> bool:
    if occurrence.habit_type == "reduce":
        return occurrence.outcome in {"avoided_completely", "reduced_partially"}
    first = occurrence.steps.get(occurrence.configuration.steps[0].id)
    return first is not None and first.status == "completed"


def has_activity(occurrence: Occurrence) -> bool:
    return bool(occurrence.steps or occurrence.outcome)


def can_log(ctx: Context, occurrence: Occurrence) -> bool:
    return (occurrence.cancelled_at is None and occurrence.opens_at <= ctx.now <= occurrence.closes_at
            and (has_activity(occurrence) or bool(ctx.active_paths(occurrence.habit_id)[1])))


def status(ctx: Context, occurrence: Occurrence) -> str:
    if occurrence.cancelled_at is not None and not has_activity(occurrence):
        return "cancelled"
    if occurrence.habit_type == "reduce":
        return occurrence.outcome or ("expired" if ctx.now > occurrence.closes_at else "pending")
    if successful(occurrence):
        if all(step.id in occurrence.steps and occurrence.steps[step.id].status == "completed"
               for step in occurrence.configuration.steps):
            return "completed"
        return "minimum_success"
    first = occurrence.steps.get(occurrence.configuration.steps[0].id)
    if first and first.status == "not_completed":
        return "not_completed"
    if ctx.now > occurrence.closes_at:
        return "expired"
    return "in_progress" if has_activity(occurrence) else "pending"


def sort_key(occurrence: Occurrence):
    return occurrence.scheduled_date, occurrence.scheduled_at or occurrence.opens_at, occurrence.id


def credit_at(ctx: Context, habit_id: UUID, moment: datetime):
    windows = ctx.records.credit_history.get(habit_id, [])
    return next((entry for entry in reversed(windows) if entry.starts_at <= moment), None)


def new_occurrence(ctx: Context, habit: Habit, config, day: date, scheduled_at: datetime | None,
                   *, action_at: datetime | None = None):
    zone = ZoneInfo(config.schedule.time_zone)
    goals, identities = ctx.active_paths(habit.id)
    midnight = local_instant(day, time.min, zone)
    closing_base = scheduled_at or local_instant(day + timedelta(days=1), time.min, zone)
    reference = action_at or scheduled_at or midnight
    credit = credit_at(ctx, habit.id, reference)
    occurrence = Occurrence(
        habit_id=habit.id, habit_type=habit.type, configuration=config,
        scheduled_date=day, scheduled_at=scheduled_at, opens_at=midnight,
        closes_at=closing_base + EDIT_WINDOW, spontaneous=action_at is not None,
        goal_ids=credit.goal_ids if credit else goals, identity_ids=credit.identity_ids if credit else identities,
        scale_version=credit.scale_version if credit else max(ctx.records.scales),
    )
    ctx.records.occurrences[occurrence.id] = occurrence
    return occurrence


def settle_expired(ctx: Context):
    for habit_id in ctx.records.habits:
        occurrences = sorted((item for item in ctx.records.occurrences.values()
                              if item.habit_id == habit_id and not item.spontaneous), key=sort_key)
        misses = 0
        for occurrence in occurrences:
            if occurrence.cancelled_at is not None or not occurrence.penalty_eligible:
                misses = 0
                continue
            if occurrence.closes_at >= ctx.now:
                break
            if successful(occurrence):
                misses = 0
            else:
                misses += 1
                if misses >= 2 and not occurrence.settled:
                    scale = ctx.records.scales[occurrence.scale_version]
                    xp.record(ctx, occurrence, key=f"miss:{occurrence.id}", amount=-(scale.first_step // 2),
                              reason="missed_occurrence", action_at=occurrence.scheduled_at or occurrence.opens_at)
            occurrence.settled = True


def refresh(ctx: Context):
    active = ctx.active_habits()
    for habit_id, habit in ctx.records.habits.items():
        windows = ctx.records.activity_windows.setdefault(habit_id, [])
        credits = ctx.records.credit_history.setdefault(habit_id, [])
        goals, identities = ctx.active_paths(habit_id)
        scale_version = max(ctx.records.scales)
        if not credits or (credits[-1].goal_ids, credits[-1].identity_ids, credits[-1].scale_version) != (
            goals, identities, scale_version
        ):
            credits.append(CreditWindow(starts_at=ctx.now, goal_ids=goals, identity_ids=identities,
                                        scale_version=scale_version))
        is_open = bool(windows and windows[-1].ends_at is None)
        matches = [o for o in ctx.records.occurrences.values() if o.habit_id == habit_id and o.cancelled_at is None]
        if habit_id not in active:
            if is_open:
                windows[-1].ends_at = ctx.now
                for item in matches:
                    if item.closes_at >= ctx.now:
                        if not has_activity(item):
                            item.cancelled_at = ctx.now
                            item.cancellation_reason = "inactive"
                        item.penalty_eligible = False
            continue
        if not is_open:
            windows.append(ActivityWindow(starts_at=ctx.now))
        window = windows[-1]
        started = window.starts_at
        resume_day = window.planned_through + timedelta(days=1) if window.planned_through else ctx.today
        first = min(ctx.today, resume_day)
        through = ctx.today + timedelta(days=PLANNING_DAYS - 1)
        for offset in range((through - first).days + 1):
            day = first + timedelta(days=offset)
            config = configuration_for(habit, day)
            schedule = config.schedule
            day_items = [item for item in matches if item.scheduled_date == day and not item.spontaneous]
            planned = []
            if schedule.frequency == "daily" or (schedule.frequency == "weekly" and day.weekday() in schedule.weekdays):
                planned = [local_instant(day, at, ZoneInfo(schedule.time_zone)) for at in schedule.times] or [None]
            for item in day_items:
                if has_activity(item):
                    continue
                if item.scheduled_at not in planned or item.configuration.schedule.version != schedule.version:
                    item.cancelled_at = ctx.now
                    item.cancellation_reason = "rescheduled"
                elif item.scheduled_at is None or item.scheduled_at >= ctx.now:
                    item.goal_ids = goals
                    item.identity_ids = identities
            frozen = [item for item in day_items if has_activity(item)]
            retained = {item.scheduled_at for item in day_items if item.cancelled_at is None}
            free_slots = len(set(planned)) - len(retained)
            # Logged slots that move after an edit retain their original time and occupy capacity.
            reordered = list(dict.fromkeys(planned))
            for instant in reordered:
                if free_slots <= 0:
                    break
                if instant is not None and instant < started:
                    continue
                if instant in retained:
                    continue
                if instant is not None and instant < ctx.now and day == ctx.today and frozen:
                    continue
                new_occurrence(ctx, habit, config, day, instant)
                free_slots -= 1
        window.planned_through = through
    settle_expired(ctx)


def occurrence_details(ctx: Context, occurrence: Occurrence):
    return {
        **occurrence.model_dump(exclude={"settled", "reward_basis"}),
        "status": status(ctx, occurrence),
        "logging_available": can_log(ctx, occurrence),
        "confirmed_xp": sum(event.effective for event in xp.source_events(ctx, occurrence)),
        "xp_provisional": ctx.now <= occurrence.closes_at,
    }


def get_occurrence(ctx: Context, occurrence_id: UUID):
    occurrence = ctx.records.occurrences.get(occurrence_id)
    if occurrence is None:
        raise DomainError(404, "Occurrence not found")
    return occurrence


def schedule_details(ctx: Context, habit_id: UUID):
    habit = ctx.get("habits", habit_id)
    refresh(ctx)
    config = configuration_for(habit, ctx.today)
    upcoming = [item for item in ctx.records.occurrences.values() if item.habit_id == habit_id
                and item.scheduled_date >= ctx.today and item.cancelled_at is None and not item.spontaneous]
    return {"schedule": config.schedule, "upcoming": sorted(upcoming, key=sort_key)}


def today(ctx: Context):
    refresh(ctx)
    occurrences = sorted(ctx.records.occurrences.values(), key=sort_key)
    items = [occurrence_details(ctx, o) for o in occurrences
             if o.scheduled_date == ctx.today and (o.cancelled_at is None or has_activity(o))]
    earlier = [occurrence_details(ctx, o) for o in occurrences if o.scheduled_date < ctx.today and can_log(ctx, o)]
    return {"date": ctx.today, "occurrences": items, "earlier_editable": earlier,
            "setup_state": "ready" if ctx.active_habits() else "setup_required", "progress": xp.summary(ctx)}


def calendar(ctx: Context, month: str, selected: date | None, habit_id: UUID | None):
    if habit_id is not None:
        ctx.get("habits", habit_id)
    try:
        start = date.fromisoformat(month + "-01")
        end = start.replace(day=monthrange(start.year, start.month)[1])
    except ValueError as exc:
        raise invalid("month", "Use a valid YYYY-MM month") from exc
    selected = selected or (ctx.today if start <= ctx.today <= end else start)
    if not start <= selected <= end:
        raise invalid("date", "Select a day in the requested month")
    refresh(ctx)
    indicators: dict[date, dict[str, int]] = {}
    items: dict[UUID, dict] = {}
    for occurrence in sorted(ctx.records.occurrences.values(), key=sort_key):
        if habit_id is not None and occurrence.habit_id != habit_id:
            continue
        zone = ZoneInfo(occurrence.configuration.schedule.time_zone)
        dates = {log.action_at.astimezone(zone).date() for log in occurrence.steps.values()}
        if occurrence.outcome_at is not None:
            dates.add(occurrence.outcome_at.astimezone(zone).date())
        if not dates and status(ctx, occurrence) == "expired":
            dates.add(occurrence.scheduled_date)
        for day in dates:
            if start <= day <= end:
                labels = indicators.setdefault(day, {})
                label = status(ctx, occurrence)
                labels[label] = labels.get(label, 0) + 1
        if selected in dates or (selected == occurrence.scheduled_date and occurrence.cancelled_at is None):
            items[occurrence.id] = occurrence_details(ctx, occurrence)
    return {"month": month, "date": selected, "indicators": indicators, "occurrences": list(items.values())}


def active_at(ctx: Context, habit_id: UUID, moment: datetime) -> bool:
    return any(window.starts_at <= moment and (window.ends_at is None or moment < window.ends_at)
               for window in ctx.records.activity_windows.get(habit_id, []))


def spontaneous(ctx: Context, habit_id: UUID, action_at: datetime):
    habit = ctx.get("habits", habit_id)
    refresh(ctx)
    if action_at > ctx.now or action_at < ctx.now - EDIT_WINDOW:
        raise invalid("action_at", "Choose a past action within the last seven days")
    if not active_at(ctx, habit_id, action_at) or not ctx.active_paths(habit_id)[1]:
        raise conflict("This habit was inactive at the time of the action")
    day = action_at.astimezone(ctx.zone).date()
    config = configuration_for(habit, day)
    candidates = sorted([item for item in ctx.records.occurrences.values() if item.habit_id == habit_id
                         and item.scheduled_date == day and item.cancelled_at is None], key=sort_key)
    if habit.type == "reduce" and candidates:
        return occurrence_details(ctx, candidates[0])
    pending = next((item for item in candidates if not item.spontaneous and not has_activity(item)
                    and can_log(ctx, item)), None)
    if pending:
        return occurrence_details(ctx, pending)
    return occurrence_details(ctx, new_occurrence(ctx, habit, config, day, None, action_at=action_at))


def log(ctx: Context, occurrence_id: UUID, data: LogInput):
    previous = ctx.records.operations.get(data.operation_id)
    outcome_supplied = "outcome" in data.model_fields_set
    if previous:
        if (previous.occurrence_id != occurrence_id or previous.request != data
                or previous.outcome_supplied != outcome_supplied):
            raise conflict("This operation ID has already been used for different data", "operation_id")
        return previous.result
    refresh(ctx)
    occurrence = get_occurrence(ctx, occurrence_id)
    recorded_times = [step.action_at for step in occurrence.steps.values()]
    if occurrence.outcome_at is not None:
        recorded_times.append(occurrence.outcome_at)
    correction_at = min(recorded_times, default=ctx.now)
    if ctx.now <= occurrence.closes_at and ctx.active_paths(occurrence.habit_id)[1]:
        correction_at = ctx.now
    action = (data.action_at or correction_at).astimezone(timezone.utc)
    if data.saved_locally_at is not None and data.action_at is None:
        raise invalid("action_at", "A replay must include the original action time")
    if action > ctx.now or action < occurrence.opens_at or action > occurrence.closes_at:
        raise invalid("action_at", "The action time falls outside the occurrence's recording window")
    saved = data.saved_locally_at
    if saved and not action <= saved <= min(occurrence.closes_at, ctx.now):
        raise invalid("saved_locally_at", "Save time must follow the action and be within the recording window")
    if ctx.now > occurrence.closes_at and (not saved or ctx.now > occurrence.closes_at + EDIT_WINDOW):
        raise conflict("The recording window has closed")
    if not saved and data.action_at is not None and action < ctx.now - EDIT_WINDOW:
        raise invalid("action_at", "Choose a past action within the last seven days")
    if occurrence.cancelled_at and (not saved or action >= occurrence.cancelled_at):
        raise conflict("This cancelled occurrence needs review")
    # Confirmed activity can be corrected after archiving, within the original window.
    using_confirmed_action = bool(recorded_times and data.action_at is None and action in recorded_times)
    if not active_at(ctx, occurrence.habit_id, action) and not using_confirmed_action:
        raise conflict("The habit was inactive when the action occurred")
    if occurrence.habit_type == "reduce":
        if data.steps:
            raise invalid("steps", "A reduction habit takes a daily outcome")
    elif outcome_supplied and data.outcome is not None:
        raise invalid("outcome", "A build habit takes step statuses")
    permitted = {step.id for step in occurrence.configuration.steps}
    if not data.steps.keys() <= permitted:
        raise invalid("steps", "One or more steps do not belong to this occurrence")
    if not has_activity(occurrence) and (any(data.steps.values()) or data.outcome):
        credit = credit_at(ctx, occurrence.habit_id, min(action, occurrence.scheduled_at or action))
        if credit and credit.identity_ids:
            occurrence.goal_ids = credit.goal_ids
            occurrence.identity_ids = credit.identity_ids
            occurrence.scale_version = credit.scale_version
    step_changes = {key: value for key, value in data.steps.items() if value is not None or key in occurrence.steps}
    outcome_changed = occurrence.habit_type == "reduce" and outcome_supplied and (
        data.outcome is not None or occurrence.outcome is not None
    )
    if step_changes or outcome_changed:
        occurrence.changes.append(LogChange(
            operation_id=data.operation_id, previous_steps=occurrence.steps.copy(),
            previous_outcome=occurrence.outcome, previous_outcome_at=occurrence.outcome_at,
            action_at=action, confirmed_at=ctx.now, saved_locally_at=saved,
        ))
    for key, value in step_changes.items():
        if value is None:
            occurrence.steps.pop(key, None)
        else:
            original = occurrence.steps.get(key)
            timestamp = original.action_at if original and data.action_at is None else action
            occurrence.steps[key] = StepLog(status=value, action_at=timestamp, confirmed_at=ctx.now)
    if outcome_changed:
        occurrence.outcome = data.outcome
        occurrence.outcome_at = ((occurrence.outcome_at or action) if data.action_at is None else action) if data.outcome else None
    xp.reward(ctx, occurrence, data.operation_id, action)
    result = jsonable_encoder(occurrence_details(ctx, occurrence))
    ctx.records.operations[data.operation_id] = LogOperation(
        occurrence_id=occurrence_id, request=data, result=result, outcome_supplied=outcome_supplied,
    )
    return result
```

---

<a id="doc-005"></a>

# controller.py

Fichier source · `03_Couche_metier/controller.py`

```python
from dataclasses import dataclass
from datetime import datetime
from uuid import UUID
from zoneinfo import ZoneInfo

from .errors import DomainError, conflict
from .models import ProfileRecords, Resource


@dataclass(frozen=True)
class Context:
    records: ProfileRecords
    now: datetime

    @property
    def zone(self):
        return ZoneInfo(self.records.profile.time_zone)

    @property
    def today(self):
        return self.now.astimezone(self.zone).date()

    def get(self, resource: Resource, entity_id: UUID):
        item = getattr(self.records, resource).get(entity_id)
        if item is None:
            raise DomainError(404, "Resource not found")
        return item

    def editable(self, resource: Resource, entity_id: UUID):
        item = self.get(resource, entity_id)
        if item.status == "archived":
            raise conflict("Restore this resource before editing it")
        return item

    def identities_for(self, goal_id: UUID) -> list[UUID]:
        return [link.identity_id for link in self.records.identity_goals if link.goal_id == goal_id]

    def goals_for(self, habit_id: UUID) -> list[UUID]:
        return [link.goal_id for link in self.records.goal_habits if link.habit_id == habit_id]

    def active_paths(self, habit_id: UUID) -> tuple[list[UUID], list[UUID]]:
        if self.records.habits[habit_id].status != "active":
            return [], []
        goals, identities = set(), set()
        for goal_id in self.goals_for(habit_id):
            if self.records.goals[goal_id].status != "active":
                continue
            for identity_id in self.identities_for(goal_id):
                if self.records.identities[identity_id].status == "active":
                    goals.add(goal_id)
                    identities.add(identity_id)
        return sorted(goals), sorted(identities)

    def active_habits(self) -> set[UUID]:
        return {habit_id for habit_id in self.records.habits if self.active_paths(habit_id)[1]}
```

---

<a id="doc-006"></a>

# errors.py

Fichier source · `03_Couche_metier/errors.py`

```python
class DomainError(Exception):
    def __init__(self, status: int, message: str, field: str | None = None):
        self.status = status
        self.message = message
        self.field = field


def invalid(field: str, message: str) -> DomainError:
    return DomainError(422, message, field)


def conflict(message: str, field: str | None = None) -> DomainError:
    return DomainError(409, message, field)
```

---

<a id="doc-007"></a>

# lifecycle_controller.py

Fichier source · `03_Couche_metier/lifecycle_controller.py`

```python
from uuid import UUID

from . import activity_controller as activity
from .controller import Context
from .errors import conflict
from .models import ArchiveState, LifecycleChange, Resource, Status


def tree(ctx: Context, identity_id: UUID | None, include_inactive: bool):
    if identity_id is not None:
        ctx.get("identities", identity_id)
    result = []
    for identity in ctx.records.identities.values():
        if (identity_id is not None and identity.id != identity_id) or (
            not include_inactive and identity.status != "active"
        ):
            continue
        goals = []
        for goal in ctx.records.goals.values():
            if (not include_inactive and goal.status != "active") or identity.id not in ctx.identities_for(goal.id):
                continue
            habits = [{
                **habit.model_dump(),
                "steps": activity.configuration_for(habit, ctx.today).steps,
                "effective_active": bool(ctx.active_paths(habit.id)[1]),
            } for habit in ctx.records.habits.values()
                if (include_inactive or habit.status == "active") and goal.id in ctx.goals_for(habit.id)]
            goals.append({**goal.model_dump(), "habits": habits})
        result.append({**identity.model_dump(), "goals": goals})
    return result


def archives(ctx: Context):
    return {resource: [
        {**item.model_dump(), **ctx.records.archives[item.id].model_dump(),
         "detail_url": f"/api/v1/{resource}/{item.id}",
         "xp_history_url": f"/api/v1/xp-events?scope={scope}&entity_id={item.id}"}
        for item in getattr(ctx.records, resource).values() if item.id in ctx.records.archives
    ] for resource, scope in (("identities", "identity"), ("goals", "goal"), ("habits", "habit"))}


def preview(ctx: Context, resource: Resource, entity_id: UUID):
    item = ctx.get(resource, entity_id)
    active = ctx.active_habits()
    previous = item.status
    item.status = "archived"
    try:
        affected = active - ctx.active_habits()
    finally:
        item.status = previous
    if resource == "identities":
        related = [link for link in ctx.records.identity_goals if link.identity_id == entity_id]
    elif resource == "goals":
        related = ([link for link in ctx.records.identity_goals if link.goal_id == entity_id]
                   + [link for link in ctx.records.goal_habits if link.goal_id == entity_id])
    else:
        related = [link for link in ctx.records.goal_habits if link.habit_id == entity_id]
    return {"id": entity_id, "status": previous, "affected_habit_ids": sorted(affected), "relationships": related}


def set_status(ctx: Context, resource: Resource, entity_id: UUID, status: Status):
    item = ctx.get(resource, entity_id)
    if item.status != status:
        activity.refresh(ctx)
        item.status = status
        ctx.records.lifecycle_history.append(LifecycleChange(
            resource=resource, entity_id=entity_id, changed_at=ctx.now, status=status,
        ))
        activity.refresh(ctx)
    return item


def archive(ctx: Context, resource: Resource, entity_id: UUID, expected: set[UUID] | None):
    item = ctx.get(resource, entity_id)
    if item.status == "archived":
        return item
    if expected is not None and set(preview(ctx, resource, entity_id)["affected_habit_ids"]) != expected:
        raise conflict("Archive impact changed. Review the preview and confirm again", "affected_habit_ids")
    ctx.records.archives[entity_id] = ArchiveState(previous_status=item.status, archived_at=ctx.now)
    return set_status(ctx, resource, entity_id, "archived")


def restore(ctx: Context, resource: Resource, entity_id: UUID):
    item = ctx.get(resource, entity_id)
    state = ctx.records.archives.pop(entity_id, None)
    if state is None:
        return item
    return set_status(ctx, resource, entity_id, state.previous_status)


def activate(ctx: Context, resource: Resource, entity_id: UUID):
    item = ctx.editable(resource, entity_id)
    if resource == "identities" and item.status != "active":
        goal_ids = {goal.id for goal in ctx.records.goals.values()
                    if goal.status == "active" and entity_id in ctx.identities_for(goal.id)}
        if not any(habit.status == "active" and goal_ids.intersection(ctx.goals_for(habit.id))
                   for habit in ctx.records.habits.values()):
            raise conflict("Add a configured habit to an active goal before activating this identity")
    return set_status(ctx, resource, entity_id, "active")


def suspend(ctx: Context, resource: Resource, entity_id: UUID):
    item = ctx.editable(resource, entity_id)
    if item.status == "under_development":
        raise conflict("Activate the identity before suspending it")
    return set_status(ctx, resource, entity_id, "suspended")
```

---

<a id="doc-008"></a>

# models.py

Fichier source · `03_Couche_metier/models.py`

```python
from datetime import date, datetime, time as LocalTime
from typing import Annotated, Literal
from uuid import UUID, uuid4

from pydantic import AwareDatetime, BaseModel, ConfigDict, Field, StringConstraints

Name = Annotated[str, StringConstraints(strip_whitespace=True, min_length=1, max_length=120)]
Difficulty = Annotated[int, Field(ge=1, le=5)]
Weekday = Annotated[int, Field(ge=0, le=6)]
Resource = Literal["identities", "goals", "habits"]
Scope = Literal["profile", "identity", "goal", "habit"]
HabitType = Literal["build", "reduce"]
StepStatus = Literal["completed", "partial", "not_completed"]
ReductionOutcome = Literal["avoided_completely", "reduced_partially", "not_avoided"]
Status = Literal["under_development", "active", "suspended", "archived"]


class Model(BaseModel):
    model_config = ConfigDict(extra="forbid")


class Profile(Model):
    id: UUID
    time_zone: str


class IdentityInput(Model):
    name: Name
    description: str = ""
    image: str | None = None
    emoji: str | None = None


class IdentityPatch(Model):
    name: Name | None = None
    description: str | None = None
    image: str | None = None
    emoji: str | None = None


class Identity(IdentityInput):
    id: UUID = Field(default_factory=uuid4)
    status: Status = "under_development"
    created_at: datetime | None = None


class GoalInput(Model):
    title: Name
    description: str = ""


class NewGoal(GoalInput):
    identity_id: UUID


class GoalPatch(Model):
    title: Name | None = None
    description: str | None = None


class Goal(GoalInput):
    id: UUID = Field(default_factory=uuid4)
    status: Status = "active"
    completed_at: datetime | None = None
    created_at: datetime | None = None


class StepInput(Model):
    label: Name
    duration_minutes: Annotated[float, Field(gt=0, allow_inf_nan=False)] | None = None
    difficulty: Difficulty = 1
    optional: bool = False


class HabitStep(StepInput):
    id: UUID = Field(default_factory=uuid4)
    position: int


class ScheduleInput(Model):
    frequency: Literal["unscheduled", "daily", "weekly"] = "unscheduled"
    weekdays: list[Weekday] = Field(default_factory=list)
    times: list[LocalTime] = Field(default_factory=list)


class HabitSchedule(ScheduleInput):
    version: int
    effective_date: date
    time_zone: str


class HabitInput(Model):
    title: Name
    description: str = ""
    type: HabitType
    behavior: Name | None = None
    steps: list[StepInput] = Field(default_factory=list)
    schedule: ScheduleInput = Field(default_factory=ScheduleInput)


class NewHabit(HabitInput):
    goal_id: UUID


class HabitPatch(Model):
    title: Name | None = None
    description: str | None = None
    type: HabitType | None = None
    behavior: Name | None = None
    steps: list[StepInput] | None = None
    schedule: ScheduleInput | None = None
    effective_date: date | None = None


class Habit(Model):
    id: UUID = Field(default_factory=uuid4)
    title: Name
    description: str
    type: HabitType
    behavior: Name | None
    status: Status = "active"
    schedules: list["Configuration"]
    created_at: datetime | None = None


class Configuration(Model):
    title: Name
    steps: list[HabitStep]
    schedule: HabitSchedule


class IdentityGoal(Model):
    identity_id: UUID
    goal_id: UUID


class GoalHabit(Model):
    goal_id: UUID
    habit_id: UUID


class LinkChange(Model):
    link: IdentityGoal | GoalHabit
    added: bool
    changed_at: datetime


class StepLog(Model):
    status: StepStatus
    action_at: datetime
    confirmed_at: datetime


class LogChange(Model):
    operation_id: UUID
    previous_steps: dict[UUID, StepLog]
    previous_outcome: ReductionOutcome | None
    previous_outcome_at: datetime | None = None
    action_at: datetime
    confirmed_at: datetime
    saved_locally_at: datetime | None = None


class Occurrence(Model):
    id: UUID = Field(default_factory=uuid4)
    habit_id: UUID
    habit_type: HabitType
    configuration: Configuration
    scheduled_date: date
    scheduled_at: datetime | None
    opens_at: datetime
    closes_at: datetime
    spontaneous: bool = False
    cancelled_at: datetime | None = None
    cancellation_reason: Literal["rescheduled", "inactive"] | None = None
    xp_eligible: bool = True
    penalty_eligible: bool = True
    goal_ids: list[UUID]
    identity_ids: list[UUID]
    scale_version: int = 1
    steps: dict[UUID, StepLog] = Field(default_factory=dict)
    outcome: ReductionOutcome | None = None
    outcome_at: datetime | None = None
    changes: list[LogChange] = Field(default_factory=list)
    settled: bool = False
    reward_basis: int = 0


class LogInput(Model):
    operation_id: UUID
    steps: dict[UUID, StepStatus | None] = Field(default_factory=dict)
    outcome: ReductionOutcome | None = None
    action_at: AwareDatetime | None = None
    saved_locally_at: AwareDatetime | None = None


class SpontaneousInput(Model):
    action_at: AwareDatetime


class LogOperation(Model):
    occurrence_id: UUID
    request: LogInput
    outcome_supplied: bool = False
    result: dict


class XPScale(Model):
    version: int = 1
    first_step: int = 10
    reduction_partial: int = 5
    additional: tuple[int, int, int, int, int] = (1, 2, 3, 4, 5)
    coefficients: dict[Scope, int] = Field(default_factory=lambda: {
        "habit": 50, "goal": 100, "identity": 200, "profile": 300,
    })


class XPEvent(Model):
    model_config = ConfigDict(extra="forbid", frozen=True)

    key: str
    occurrence_id: UUID
    habit_id: UUID
    scale_version: int
    theoretical: int
    effective: int
    reason: str
    cap_reason: str | None = None
    action_at: datetime
    confirmed_at: datetime
    allocations: dict[str, int]
    compensates: list[str] = Field(default_factory=list)


class XPAllocationState(Model):
    last_identity: UUID | None = None


class ProgressSummary(Model):
    scope: Scope
    entity_id: UUID | None
    balance: int
    level: int
    current_threshold: int
    next_threshold: int


class ReminderInput(Model):
    enabled: bool
    time: LocalTime | None = None


class ReminderPreference(ReminderInput):
    habit_id: UUID


class ArchiveState(Model):
    previous_status: Status
    archived_at: datetime


class ArchiveInput(Model):
    affected_habit_ids: set[UUID] | None = None


class LifecycleChange(Model):
    resource: Resource
    entity_id: UUID
    status: Status
    changed_at: datetime


class ActivityWindow(Model):
    starts_at: datetime
    ends_at: datetime | None = None
    planned_through: date | None = None


class CreditWindow(Model):
    starts_at: datetime
    goal_ids: list[UUID]
    identity_ids: list[UUID]
    scale_version: int


class IdentityDetails(Identity):
    goals: list[Goal]
    progress: ProgressSummary
    lifecycle_history: list[LifecycleChange]
    link_history: list[LinkChange]


class GoalDetails(Goal):
    identities: list[Identity]
    habits: list[Habit]
    progress: ProgressSummary
    lifecycle_history: list[LifecycleChange]
    link_history: list[LinkChange]


class HabitDetails(Habit):
    steps: list[HabitStep]
    schedule: HabitSchedule
    goals: list[Goal]
    effective_active: bool
    progress: ProgressSummary
    lifecycle_history: list[LifecycleChange]
    link_history: list[LinkChange]


class OccurrenceDetails(Occurrence):
    settled: bool = Field(default=False, exclude=True)
    reward_basis: int = Field(default=0, exclude=True)
    status: str
    logging_available: bool
    confirmed_xp: int
    xp_provisional: bool


class ScheduleDetails(Model):
    schedule: HabitSchedule
    upcoming: list[Occurrence]


class Today(Model):
    date: date
    occurrences: list[OccurrenceDetails]
    earlier_editable: list[OccurrenceDetails]
    setup_state: Literal["ready", "setup_required"]
    progress: ProgressSummary


class CalendarMonth(Model):
    month: str
    date: date
    indicators: dict[date, dict[str, int]]
    occurrences: list[OccurrenceDetails]


class XPHistory(Model):
    items: list[XPEvent]
    total: int
    offset: int
    limit: int


class ReminderDetails(Model):
    preference: ReminderPreference
    schedule: HabitSchedule
    effective_active: bool
    channel: Literal["in_app"]
    delivery_available: bool


class TreeHabit(Habit):
    steps: list[HabitStep]
    effective_active: bool


class TreeGoal(Goal):
    habits: list[TreeHabit]


class TreeIdentity(Identity):
    goals: list[TreeGoal]


class ArchivePreview(Model):
    id: UUID
    status: Status
    affected_habit_ids: list[UUID]
    relationships: list[IdentityGoal | GoalHabit]


class ProfileRecords(Model):
    profile: Profile
    identities: dict[UUID, Identity] = Field(default_factory=dict)
    goals: dict[UUID, Goal] = Field(default_factory=dict)
    habits: dict[UUID, Habit] = Field(default_factory=dict)
    identity_goals: list[IdentityGoal] = Field(default_factory=list)
    goal_habits: list[GoalHabit] = Field(default_factory=list)
    link_history: list[LinkChange] = Field(default_factory=list)
    occurrences: dict[UUID, Occurrence] = Field(default_factory=dict)
    operations: dict[UUID, LogOperation] = Field(default_factory=dict)
    events: list[XPEvent] = Field(default_factory=list)
    scales: dict[int, XPScale] = Field(default_factory=lambda: {1: XPScale()})
    allocation: XPAllocationState = Field(default_factory=XPAllocationState)
    reminders: dict[UUID, ReminderPreference] = Field(default_factory=dict)
    archives: dict[UUID, ArchiveState] = Field(default_factory=dict)
    lifecycle_history: list[LifecycleChange] = Field(default_factory=list)
    activity_windows: dict[UUID, list[ActivityWindow]] = Field(default_factory=dict)
    credit_history: dict[UUID, list[CreditWindow]] = Field(default_factory=dict)
```

---

<a id="doc-009"></a>

# progression_controller.py

Fichier source · `03_Couche_metier/progression_controller.py`

```python
from datetime import date
from math import isqrt
from uuid import UUID
from zoneinfo import ZoneInfo

from .controller import Context
from .errors import invalid
from .models import Occurrence, ProgressSummary, Scope, XPEvent


def scope_key(ctx: Context, scope: Scope, entity_id: UUID | None):
    if scope == "profile":
        if entity_id is not None:
            raise invalid("entity_id", "The profile scope does not take an entity ID")
        return "profile"
    if entity_id is None:
        raise invalid("entity_id", "Select an entity for this scope")
    resource = {"identity": "identities", "goal": "goals", "habit": "habits"}[scope]
    ctx.get(resource, entity_id)
    return f"{scope}:{entity_id}"


def balances(ctx: Context):
    result: dict[str, int] = {}
    for event in ctx.records.events:
        for key, amount in event.allocations.items():
            result[key] = result.get(key, 0) + amount
    return result


def summary(ctx: Context, scope: Scope = "profile", entity_id: UUID | None = None):
    key = scope_key(ctx, scope, entity_id)
    balance = balances(ctx).get(key, 0)
    scale = ctx.records.scales[max(ctx.records.scales)]
    coefficient = scale.coefficients[scope]
    level = 1 + isqrt(balance // coefficient)
    return ProgressSummary(scope=scope, entity_id=entity_id, balance=balance, level=level,
                           current_threshold=coefficient * (level - 1) ** 2,
                           next_threshold=coefficient * level ** 2)


def history(ctx: Context, scope: Scope, entity_id: UUID | None, start: date | None,
            end: date | None, offset: int, limit: int):
    key = scope_key(ctx, scope, entity_id)
    if start and end and start > end:
        raise invalid("end", "The end date must be on or after the start")
    events = []
    for event in reversed(ctx.records.events):
        if key not in event.allocations:
            continue
        zone = ctx.records.occurrences[event.occurrence_id].configuration.schedule.time_zone
        day = event.action_at.astimezone(ZoneInfo(zone)).date()
        if (start is None or day >= start) and (end is None or day <= end):
            events.append(event)
    return {"items": events[offset:offset + limit], "total": len(events), "offset": offset, "limit": limit}


def distribute(ctx: Context, occurrence: Occurrence, amount: int):
    allocations = {f"goal:{key}": amount for key in occurrence.goal_ids}
    identities = occurrence.identity_ids
    if not identities:
        return allocations
    share, remainder = divmod(amount, len(identities))
    allocations.update({f"identity:{key}": share for key in identities})
    if remainder:
        last = ctx.records.allocation.last_identity
        start = next((i for i, key in enumerate(identities) if last is None or key > last), 0)
        for index in range(remainder):
            key = identities[(start + index) % len(identities)]
            allocations[f"identity:{key}"] += 1
        ctx.records.allocation.last_identity = key
    return allocations


def source_events(ctx: Context, occurrence: Occurrence):
    return [event for event in ctx.records.events if event.occurrence_id == occurrence.id]


def debits(ctx: Context, sources: list[XPEvent], amount: int, *, limit_to_sources: bool):
    totals = balances(ctx)
    available: dict[str, int] = {}
    for event in sources:
        for key, value in event.allocations.items():
            if key.startswith(("identity:", "goal:")):
                available[key] = available.get(key, 0) + value
    # A shared goal received the full original amount; identities share one debit.
    result = {}
    remaining_identity = amount
    for key, value in sorted(available.items()):
        if value <= 0:
            continue
        limit = remaining_identity if key.startswith("identity:") else amount
        debit = min(limit, totals.get(key, 0), value if limit_to_sources else amount)
        if debit:
            result[key] = -debit
            if key.startswith("identity:"):
                remaining_identity -= debit
    return result


def record(ctx: Context, occurrence: Occurrence, *, key: str, amount: int, reason: str,
           action_at, restore: XPEvent | None = None):
    if not amount or any(event.key == key for event in ctx.records.events):
        return None
    source = source_events(ctx, occurrence)
    habit_key = f"habit:{occurrence.habit_id}"
    if amount < 0:
        totals = balances(ctx)
        effective = max(amount, -min(totals.get(habit_key, 0), totals.get("profile", 0)))
        if reason == "correction":
            reward_balance = sum(event.effective for event in source if event.reason in {"reward", "correction"})
            effective = max(effective, -max(reward_balance, 0))
        candidates = ([event for event in source if event.reason in {"reward", "correction"}]
                      if reason == "correction" else [event for event in ctx.records.events
                                                       if event.habit_id == occurrence.habit_id])
        allocations = debits(ctx, candidates, -effective, limit_to_sources=reason == "correction")
    elif restore is not None:
        effective = amount
        allocations = {target: -value for target, value in restore.allocations.items()}
    else:
        effective = amount
        allocations = distribute(ctx, occurrence, amount)
    if not effective:
        return None
    allocations.update({"profile": effective, habit_key: effective})
    event = XPEvent(
        key=key, occurrence_id=occurrence.id, habit_id=occurrence.habit_id,
        scale_version=occurrence.scale_version, theoretical=amount, effective=effective,
        reason=reason, action_at=action_at, confirmed_at=ctx.now,
        cap_reason="insufficient_balance" if effective != amount else None,
        allocations={target: value for target, value in allocations.items() if value or target in {"profile", habit_key}},
        compensates=([restore.key] if restore else [event.key for event in source if event.reason == "reward"]
                     if reason == "correction" else []),
    )
    ctx.records.events.append(event)
    return event


def reward(ctx: Context, occurrence: Occurrence, operation_id: UUID, action_at):
    scale = ctx.records.scales[occurrence.scale_version]
    due = 0
    if occurrence.outcome == "avoided_completely":
        due = scale.first_step
    elif occurrence.outcome == "reduced_partially":
        due = scale.reduction_partial
    elif occurrence.habit_type == "build":
        steps = occurrence.configuration.steps
        first = occurrence.steps.get(steps[0].id)
        if first and first.status == "completed":
            due = scale.first_step + sum(
                scale.additional[step.difficulty - 1] for step in steps[1:]
                if step.id in occurrence.steps and occurrence.steps[step.id].status == "completed"
            )
    source = source_events(ctx, occurrence)
    recorded = occurrence.reward_basis
    if due and occurrence.xp_eligible:
        penalty = next((event for event in source if event.reason == "missed_occurrence"), None)
        if penalty and penalty.effective:
            record(ctx, occurrence, key=f"reversal:{occurrence.id}", amount=-penalty.effective,
                   reason="penalty_reversal", action_at=action_at, restore=penalty)
    if occurrence.xp_eligible:
        record(ctx, occurrence, key=f"log:{operation_id}", amount=due - recorded,
               reason="correction" if recorded else "reward", action_at=action_at)
        occurrence.reward_basis = due
```

---

<a id="doc-010"></a>

# reminder_controller.py

Fichier source · `03_Couche_metier/reminder_controller.py`

```python
from datetime import time
from uuid import UUID

from . import activity_controller as activity
from .controller import Context
from .errors import invalid
from .models import ReminderInput, ReminderPreference


def details(ctx: Context, habit_id: UUID):
    habit = ctx.get("habits", habit_id)
    schedule = activity.configuration_for(habit, ctx.today).schedule
    preference = ctx.records.reminders.get(habit_id, ReminderPreference(habit_id=habit_id, enabled=False))
    return {"preference": preference, "schedule": schedule,
            "effective_active": bool(ctx.active_paths(habit_id)[1]),
            "channel": "in_app", "delivery_available": False}


def update(ctx: Context, habit_id: UUID, data: ReminderInput):
    habit = ctx.editable("habits", habit_id)
    schedule = activity.configuration_for(habit, ctx.today).schedule
    if data.time and data.time.tzinfo is not None:
        raise invalid("time", "Use a local time without an offset")
    if data.enabled and schedule.frequency == "unscheduled":
        raise invalid("enabled", "Configure a schedule before enabling a reminder")
    previous = ctx.records.reminders.get(habit_id)
    selected = data.time if "time" in data.model_fields_set else previous.time if previous else None
    if data.enabled and selected is None:
        selected = schedule.times[0] if schedule.times and habit.type == "build" else time(20)
    ctx.records.reminders[habit_id] = ReminderPreference(habit_id=habit_id, enabled=data.enabled, time=selected)
    return details(ctx, habit_id)
```

---

<a id="doc-011"></a>

# repository.py

Fichier source · `03_Couche_metier/repository.py`

```python
from contextlib import AbstractAsyncContextManager, asynccontextmanager
from typing import AsyncIterator, Protocol

import psycopg
from psycopg.types.json import Jsonb

from .models import Profile, ProfileRecords


class Repository(Protocol):
    async def initialize(self) -> None: ...

    def transaction(self, profile: Profile) -> AbstractAsyncContextManager[ProfileRecords]: ...


class PostgresRepository:
    """Persist a local profile as one aggregate, locked for the full controller operation."""

    async def initialize(self) -> None:
        async with await psycopg.AsyncConnection.connect() as connection:
            await connection.execute("SELECT pg_advisory_xact_lock(10605)")
            await connection.execute("""
                CREATE TABLE IF NOT EXISTS habit_profile_records (
                    profile_id UUID PRIMARY KEY,
                    records JSONB NOT NULL CHECK (jsonb_typeof(records) = 'object')
                )
            """)

    @asynccontextmanager
    async def transaction(self, profile: Profile) -> AsyncIterator[ProfileRecords]:
        defaults = ProfileRecords(profile=profile).model_dump(mode="json")
        async with await psycopg.AsyncConnection.connect() as connection:
            await connection.execute(
                "INSERT INTO habit_profile_records VALUES (%s, %s) ON CONFLICT DO NOTHING",
                (profile.id, Jsonb(defaults)),
            )
            cursor = await connection.execute(
                "SELECT records FROM habit_profile_records WHERE profile_id = %s FOR UPDATE",
                (profile.id,),
            )
            row = await cursor.fetchone()
            assert row is not None
            original = row[0]
            records = ProfileRecords.model_validate(original)
            yield records
            updated = records.model_dump(mode="json")
            if updated != original:
                await connection.execute(
                    "UPDATE habit_profile_records SET records = %s WHERE profile_id = %s",
                    (Jsonb(updated), profile.id),
                )
```

---

<a id="doc-012"></a>

# structure_controller.py

Fichier source · `03_Couche_metier/structure_controller.py`

```python
from datetime import timedelta
from uuid import UUID

from . import activity_controller as activity, progression_controller as xp
from .controller import Context
from .errors import conflict, invalid
from .models import (
    Configuration, Goal, GoalHabit, GoalPatch, Habit, HabitPatch, HabitSchedule, HabitStep,
    Identity, IdentityGoal, IdentityInput, IdentityPatch, LinkChange, NewGoal, NewHabit, ScheduleInput, StepInput,
)


def unique_identity_name(ctx: Context, name: str, excluding: UUID | None = None):
    if any(item.id != excluding and item.name.casefold() == name.casefold()
           for item in ctx.records.identities.values()):
        raise conflict("An identity with this name already exists", "name")


def create_identity(ctx: Context, data: IdentityInput):
    unique_identity_name(ctx, data.name)
    identity = Identity(**data.model_dump(), created_at=ctx.now)
    ctx.records.identities[identity.id] = identity
    return identity


def patch_identity(ctx: Context, identity_id: UUID, data: IdentityPatch):
    identity = ctx.editable("identities", identity_id)
    updates = data.model_dump(exclude_unset=True)
    if data.name is not None:
        unique_identity_name(ctx, data.name, identity_id)
    else:
        updates.pop("name", None)
    if data.description is None:
        updates.pop("description", None)
    identity = identity.model_copy(update=updates)
    ctx.records.identities[identity_id] = identity
    return identity


def entity_history(ctx: Context, entity_id: UUID):
    return {
        "lifecycle_history": [change for change in ctx.records.lifecycle_history if change.entity_id == entity_id],
        "link_history": [change for change in ctx.records.link_history
                         if entity_id in change.link.model_dump().values()],
    }


def identities(ctx: Context):
    return list(ctx.records.identities.values())


def identity_details(ctx: Context, identity_id: UUID):
    identity = ctx.get("identities", identity_id)
    return {
        **identity.model_dump(),
        "goals": [ctx.records.goals[link.goal_id] for link in ctx.records.identity_goals
                  if link.identity_id == identity_id],
        "progress": xp.summary(ctx, "identity", identity_id),
        **entity_history(ctx, identity_id),
    }


def unique_goal_title(ctx: Context, identity_id: UUID, title: str, excluding: UUID | None = None):
    for link in ctx.records.identity_goals:
        if link.identity_id == identity_id and link.goal_id != excluding:
            if ctx.records.goals[link.goal_id].title.casefold() == title.casefold():
                raise conflict("This identity already has a goal with this title", "title")


def create_goal(ctx: Context, data: NewGoal):
    ctx.editable("identities", data.identity_id)
    unique_goal_title(ctx, data.identity_id, data.title)
    goal = Goal(**data.model_dump(exclude={"identity_id"}), created_at=ctx.now)
    ctx.records.goals[goal.id] = goal
    link = IdentityGoal(identity_id=data.identity_id, goal_id=goal.id)
    ctx.records.identity_goals.append(link)
    ctx.records.link_history.append(LinkChange(link=link, added=True, changed_at=ctx.now))
    return goal


def patch_goal(ctx: Context, goal_id: UUID, data: GoalPatch):
    goal = ctx.editable("goals", goal_id)
    if data.title is not None:
        for identity_id in ctx.identities_for(goal_id):
            unique_goal_title(ctx, identity_id, data.title, goal_id)
        goal.title = data.title
    if data.description is not None:
        goal.description = data.description
    return goal


def link_goal(ctx: Context, identity_id: UUID, goal_id: UUID):
    ctx.editable("identities", identity_id)
    goal = ctx.editable("goals", goal_id)
    link = IdentityGoal(identity_id=identity_id, goal_id=goal_id)
    if link not in ctx.records.identity_goals:
        unique_goal_title(ctx, identity_id, goal.title, goal_id)
        activity.refresh(ctx)
        ctx.records.identity_goals.append(link)
        ctx.records.link_history.append(LinkChange(link=link, added=True, changed_at=ctx.now))
        activity.refresh(ctx)
    return link


def goals(ctx: Context, available_for: UUID | None):
    if available_for is None:
        return list(ctx.records.goals.values())
    ctx.editable("identities", available_for)
    return [goal for goal in ctx.records.goals.values()
            if goal.status != "archived" and available_for not in ctx.identities_for(goal.id)]


def goal_details(ctx: Context, goal_id: UUID):
    goal = ctx.get("goals", goal_id)
    return {
        **goal.model_dump(),
        "identities": [ctx.records.identities[key] for key in ctx.identities_for(goal_id)],
        "habits": [habit for habit in ctx.records.habits.values() if goal_id in ctx.goals_for(habit.id)],
        "progress": xp.summary(ctx, "goal", goal_id),
        **entity_history(ctx, goal_id),
    }


def complete_goal(ctx: Context, goal_id: UUID):
    goal = ctx.editable("goals", goal_id)
    activity.refresh(ctx)
    if not any(goal_id in ctx.goals_for(o.habit_id) and activity.successful(o)
               for o in ctx.records.occurrences.values()):
        raise conflict("Log a successful linked habit before completing the goal")
    if goal.completed_at is None:
        goal.completed_at = ctx.now
    return goal


def validate_steps(habit_type, behavior, steps: list[StepInput]) -> None:
    if habit_type == "reduce":
        if not behavior:
            raise invalid("behavior", "Describe the behavior to reduce")
        if steps:
            raise invalid("steps", "Reduction habits use a daily outcome")
        return
    if not steps or steps[0].duration_minutes is None or steps[0].duration_minutes > 2 or steps[0].optional:
        raise invalid("steps", "The required first action must last at most two minutes")


def validate_schedule(data: ScheduleInput, habit_type: str):
    if (data.frequency == "weekly") != bool(data.weekdays):
        raise invalid("schedule.weekdays", "Select weekdays for a weekly schedule only")
    if data.frequency == "unscheduled" and data.times:
        raise invalid("schedule.times", "An unscheduled habit cannot have scheduled times")
    if len(set(data.times)) != len(data.times) or any(t.tzinfo is not None for t in data.times):
        raise invalid("schedule.times", "Use distinct local times without offsets")
    if habit_type == "reduce" and len(data.times) > 1:
        raise invalid("schedule.times", "Reduction habits have one outcome per day")


def configuration(ctx: Context, title: str, steps: list[StepInput], schedule: ScheduleInput,
                  version: int, effective, existing_steps: list[HabitStep] | None = None):
    versions = existing_steps
    if versions is None:
        versions = [HabitStep(**step.model_dump(exclude={"optional"}), optional=index > 1, position=index)
                    for index, step in enumerate(steps, 1)]
    return Configuration(title=title, steps=versions, schedule=HabitSchedule(
        frequency=schedule.frequency, weekdays=sorted(set(schedule.weekdays)),
        times=sorted(schedule.times), version=version, effective_date=effective,
        time_zone=ctx.records.profile.time_zone,
    ))


def create_habit(ctx: Context, data: NewHabit):
    ctx.editable("goals", data.goal_id)
    validate_steps(data.type, data.behavior, data.steps)
    validate_schedule(data.schedule, data.type)
    habit = Habit(title=data.title, description=data.description, type=data.type, behavior=data.behavior,
                  created_at=ctx.now,
                  schedules=[configuration(ctx, data.title, data.steps, data.schedule, 1, ctx.today)])
    ctx.records.habits[habit.id] = habit
    link = GoalHabit(goal_id=data.goal_id, habit_id=habit.id)
    ctx.records.goal_habits.append(link)
    ctx.records.link_history.append(LinkChange(link=link, added=True, changed_at=ctx.now))
    activity.refresh(ctx)
    return habit


def habits(ctx: Context, available_for: UUID | None):
    if available_for is None:
        return list(ctx.records.habits.values())
    ctx.editable("goals", available_for)
    return [habit for habit in ctx.records.habits.values()
            if habit.status != "archived" and available_for not in ctx.goals_for(habit.id)]


def habit_details(ctx: Context, habit_id: UUID):
    habit = ctx.get("habits", habit_id)
    current = activity.configuration_for(habit, ctx.today)
    return {
        **habit.model_dump(),
        "steps": current.steps,
        "schedule": current.schedule,
        "goals": [ctx.records.goals[key] for key in ctx.goals_for(habit_id)],
        "effective_active": bool(ctx.active_paths(habit_id)[1]),
        "progress": xp.summary(ctx, "habit", habit_id),
        **entity_history(ctx, habit_id),
    }


def patch_habit(ctx: Context, habit_id: UUID, data: HabitPatch):
    habit = ctx.editable("habits", habit_id)
    if data.type is not None and data.type != habit.type:
        raise conflict("Create a new habit to change its type", "type")
    if "behavior" in data.model_fields_set and data.behavior != habit.behavior:
        raise conflict("Create a new habit to change the reduction behavior", "behavior")
    if data.description is not None:
        habit.description = data.description
    if data.title is not None or data.steps is not None or data.schedule is not None:
        effective = data.effective_date or (ctx.today + timedelta(days=1))
        if effective <= ctx.today:
            raise invalid("effective_date", "Choose a future date")
        previous = activity.configuration_for(habit, effective)
        steps = data.steps if data.steps is not None else [
            StepInput(**step.model_dump(exclude={"id", "position"})) for step in previous.steps
        ]
        schedule = data.schedule or ScheduleInput(**previous.schedule.model_dump(
            include={"frequency", "weekdays", "times"}))
        validate_steps(habit.type, habit.behavior, steps)
        validate_schedule(schedule, habit.type)
        if data.title is not None:
            habit.title = data.title
        version = max(item.schedule.version for item in habit.schedules) + 1
        habit.schedules.append(configuration(
            ctx, habit.title, steps, schedule, version, effective,
            previous.steps if data.steps is None else None,
        ))
        activity.refresh(ctx)
    elif data.effective_date is not None:
        raise invalid("effective_date", "Supply a title, steps, or schedule to change")
    return habit_details(ctx, habit_id)


def link_habit(ctx: Context, goal_id: UUID, habit_id: UUID):
    ctx.editable("goals", goal_id)
    ctx.editable("habits", habit_id)
    link = GoalHabit(goal_id=goal_id, habit_id=habit_id)
    if link not in ctx.records.goal_habits:
        activity.refresh(ctx)
        ctx.records.goal_habits.append(link)
        ctx.records.link_history.append(LinkChange(link=link, added=True, changed_at=ctx.now))
        activity.refresh(ctx)
    return link


def unlink_goal(ctx: Context, identity_id: UUID, goal_id: UUID):
    ctx.editable("identities", identity_id)
    ctx.editable("goals", goal_id)
    link = IdentityGoal(identity_id=identity_id, goal_id=goal_id)
    if link in ctx.records.identity_goals:
        if len(ctx.identities_for(goal_id)) == 1:
            raise conflict("Link another identity before removing this relationship")
        activity.refresh(ctx)
        ctx.records.identity_goals.remove(link)
        ctx.records.link_history.append(LinkChange(link=link, added=False, changed_at=ctx.now))
        activity.refresh(ctx)


def unlink_habit(ctx: Context, goal_id: UUID, habit_id: UUID):
    ctx.editable("goals", goal_id)
    ctx.editable("habits", habit_id)
    link = GoalHabit(goal_id=goal_id, habit_id=habit_id)
    if link in ctx.records.goal_habits:
        if len(ctx.goals_for(habit_id)) == 1:
            raise conflict("Link another goal before removing this relationship")
        activity.refresh(ctx)
        ctx.records.goal_habits.remove(link)
        ctx.records.link_history.append(LinkChange(link=link, added=False, changed_at=ctx.now))
        activity.refresh(ctx)
```
