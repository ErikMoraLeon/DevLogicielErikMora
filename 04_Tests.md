# Habitudes · 04 — Tests unitaires et d’intégration

Erik Mora León · M1 Sciences cognitives · Développement logiciel

- [`postgres_integration.py`](#doc-013)
- [`test_domains.py`](#doc-014)
- [`test_http.py`](#doc-015)
- [`tests.txt`](#doc-016)

---

<a id="doc-013"></a>

# postgres_integration.py

Fichier source · `04_Tests/postgres_integration.py`

```python
import asyncio
import unittest
from datetime import datetime, timezone
from uuid import uuid4

import psycopg
from fastapi.testclient import TestClient

from app.backend.models import Profile
from app.backend.repository import PostgresRepository
from app.backend.router import local_profile
from app.main import create_app


class PostgresIntegration(unittest.TestCase):
    def setUp(self):
        self.profile = Profile(id=uuid4(), time_zone="UTC")
        self.clock = lambda: datetime(2026, 12, 13, 14, tzinfo=timezone.utc)
        self.addCleanup(self.delete_test_profile)

    def delete_test_profile(self):
        with psycopg.connect() as connection:
            connection.execute("DELETE FROM habit_profile_records WHERE profile_id = %s", (self.profile.id,))

    def application(self):
        app = create_app(PostgresRepository(), self.clock)
        app.dependency_overrides[local_profile] = lambda: self.profile
        return app

    def test_api_writes_and_replays_survive_application_restart(self):
        with TestClient(self.application()) as api:
            identity = api.post("/api/v1/identities", json={"name": "Persisted identity"})
            self.assertEqual(identity.status_code, 201, identity.text)
            identity = identity.json()["id"]
            goal = api.post("/api/v1/goals", json={"title": "Move", "identity_id": identity}).json()["id"]
            habit = api.post("/api/v1/habits", json={"title": "Walk", "goal_id": goal, "type": "build",
                           "steps": [{"label": "Shoes", "duration_minutes": 2}],
                           "schedule": {"frequency": "daily"}}).json()["id"]
            self.assertEqual(api.put(f"/api/v1/identities/{identity}/activation").status_code, 200)
            item = api.get("/api/v1/today").json()["occurrences"][0]
            operation = {"operation_id": str(uuid4()), "steps": {item["configuration"]["steps"][0]["id"]: "completed"}}
            endpoint = f"/api/v1/occurrences/{item['id']}/logs"
            confirmation = api.post(endpoint, json=operation)
            self.assertEqual(confirmation.status_code, 200, confirmation.text)
            self.assertEqual(confirmation.json()["confirmed_xp"], 10)
            invalid = api.patch(f"/api/v1/habits/{habit}", json={"description": "Discard", "steps": []})
            self.assertEqual(invalid.status_code, 422, invalid.text)

        with TestClient(self.application()) as api:
            self.assertEqual(api.get(f"/api/v1/habits/{habit}").json()["description"], "")
            self.assertEqual(api.post(endpoint, json=operation).json(), confirmation.json())
            self.assertEqual(api.get("/api/v1/xp-events").json()["total"], 1)
            self.assertEqual(api.get("/api/v1/progress").json()["balance"], 10)

    def test_concurrent_writes_keep_both_updates(self):
        from app.backend.controller import Context
        from app.backend.models import IdentityInput
        from app.backend.structure_controller import create_identity

        async def run():
            repository = PostgresRepository()
            await repository.initialize()

            async def create(name):
                async with repository.transaction(self.profile) as records:
                    create_identity(Context(records, self.clock()), IdentityInput(name=name))
                    await asyncio.sleep(0)

            await asyncio.gather(create("First"), create("Second"))
            async with repository.transaction(self.profile) as records:
                self.assertEqual({item.name for item in records.identities.values()}, {"First", "Second"})

        asyncio.run(run())
```

---

<a id="doc-014"></a>

# test_domains.py

Fichier source · `04_Tests/test_domains.py`

```python
import unittest
from datetime import date, datetime, time, timedelta, timezone
from uuid import uuid4
from zoneinfo import ZoneInfo

from app.backend import activity_controller as activity, lifecycle_controller as lifecycle
from app.backend import progression_controller as xp, reminder_controller as reminder, structure_controller as structure
from app.backend.controller import Context
from app.backend.errors import DomainError
from app.backend.models import (
    HabitPatch, IdentityInput, LogInput, NewGoal, NewHabit, Profile, ProfileRecords,
    ReminderInput, ScheduleInput, StepInput,
)


class DomainTest(unittest.TestCase):
    def setUp(self):
        self.now = datetime(2026, 12, 13, 12, tzinfo=timezone.utc)
        self.records = ProfileRecords(profile=Profile(id=uuid4(), time_zone="UTC"))

    @property
    def ctx(self):
        return Context(self.records, self.now)

    def branch(self, suffix=""):
        identity = structure.create_identity(self.ctx, IdentityInput(name="Active" + suffix))
        goal = structure.create_goal(self.ctx, NewGoal(title="Move", identity_id=identity.id))
        return identity, goal

    def habit(self, goal_id, *, schedule=None, reduce=False):
        return structure.create_habit(self.ctx, NewHabit(
            title="Walk", goal_id=goal_id, type="reduce" if reduce else "build",
            behavior="Scrolling" if reduce else None,
            schedule=schedule or ScheduleInput(frequency="daily"),
            steps=[] if reduce else [StepInput(label="Shoes", duration_minutes=2), StepInput(label="Walk", difficulty=4)],
        ))

    def active_habit(self, **options):
        identity, goal = self.branch()
        habit = self.habit(goal.id, **options)
        lifecycle.activate(self.ctx, "identities", identity.id)
        return identity, goal, habit

    def occurrence(self, day, habit_id=None):
        return next(o for o in self.records.occurrences.values() if o.scheduled_date == day
                    and o.cancelled_at is None and (habit_id is None or o.habit_id == habit_id))

    def submit(self, occurrence, status="completed", index=0):
        step_id = occurrence.configuration.steps[index].id
        return activity.log(self.ctx, occurrence.id, LogInput(operation_id=uuid4(), steps={step_id: status}))

    def test_unique_names_and_profile_ownership(self):
        identity, goal = self.branch()
        with self.assertRaisesRegex(DomainError, "already exists"):
            structure.create_identity(self.ctx, IdentityInput(name="  ACTIVE  "))
        other, same_named = self.branch(" other")
        with self.assertRaisesRegex(DomainError, "already has"):
            structure.link_goal(self.ctx, identity.id, same_named.id)
        with self.assertRaisesRegex(DomainError, "not found"):
            structure.create_goal(self.ctx, NewGoal(title="Missing", identity_id=uuid4()))
        self.assertEqual(structure.goals(self.ctx, other.id), [goal])

    def test_activation_requires_habit_and_validation(self):
        identity, goal = self.branch()
        with self.assertRaisesRegex(DomainError, "configured habit"):
            lifecycle.activate(self.ctx, "identities", identity.id)
        for duration in (None, 3):
            with self.subTest(duration=duration), self.assertRaisesRegex(DomainError, "two minutes"):
                structure.create_habit(self.ctx, NewHabit(
                    title="Invalid", goal_id=goal.id, type="build",
                    steps=[StepInput(label="First", duration_minutes=duration)],
                ))
        with self.assertRaisesRegex(DomainError, "behavior"):
            structure.create_habit(self.ctx, NewHabit(title="Invalid", goal_id=goal.id, type="reduce"))
        self.assertFalse(self.records.habits)

    def test_repeated_links_keep_one_association_and_picker_excludes_links(self):
        identity, goal, habit = self.active_habit()
        other = structure.create_identity(self.ctx, IdentityInput(name="Other"))
        other_goal = structure.create_goal(self.ctx, NewGoal(title="Train", identity_id=other.id))
        structure.link_goal(self.ctx, other.id, goal.id)
        structure.link_goal(self.ctx, other.id, goal.id)
        structure.link_habit(self.ctx, other_goal.id, habit.id)
        structure.link_habit(self.ctx, other_goal.id, habit.id)
        self.assertEqual(len(self.records.identity_goals), 3)
        self.assertEqual(len(self.records.goal_habits), 2)
        self.assertEqual(structure.habits(self.ctx, other_goal.id), [])
        self.assertEqual(len(structure.identity_details(self.ctx, identity.id)["goals"]), 1)

    def test_edit_regenerates_future_occurrences_and_keeps_historical_steps(self):
        _, _, habit = self.active_habit()
        first = self.occurrence(self.ctx.today)
        tomorrow = self.ctx.today + timedelta(days=1)
        original = self.occurrence(tomorrow)
        self.submit(first)
        structure.patch_habit(self.ctx, habit.id, HabitPatch(steps=[StepInput(label="New first", duration_minutes=1)]))
        self.assertEqual(first.configuration.steps[0].label, "Shoes")
        self.assertEqual(original.cancellation_reason, "rescheduled")
        self.assertEqual(self.occurrence(tomorrow).configuration.steps[0].label, "New first")
        with self.assertRaisesRegex(DomainError, "change its type"):
            structure.patch_habit(self.ctx, habit.id, HabitPatch(type="reduce"))

    def test_dst_and_activation_after_first_slot(self):
        self.assertEqual(activity.local_instant(date(2026, 3, 8), time(2, 30), ZoneInfo("America/New_York")),
                         datetime(2026, 3, 8, 7, tzinfo=timezone.utc))
        self.assertEqual(activity.local_instant(date(2026, 11, 1), time(1, 30), ZoneInfo("America/New_York")),
                         datetime(2026, 11, 1, 5, 30, tzinfo=timezone.utc))
        _, _, habit = self.active_habit(schedule=ScheduleInput(frequency="daily", times=[time(9), time(18)]))
        items = activity.schedule_details(self.ctx, habit.id)["upcoming"]
        self.assertEqual(len(items), 13)
        self.assertEqual([item.scheduled_at.hour for item in items if item.scheduled_date == self.ctx.today], [18])

    def test_horizon_fills_gap_after_absence(self):
        _, _, habit = self.active_habit()
        original = self.ctx.today
        self.now += timedelta(days=10)
        activity.refresh(self.ctx)
        self.assertEqual(self.occurrence(original + timedelta(days=8), habit.id).scheduled_date,
                         original + timedelta(days=8))
        self.assertEqual(self.occurrence(self.ctx.today + timedelta(days=6), habit.id).scheduled_date,
                         self.ctx.today + timedelta(days=6))

    def test_draft_partial_completion_and_correction(self):
        _, goal, habit = self.active_habit()
        occurrence = self.occurrence(self.ctx.today, habit.id)
        draft = activity.log(self.ctx, occurrence.id, LogInput(operation_id=uuid4()))
        self.assertEqual(draft["status"], "pending")
        self.assertFalse(occurrence.changes)
        step2 = self.submit(occurrence, index=1)
        self.assertEqual(step2["status"], "in_progress")
        self.assertEqual(step2["confirmed_xp"], 0)
        with self.assertRaisesRegex(DomainError, "successful"):
            structure.complete_goal(self.ctx, goal.id)
        complete = self.submit(occurrence)
        self.assertEqual(complete["status"], "completed")
        self.assertEqual(complete["confirmed_xp"], 14)
        self.assertEqual(structure.complete_goal(self.ctx, goal.id).completed_at, self.now)
        corrected = self.submit(occurrence, None, index=1)
        self.assertEqual(corrected["status"], "minimum_success")
        self.assertEqual(corrected["confirmed_xp"], 10)
        self.assertEqual(len(occurrence.changes), 3)
        self.assertEqual([event.effective for event in self.records.events], [14, -4])

    def test_retry_persists_confirmation_after_model_round_trip(self):
        self.active_habit()
        occurrence = self.occurrence(self.ctx.today)
        data = LogInput(operation_id=uuid4(), steps={occurrence.configuration.steps[0].id: "completed"})
        first = activity.log(self.ctx, occurrence.id, data)
        self.records = ProfileRecords.model_validate_json(self.records.model_dump_json())
        self.now += timedelta(hours=1)
        self.assertEqual(activity.log(self.ctx, occurrence.id, data), first)
        with self.assertRaisesRegex(DomainError, "different data"):
            activity.log(self.ctx, occurrence.id, data.model_copy(update={"steps": {}}))
        self.assertEqual(len(self.records.events), 1)

    def test_future_action_and_unrelated_steps_rejected(self):
        self.active_habit()
        occurrence = self.occurrence(self.ctx.today)
        with self.assertRaisesRegex(DomainError, "outside"):
            activity.log(self.ctx, occurrence.id, LogInput(operation_id=uuid4(), action_at=self.now + timedelta(hours=1)))
        with self.assertRaisesRegex(DomainError, "belong"):
            activity.log(self.ctx, occurrence.id, LogInput(operation_id=uuid4(), steps={uuid4(): "completed"}))

    def test_reduction_daily_partial_and_late_sync_compensation(self):
        _, _, habit = self.active_habit(reduce=True)
        first = self.occurrence(self.ctx.today)
        activity.log(self.ctx, first.id, LogInput(operation_id=uuid4(), outcome="reduced_partially"))
        self.assertEqual(xp.summary(self.ctx).balance, 5)
        second = self.occurrence(self.ctx.today + timedelta(days=1))
        third = self.occurrence(self.ctx.today + timedelta(days=2))
        action_at = self.now + timedelta(days=2)
        self.now = third.closes_at + timedelta(hours=1)
        activity.refresh(self.ctx)
        self.assertEqual(activity.status(self.ctx, second), "expired")
        self.assertEqual(xp.summary(self.ctx).balance, 0)
        confirmation = activity.log(self.ctx, third.id, LogInput(
            operation_id=uuid4(), outcome="avoided_completely", action_at=action_at, saved_locally_at=action_at,
        ))
        self.assertEqual(confirmation["confirmed_xp"], 10)
        self.assertEqual(xp.summary(self.ctx, "habit", habit.id).balance, 15)
        self.assertEqual([event.effective for event in self.records.events], [5, -5, 5, 10])

    def test_history_dates_calendar_and_level_thresholds(self):
        _, _, habit = self.active_habit()
        occurrence = self.occurrence(self.ctx.today)
        action = self.now + timedelta(days=1)
        self.now = action
        activity.log(self.ctx, occurrence.id, LogInput(
            operation_id=uuid4(), steps={occurrence.configuration.steps[0].id: "completed"},
            action_at=action,
        ))
        data = activity.calendar(self.ctx, self.ctx.today.strftime("%Y-%m"), self.ctx.today, habit.id)
        self.assertEqual(data["indicators"][self.ctx.today], {"minimum_success": 1})
        page = xp.history(self.ctx, "habit", habit.id, self.ctx.today, self.ctx.today, 0, 1)
        self.assertEqual(page["total"], 1)
        self.assertEqual(xp.summary(self.ctx, "habit", habit.id).next_threshold, 50)

    def test_shared_goal_allocations_and_rotation(self):
        first, goal, habit = self.active_habit()
        others = []
        for suffix in (" B", " C"):
            identity, shared_goal = self.branch(suffix)
            structure.link_habit(self.ctx, shared_goal.id, habit.id)
            lifecycle.activate(self.ctx, "identities", identity.id)
            others.append(identity)
        second_goal = structure.create_goal(self.ctx, NewGoal(title="Another", identity_id=first.id))
        structure.link_habit(self.ctx, second_goal.id, habit.id)
        self.submit(self.occurrence(self.ctx.today))
        self.now += timedelta(days=1)
        self.submit(self.occurrence(self.ctx.today))
        self.assertEqual(xp.summary(self.ctx).balance, 20)
        self.assertEqual(xp.summary(self.ctx, "goal", goal.id).balance, 20)
        self.assertEqual(xp.summary(self.ctx, "goal", second_goal.id).balance, 20)
        self.assertEqual(sorted(xp.summary(self.ctx, "identity", item.id).balance for item in [first, *others]), [6, 7, 7])

    def test_archive_confirmation_recheck_restore_and_corrections(self):
        identity, _, habit = self.active_habit()
        first = self.occurrence(self.ctx.today)
        self.submit(first)
        other, goal = self.branch(" B")
        initial = set(lifecycle.preview(self.ctx, "identities", identity.id)["affected_habit_ids"])
        self.assertEqual(initial, {habit.id})
        structure.link_habit(self.ctx, goal.id, habit.id)
        lifecycle.activate(self.ctx, "identities", other.id)
        with self.assertRaisesRegex(DomainError, "impact changed"):
            lifecycle.archive(self.ctx, "identities", identity.id, initial)
        lifecycle.archive(self.ctx, "identities", identity.id, set())
        self.assertTrue(self.ctx.active_paths(habit.id)[1])
        lifecycle.archive(self.ctx, "habits", habit.id, {habit.id})
        self.assertEqual(len(lifecycle.archives(self.ctx)["habits"]), 1)
        self.assertEqual(self.submit(first, "not_completed")["confirmed_xp"], 0)
        self.assertFalse(self.ctx.active_paths(habit.id)[1])
        self.now += timedelta(days=1)
        lifecycle.restore(self.ctx, "habits", habit.id)
        self.assertEqual(self.occurrence(self.ctx.today).habit_id, habit.id)
        self.assertEqual(xp.summary(self.ctx).balance, 0)

    def test_reminder_preferences_validate_schedule_and_keep_disabled_time(self):
        _, _, habit = self.active_habit(schedule=ScheduleInput(frequency="daily", times=[time(18)]))
        preference = reminder.update(self.ctx, habit.id, ReminderInput(enabled=True))["preference"]
        self.assertEqual(preference.time, time(18))
        result = reminder.update(self.ctx, habit.id, ReminderInput(enabled=False))
        self.assertFalse(result["preference"].enabled)
        self.assertEqual(result["preference"].time, time(18))
        self.assertFalse(result["delivery_available"])
        unscheduled = self.habit(self.ctx.goals_for(habit.id)[0], schedule=ScheduleInput())
        with self.assertRaisesRegex(DomainError, "schedule"):
            reminder.update(self.ctx, unscheduled.id, ReminderInput(enabled=True))

    def test_spontaneous_reuses_same_day_pending_occurrence(self):
        _, _, habit = self.active_habit()
        item = activity.spontaneous(self.ctx, habit.id, self.now)
        self.assertEqual(item["id"], self.occurrence(self.ctx.today).id)
        self.assertFalse(item["spontaneous"])
        self.submit(self.occurrence(self.ctx.today))
        item = activity.spontaneous(self.ctx, habit.id, self.now)
        self.assertTrue(item["spontaneous"])

    def test_fully_archived_habit_stops_penalties_and_preserves_balance(self):
        _, _, habit = self.active_habit()
        first = self.occurrence(self.ctx.today)
        self.submit(first)
        self.now += timedelta(days=2)
        lifecycle.archive(self.ctx, "habits", habit.id, {habit.id})
        self.now += timedelta(days=12)
        activity.refresh(self.ctx)
        self.assertEqual(xp.summary(self.ctx).balance, 10)
        self.assertEqual(len(self.records.events), 1)

    def test_new_links_do_not_reattribute_past_action_on_replay(self):
        original, _, habit = self.active_habit()
        item = self.occurrence(self.ctx.today)
        original_action_at = self.now
        self.now += timedelta(hours=1)
        other, other_goal = self.branch(" B")
        structure.link_habit(self.ctx, other_goal.id, habit.id)
        lifecycle.activate(self.ctx, "identities", other.id)
        activity.log(self.ctx, item.id, LogInput(operation_id=uuid4(),
                     steps={item.configuration.steps[0].id: "completed"},
                     action_at=original_action_at, saved_locally_at=original_action_at))
        self.assertEqual(xp.summary(self.ctx, "identity", original.id).balance, 10)
        self.assertEqual(xp.summary(self.ctx, "identity", other.id).balance, 0)

    def test_penalty_is_capped_and_zero_events_are_omitted(self):
        _, _, habit = self.active_habit(reduce=True)
        first = self.occurrence(self.ctx.today)
        activity.log(self.ctx, first.id, LogInput(operation_id=uuid4(), outcome="reduced_partially"))
        # Consume part of the available balance so only two points remain.
        xp.record(self.ctx, first, key="correction", amount=-3, reason="correction", action_at=self.now)
        self.now += timedelta(days=12)
        activity.refresh(self.ctx)
        penalties = [event for event in self.records.events if event.reason == "missed_occurrence"]
        self.assertEqual([(item.theoretical, item.effective, item.cap_reason) for item in penalties],
                         [(-5, -2, "insufficient_balance")])
        self.assertEqual(xp.summary(self.ctx, "habit", habit.id).balance, 0)
```

---

<a id="doc-015"></a>

# test_http.py

Fichier source · `04_Tests/test_http.py`

```python
import re
import unittest
from contextlib import asynccontextmanager
from datetime import datetime, timezone
from uuid import uuid4

from fastapi.testclient import TestClient

from app.backend.models import Profile, ProfileRecords
from app.backend.router import local_profile
from app.main import create_app


class InMemoryRepository:
    def __init__(self):
        self.states = {}

    async def initialize(self):
        pass

    @asynccontextmanager
    async def transaction(self, profile):
        data = self.states.get(profile.id, ProfileRecords(profile=profile))
        working = data.model_copy(deep=True)
        yield working
        self.states[profile.id] = working


class HTTPTests(unittest.TestCase):
    def setUp(self):
        self.now = datetime(2026, 12, 13, 13, tzinfo=timezone.utc)
        self.profile = Profile(id=uuid4(), time_zone="UTC")
        self.repository = InMemoryRepository()
        self.app = create_app(self.repository, lambda: self.now)
        self.app.dependency_overrides[local_profile] = lambda: self.profile
        self.client = self.enterContext(TestClient(self.app))

    def api(self, method, path, expected=200, **kwargs):
        response = self.client.request(method, "/api/v1" + path, **kwargs)
        self.assertEqual(response.status_code, expected, response.text)
        return response.json() if response.content else None

    def setup_api_habit(self):
        identity = self.api("POST", "/identities", 201, json={"name": "Active"})
        goal = self.api("POST", "/goals", 201, json={"title": "Walk more", "identity_id": identity["id"]})
        habit = self.api("POST", "/habits", 201, json={
            "title": "Walk", "type": "build", "goal_id": goal["id"],
            "steps": [{"label": "Put on shoes", "duration_minutes": 2}],
            "schedule": {"frequency": "daily"},
        })
        self.api("PUT", f"/identities/{identity['id']}/activation")
        return identity["id"], goal["id"], habit["id"]

    def test_structure_endpoints_and_profile_isolation(self):
        identity, goal, habit = self.setup_api_habit()
        self.assertEqual(self.api("GET", "/identities")[0]["id"], identity)
        self.assertEqual(self.api("GET", f"/identities/{identity}")["goals"][0]["id"], goal)
        self.assertEqual(self.api("PATCH", f"/identities/{identity}", json={"name": "New name"})["name"], "New name")
        self.assertEqual(self.api("PATCH", f"/goals/{goal}", json={"title": "New title"})["title"], "New title")
        self.assertEqual(self.api("GET", f"/goals/{goal}")["habits"][0]["id"], habit)
        self.assertEqual(self.api("GET", f"/habits/{habit}")["steps"][0]["label"], "Put on shoes")
        self.api("PUT", f"/identities/{identity}/goals/{goal}")
        self.api("PUT", f"/goals/{goal}/habits/{habit}")
        self.assertEqual(self.api("GET", f"/goals?available_for_identity_id={identity}"), [])
        self.assertEqual(self.api("GET", f"/habits?available_for_goal_id={goal}"), [])
        self.api("PATCH", f"/habits/{habit}", json={"title": "Morning walk"})
        self.assertEqual(self.api("GET", "/habits")[0]["title"], "Morning walk")
        self.profile = Profile(id=uuid4(), time_zone="UTC")
        self.assertEqual(self.api("GET", "/habits"), [])
        self.api("GET", f"/habits/{habit}", 404)
        self.api("PUT", f"/goals/{goal}/habits/{habit}", 404)

    def test_activity_progress_and_offline_replay_http_contract(self):
        _, goal, habit = self.setup_api_habit()
        today = self.api("GET", "/today")
        occurrence = today["occurrences"][0]
        path = f"/occurrences/{occurrence['id']}"
        self.assertEqual(self.api("GET", path)["status"], "pending")
        step = occurrence["configuration"]["steps"][0]["id"]
        operation = {"operation_id": str(uuid4()), "steps": {step: "completed"},
                     "action_at": self.now.isoformat(), "saved_locally_at": self.now.isoformat()}
        result = self.api("POST", f"{path}/logs", json=operation)
        self.assertEqual(result["confirmed_xp"], 10)
        self.assertEqual(self.api("POST", f"{path}/logs", json=operation), result)
        self.api("POST", f"{path}/logs", 409, json={**operation, "steps": {step: "partial"}})
        self.api("PUT", f"/goals/{goal}/completion")
        self.assertEqual(self.api("GET", "/progress")["balance"], 10)
        self.assertEqual(self.api("GET", f"/progress?scope=habit&entity_id={habit}")["balance"], 10)
        self.assertEqual(self.api("GET", "/xp-events?limit=1")["total"], 1)
        calendar = self.api("GET", f"/calendar?month=2026-12&date=2026-12-13&habit_id={habit}")
        self.assertEqual(calendar["indicators"]["2026-12-13"], {"completed": 1})
        self.assertEqual(len(self.api("GET", f"/habits/{habit}/schedule")["upcoming"]), 7)
        self.assertTrue(self.api("POST", f"/habits/{habit}/occurrences/spontaneous",
                                 json={"action_at": self.now.isoformat()})["spontaneous"])

    def test_lifecycle_reminders_and_error_fields(self):
        identity, _, habit = self.setup_api_habit()
        invalid = self.api("PUT", f"/habits/{habit}/reminder", 422, json={"enabled": True, "time": "08:00Z"})
        self.assertIn("time", invalid["detail"][0]["loc"])
        self.assertTrue(self.api("PUT", f"/habits/{habit}/reminder", json={"enabled": True})["preference"]["enabled"])
        self.assertEqual(self.api("GET", f"/habits/{habit}/reminder")["preference"]["time"], "20:00:00")
        self.assertEqual(self.api("GET", f"/relationship-tree?identity_id={identity}")[0]["id"], identity)
        impact = self.api("GET", f"/identities/{identity}/archive-preview")
        self.assertEqual(impact["affected_habit_ids"], [habit])
        self.api("PUT", f"/identities/{identity}/archive", 409, json={"affected_habit_ids": []})
        self.api("PUT", f"/identities/{identity}/archive", json={"affected_habit_ids": [habit]})
        self.assertEqual(self.api("GET", "/archives")["identities"][0]["id"], identity)
        self.assertEqual(self.api("GET", "/relationship-tree"), [])
        self.api("DELETE", f"/identities/{identity}/archive")
        self.api("PUT", f"/habits/{habit}/suspension")
        self.assertEqual(self.api("GET", f"/habits/{habit}")["status"], "suspended")
        self.api("PUT", f"/habits/{habit}/activation")

    def test_html_forms_reuse_controllers_and_render_submitted_values(self):
        response = self.client.post("/identites/nouvelle", data={"name": "Active runner"}, follow_redirects=False)
        self.assertEqual(response.status_code, 303, response.text)
        identity = self.api("GET", "/identities")[0]["id"]
        page = self.client.get(response.headers["location"])
        self.assertIn("Active runner", page.text)
        duplicate = self.client.post("/identites/nouvelle", data={"name": "Active runner"})
        self.assertEqual(duplicate.status_code, 409)
        self.assertIn('value="Active runner"', duplicate.text)
        self.assertIn("already exists", duplicate.text)
        self.assertEqual(self.client.post(f"/identites/{identity}/activer").status_code, 409)
        created = self.client.post(f"/identites/{identity}/objectifs/nouveau",
                                   data={"name": "Movement"}, follow_redirects=False)
        self.assertEqual(created.status_code, 303, created.text)
        goal = self.api("GET", "/goals")[0]["id"]
        created = self.client.post(f"/habitudes/nouvelle?goal={goal}", data={
            "title": "Daily walk", "kind": "Build", "first_action": "Shoes", "frequency": "daily",
        }, follow_redirects=False)
        self.assertEqual(created.status_code, 303, created.text)
        habit = self.api("GET", "/habits")[0]["id"]
        self.assertEqual(self.client.post(f"/identites/{identity}/activer", follow_redirects=False).status_code, 303)
        occurrence = self.api("GET", "/today")["occurrences"][0]
        step = occurrence["configuration"]["steps"][0]["id"]
        form = self.client.get(f"/occurrences/{occurrence['id']}/consigner")
        operation = re.search(r'name="operation_id" value="([^"]+)"', form.text).group(1)
        logged = self.client.post(f"/occurrences/{occurrence['id']}/consigner",
                                  data={"operation_id": operation, f"step_{step}": "completed"}, follow_redirects=False)
        self.assertEqual(logged.status_code, 303, logged.text)
        self.assertEqual(self.api("GET", "/progress")["balance"], 10)
        for path in ("/", "/identites", "/calendrier", "/progression", "/arbre", "/archives",
                     "/synchronisation", f"/objectifs/{goal}", f"/habitudes/{habit}",
                     f"/habitudes/{habit}/modifier", f"/habitudes/{habit}/archive/archive",
                     f"/habitudes/{habit}/rappel", f"/occurrences/{occurrence['id']}"):
            with self.subTest(path=path):
                self.assertEqual(self.client.get(path).status_code, 200)

    def test_invalid_patch_rolls_back_partial_changes(self):
        _, _, habit = self.setup_api_habit()
        self.api("PATCH", f"/habits/{habit}", 422, json={"description": "Discard", "steps": []})
        self.assertEqual(self.api("GET", f"/habits/{habit}")["description"], "")

    def test_unlink_routes_require_a_remaining_parent(self):
        identity, goal, habit = self.setup_api_habit()
        other = self.api("POST", "/identities", 201, json={"name": "Other"})["id"]
        other_goal = self.api("POST", "/goals", 201, json={"title": "Other goal", "identity_id": other})["id"]
        self.api("DELETE", f"/goals/{goal}/habits/{habit}", 409)
        self.api("DELETE", f"/identities/{identity}/goals/{goal}", 409)
        self.api("PUT", f"/goals/{other_goal}/habits/{habit}")
        self.api("PUT", f"/identities/{other}/goals/{goal}")
        self.api("DELETE", f"/goals/{goal}/habits/{habit}", 204)
        self.api("DELETE", f"/identities/{identity}/goals/{goal}", 204)
        self.assertEqual(self.api("GET", f"/habits/{habit}")["goals"][0]["id"], other_goal)
        self.assertEqual(self.api("GET", f"/goals/{goal}")["identities"][0]["id"], other)
        self.assertFalse(self.api("GET", f"/goals/{goal}")["link_history"][-1]["added"])

    def test_openapi_describes_request_and_response_models(self):
        response = self.client.get("/openapi.json")
        self.assertEqual(response.status_code, 200)
        operation = response.json()["paths"]["/api/v1/occurrences/{occurrence_id}/logs"]["post"]
        self.assertIn("LogInput", operation["requestBody"]["content"]["application/json"]["schema"]["$ref"])
        self.assertIn("OccurrenceDetails", operation["responses"]["200"]["content"]["application/json"]["schema"]["$ref"])
```

---

<a id="doc-016"></a>

# tests.txt

Fichier source · `04_Tests/tests.txt`

```text
18 décembre 2026 · Python 3.12.16 · PostgreSQL 16.2 local temporaire

python -m unittest discover -s tests -v
fastapi/testclient.py:1: StarletteDeprecationWarning: Using `httpx` with `starlette.testclient` is deprecated; install `httpx2` instead.
  from starlette.testclient import TestClient as TestClient  # noqa
test_activation_requires_habit_and_validation (test_domains.DomainTest.test_activation_requires_habit_and_validation) ... ok
test_archive_confirmation_recheck_restore_and_corrections (test_domains.DomainTest.test_archive_confirmation_recheck_restore_and_corrections) ... ok
test_draft_partial_completion_and_correction (test_domains.DomainTest.test_draft_partial_completion_and_correction) ... ok
test_dst_and_activation_after_first_slot (test_domains.DomainTest.test_dst_and_activation_after_first_slot) ... ok
test_edit_regenerates_future_occurrences_and_keeps_historical_steps (test_domains.DomainTest.test_edit_regenerates_future_occurrences_and_keeps_historical_steps) ... ok
test_fully_archived_habit_stops_penalties_and_preserves_balance (test_domains.DomainTest.test_fully_archived_habit_stops_penalties_and_preserves_balance) ... ok
test_future_action_and_unrelated_steps_rejected (test_domains.DomainTest.test_future_action_and_unrelated_steps_rejected) ... ok
test_history_dates_calendar_and_level_thresholds (test_domains.DomainTest.test_history_dates_calendar_and_level_thresholds) ... ok
test_horizon_fills_gap_after_absence (test_domains.DomainTest.test_horizon_fills_gap_after_absence) ... ok
test_new_links_do_not_reattribute_past_action_on_replay (test_domains.DomainTest.test_new_links_do_not_reattribute_past_action_on_replay) ... ok
test_penalty_is_capped_and_zero_events_are_omitted (test_domains.DomainTest.test_penalty_is_capped_and_zero_events_are_omitted) ... ok
test_reduction_daily_partial_and_late_sync_compensation (test_domains.DomainTest.test_reduction_daily_partial_and_late_sync_compensation) ... ok
test_reminder_preferences_validate_schedule_and_keep_disabled_time (test_domains.DomainTest.test_reminder_preferences_validate_schedule_and_keep_disabled_time) ... ok
test_repeated_links_keep_one_association_and_picker_excludes_links (test_domains.DomainTest.test_repeated_links_keep_one_association_and_picker_excludes_links) ... ok
test_retry_persists_confirmation_after_model_round_trip (test_domains.DomainTest.test_retry_persists_confirmation_after_model_round_trip) ... ok
test_shared_goal_allocations_and_rotation (test_domains.DomainTest.test_shared_goal_allocations_and_rotation) ... ok
test_spontaneous_reuses_same_day_pending_occurrence (test_domains.DomainTest.test_spontaneous_reuses_same_day_pending_occurrence) ... ok
test_unique_names_and_profile_ownership (test_domains.DomainTest.test_unique_names_and_profile_ownership) ... ok
test_activity_progress_and_offline_replay_http_contract (test_http.HTTPTests.test_activity_progress_and_offline_replay_http_contract) ... ok
test_html_forms_reuse_controllers_and_render_submitted_values (test_http.HTTPTests.test_html_forms_reuse_controllers_and_render_submitted_values) ... ok
test_invalid_patch_rolls_back_partial_changes (test_http.HTTPTests.test_invalid_patch_rolls_back_partial_changes) ... ok
test_lifecycle_reminders_and_error_fields (test_http.HTTPTests.test_lifecycle_reminders_and_error_fields) ... ok
test_openapi_describes_request_and_response_models (test_http.HTTPTests.test_openapi_describes_request_and_response_models) ... ok
test_structure_endpoints_and_profile_isolation (test_http.HTTPTests.test_structure_endpoints_and_profile_isolation) ... ok
test_unlink_routes_require_a_remaining_parent (test_http.HTTPTests.test_unlink_routes_require_a_remaining_parent) ... ok

----------------------------------------------------------------------
Ran 25 tests in 0.773s

OK

python -m unittest discover -s tests -p postgres_integration.py -v
fastapi/testclient.py:1: StarletteDeprecationWarning: Using `httpx` with `starlette.testclient` is deprecated; install `httpx2` instead.
  from starlette.testclient import TestClient as TestClient  # noqa
test_api_writes_and_replays_survive_application_restart (postgres_integration.PostgresIntegration.test_api_writes_and_replays_survive_application_restart) ... ok
test_concurrent_writes_keep_both_updates (postgres_integration.PostgresIntegration.test_concurrent_writes_keep_both_updates) ... ok

----------------------------------------------------------------------
Ran 2 tests in 0.208s

OK
```
