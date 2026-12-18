# Habitudes · 12 — Maquette et prototype

Erik Mora León · M1 Sciences cognitives · Développement logiciel

Cette édition présente la maquette et le code en lecture seule. Pour exécuter le prototype, utiliser le dossier original avec les fichiers dans leurs formats natifs.

- [`Maquette.html`](#doc-081)
- [`Habitudes/Dockerfile`](#doc-032)
- [`Habitudes/Makefile`](#doc-033)
- [`Habitudes/app/__init__.py`](#doc-034)
- [`Habitudes/app/activity/router.py`](#doc-035)
- [`Habitudes/app/activity/templates/calendar.html`](#doc-036)
- [`Habitudes/app/activity/templates/log.html`](#doc-037)
- [`Habitudes/app/activity/templates/occurrence.html`](#doc-038)
- [`Habitudes/app/activity/templates/today.html`](#doc-039)
- [`Habitudes/app/backend/activity_controller.py`](#doc-040)
- [`Habitudes/app/backend/controller.py`](#doc-041)
- [`Habitudes/app/backend/errors.py`](#doc-042)
- [`Habitudes/app/backend/lifecycle_controller.py`](#doc-043)
- [`Habitudes/app/backend/models.py`](#doc-044)
- [`Habitudes/app/backend/progression_controller.py`](#doc-045)
- [`Habitudes/app/backend/reminder_controller.py`](#doc-046)
- [`Habitudes/app/backend/repository.py`](#doc-047)
- [`Habitudes/app/backend/router.py`](#doc-048)
- [`Habitudes/app/backend/structure_controller.py`](#doc-049)
- [`Habitudes/app/backend/web.py`](#doc-050)
- [`Habitudes/app/habit_structure/router.py`](#doc-051)
- [`Habitudes/app/habit_structure/templates/entity_form.html`](#doc-052)
- [`Habitudes/app/habit_structure/templates/goal.html`](#doc-053)
- [`Habitudes/app/habit_structure/templates/habit.html`](#doc-054)
- [`Habitudes/app/habit_structure/templates/habit_form.html`](#doc-055)
- [`Habitudes/app/habit_structure/templates/identities.html`](#doc-056)
- [`Habitudes/app/habit_structure/templates/identity.html`](#doc-057)
- [`Habitudes/app/habit_structure/templates/picker.html`](#doc-058)
- [`Habitudes/app/lifecycle/router.py`](#doc-059)
- [`Habitudes/app/lifecycle/templates/archives.html`](#doc-060)
- [`Habitudes/app/lifecycle/templates/confirm.html`](#doc-061)
- [`Habitudes/app/lifecycle/templates/tree.html`](#doc-062)
- [`Habitudes/app/main.py`](#doc-063)
- [`Habitudes/app/progression/router.py`](#doc-064)
- [`Habitudes/app/progression/templates/progress.html`](#doc-065)
- [`Habitudes/app/reminders/router.py`](#doc-066)
- [`Habitudes/app/reminders/templates/reminder.html`](#doc-067)
- [`Habitudes/app/sample_data.py`](#doc-068)
- [`Habitudes/app/shared/templates/base.html`](#doc-069)
- [`Habitudes/app/static/app.css`](#doc-070)
- [`Habitudes/app/static/app.js`](#doc-071)
- [`Habitudes/app/sync/router.py`](#doc-072)
- [`Habitudes/app/sync/templates/queue.html`](#doc-073)
- [`Habitudes/app/views.py`](#doc-074)
- [`Habitudes/compose.yaml`](#doc-075)
- [`Habitudes/dockerignore`](#doc-031)
- [`Habitudes/requirements-test.txt`](#doc-076)
- [`Habitudes/requirements.txt`](#doc-077)
- [`Habitudes/tests/postgres_integration.py`](#doc-078)
- [`Habitudes/tests/test_domains.py`](#doc-079)
- [`Habitudes/tests/test_http.py`](#doc-080)

---

<a id="doc-081"></a>

# Maquette.html

Fichier source · `12_Maquette_et_prototype/Maquette.html`

## Parcours de démonstration

| Écran | Affichage | Action |
|---|---|---|
| Mon objectif | Marcher trois fois par semaine, lundi, mercredi et vendredi à 18 h. | Voir le premier geste |
| Aujourd’hui | Mettre mes chaussures pendant une minute. La marche de dix minutes reste facultative. | Valider le premier geste |
| Progression | La validation fait passer le compteur de 0 à 10 XP sur les 50 nécessaires pour atteindre le niveau 2. | Recommencer |

La maquette utilise des données fictives et ne sauvegarde aucune réponse.

## Source HTML

```html
<!doctype html><html lang="fr"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Habitudes · Maquette</title>
<style>body{margin:5% auto;padding:0 6%;max-width:850px;background:#f4f6f2;color:#12383c;font:18px/1.6 system-ui}nav{display:flex;flex-wrap:wrap;gap:12px}button{background:#155955;color:white;font:inherit;border:none;border-radius:8px;padding:8px 18px;cursor:pointer}article{background:white;padding:5%;border-radius:16px;margin:26px 0}small{color:#466260}h2{font-size:30px;margin:10px 0}progress{width:100%;accent-color:#147960}button:disabled{background:#567}</style>
<small>HABITUDES　 /　 MAQUETTE INTERACTIVE · DONNÉES FICTIVES</small><h1>Devenir plus actif</h1>
<nav><button onclick="show(0)">Mon objectif</button><button onclick="show(1)">Aujourd’hui</button><button onclick="show(2)">Progression</button></nav>
<article><small>01　 /　 IDENTITÉ ET OBJECTIF</small><h2>Marcher trois fois par semaine</h2><p>Lundi, mercredi et vendredi · 18 h</p><p>Habitude choisie　 Marcher dix minutes après le travail.</p><button onclick="show(1)">Voir le premier geste →</button></article>
<article hidden><small>02　 /　 LUNDI · 18 H</small><h2>Mettre mes chaussures</h2><p>Premier geste · 1 minute</p><p>Ensuite, si je le souhaite, marcher dix minutes.</p><button id="save" onclick="done=true;this.disabled=true;this.textContent='Premier geste enregistré';show(2)">Valider le premier geste</button></article>
<article hidden aria-live="polite"><small>03　 /　 PROGRESSION DE L’HABITUDE</small><h2 id="score"></h2><progress max="50" value="0"></progress><p id="msg"></p><button onclick="location.reload()">Recommencer</button></article>
<small>Parcours reconstitué après développement · Sans connexion à la base · Aucune sauvegarde</small>
<script>let done=false;function show(i){document.querySelectorAll('article').forEach((a,j)=>a.hidden=i!==j);document.querySelector('progress').value=done?10:0;document.querySelector('#score').textContent=(done?10:0)+' / 50 XP vers le niveau 2';document.querySelector('#msg').textContent=done?'Succès minimal. La marche reste facultative.':'Aucune activité enregistrée.'}</script></html>
```

---

<a id="doc-032"></a>

# Dockerfile

Fichier source · `12_Maquette_et_prototype/Habitudes/Dockerfile`

```dockerfile
FROM python:3.11-slim AS app-base

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /srv

COPY requirements.txt .
RUN python -m pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

EXPOSE 8000
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

FROM app-base AS test
COPY requirements-test.txt .
RUN python -m pip install --no-cache-dir -r requirements-test.txt
COPY tests/ ./tests/
CMD ["python", "-m", "unittest", "discover", "-s", "tests", "-v"]

FROM app-base AS runtime
```

---

<a id="doc-033"></a>

# Makefile

Fichier source · `12_Maquette_et_prototype/Habitudes/Makefile`

```makefile
COMPOSE ?= docker compose
HOST ?= 127.0.0.1
PORT ?= 8000
export HOST PORT

.PHONY: run stop test test-postgres
run:
	$(COMPOSE) up --build

stop:
	$(COMPOSE) down

test:
	$(COMPOSE) run --build --rm --no-deps tests

test-postgres:
	$(COMPOSE) up -d --wait db
	$(COMPOSE) run --build --rm --no-deps tests python -m unittest discover -s tests -p postgres_integration.py -v
```

---

<a id="doc-034"></a>

# __init__.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/__init__.py`

```python

```

---

<a id="doc-035"></a>

# router.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/activity/router.py`

```python
from calendar import Calendar, day_abbr
from datetime import date, timedelta
from uuid import UUID, uuid4
from zoneinfo import ZoneInfo

from fastapi import APIRouter, Request
from pydantic import ValidationError
from starlette.responses import RedirectResponse

from app.backend import activity_controller as controller
from app.backend.errors import DomainError
from app.backend.models import LogInput
from app.backend.router import Tx
from app.backend.web import Form, name_map, rejected, saved
from app.views import page

router = APIRouter()
TEMPLATES = "activity/templates"


def view(ctx, occurrence):
    data = controller.occurrence_details(ctx, occurrence)
    zone = ZoneInfo(occurrence.configuration.schedule.time_zone)
    return {**data, "habit": occurrence.habit_id, "day": occurrence.scheduled_date,
            "title": occurrence.configuration.title, "kind": occurrence.habit_type.capitalize(),
            "time": occurrence.scheduled_at.astimezone(zone).strftime("%H:%M") if occurrence.scheduled_at else "Any time",
            "has_activity": controller.has_activity(occurrence), "step_records": occurrence.steps,
            "configured_steps": occurrence.configuration.steps}


@router.get("/")
def today(request: Request, ctx: Tx):
    data = controller.today(ctx)
    items = [view(ctx, ctx.records.occurrences[item["id"]]) for item in data["occurrences"]]
    earlier = [view(ctx, ctx.records.occurrences[item["id"]]) for item in data["earlier_editable"]]
    state = "new" if not ctx.records.identities else "setup" if data["setup_state"] != "ready" else "empty" if not items else ""
    return page(request, f"{TEMPLATES}/today.html", items=items, earlier=earlier,
                demo_date=data["date"], state=state, progress=data["progress"],
                logged=sum(item["has_activity"] for item in items))


@router.get("/calendrier")
def calendar(request: Request, ctx: Tx, month: str | None = None, day: date | None = None, habit: str = ""):
    month = month or ctx.today.strftime("%Y-%m")
    try:
        habit_id = UUID(habit) if habit else None
        first = date.fromisoformat(month + "-01")
        if not 1901 <= first.year <= 2099:
            raise ValueError
    except ValueError as exc:
        raise DomainError(422, "Choose a valid month and habit") from exc
    data = controller.calendar(ctx, month, day, habit_id)
    following = (first.replace(day=28) + timedelta(days=4)).replace(day=1)
    return page(request, f"{TEMPLATES}/calendar.html", month=first, selected=data["date"],
                weeks=Calendar().monthdatescalendar(first.year, first.month), marked_days=data["indicators"],
                previous=(first - timedelta(days=1)).strftime("%Y-%m"), following=following.strftime("%Y-%m"),
                filter_habit=habit_id, habits=name_map(ctx.records.habits.values()),
                items=[view(ctx, ctx.records.occurrences[item["id"]]) for item in data["occurrences"]],
                weekdays=list(day_abbr), demo_month=ctx.today.strftime("%Y-%m"))


@router.get("/occurrences/{occurrence_id}")
def occurrence_details(request: Request, occurrence_id: UUID, ctx: Tx, habit: str = ""):
    controller.refresh(ctx)
    item = controller.get_occurrence(ctx, occurrence_id)
    return page(request, f"{TEMPLATES}/occurrence.html", occurrence=view(ctx, item),
                occurrence_id=occurrence_id, filter_habit=habit)


def log_context(ctx, occurrence_id, origin):
    item = controller.get_occurrence(ctx, occurrence_id)
    return {"occurrence": view(ctx, item), "occurrence_id": occurrence_id,
            "origin": origin, "operation_id": uuid4()}


@router.post("/habitudes/{habit_id}/action")
def log_spontaneous(request: Request, habit_id: UUID, ctx: Tx):
    occurrence = controller.spontaneous(ctx, habit_id, ctx.now)
    return RedirectResponse(request.url_for("log_occurrence", occurrence_id=occurrence["id"])
                            .include_query_params(origin="habit"), status_code=303)


@router.get("/occurrences/{occurrence_id}/consigner")
def log_occurrence(request: Request, occurrence_id: UUID, ctx: Tx, origin: str = "today"):
    controller.refresh(ctx)
    return page(request, f"{TEMPLATES}/log.html", **log_context(ctx, occurrence_id, origin))


@router.post("/occurrences/{occurrence_id}/consigner")
def submit_log(request: Request, occurrence_id: UUID, form: Form, ctx: Tx, origin: str = "today"):
    context = log_context(ctx, occurrence_id, origin)
    item = controller.get_occurrence(ctx, occurrence_id)
    payload = {"operation_id": form.get("operation_id")}
    if "outcome" in form and form["outcome"] != form.get("original_outcome"):
        payload["outcome"] = form["outcome"] or None
    payload["steps"] = {key.removeprefix("step_"): value or None for key, value in form.multi_items()
                        if key.startswith("step_") and value != form.get(f"original_{key}")}
    try:
        controller.log(ctx, occurrence_id, LogInput(**payload))
    except (ValidationError, DomainError) as exc:
        rejected(request, f"{TEMPLATES}/log.html", exc, form, **context)
    if origin == "habit":
        return saved(request, "habit_details", habit_id=item.habit_id)
    if origin == "calendar":
        return saved(request, "occurrence_details", occurrence_id=occurrence_id)
    return saved(request, "today")
```

---

<a id="doc-036"></a>

# calendar.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/activity/templates/calendar.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Calendar{% endblock %}
{% block content %}
<header class="page-head"><div><h1>Calendar</h1><p>Review scheduled habits and recorded activity by date.</p></div><a class="button secondary" href="{{ url_for('calendar') }}?month={{ demo_month }}&amp;habit={{ filter_habit or '' }}">Today</a></header>
<div class="split">
  <section class="card">
    <header class="section-head">
      {% if month.year > 1901 or month.month > 1 %}<a class="button secondary small" aria-label="Previous month" href="{{ url_for('calendar') }}?month={{ previous }}&amp;habit={{ filter_habit or '' }}">←</a>{% endif %}
      <h2>{{ month.strftime('%B %Y') }}</h2>
      {% if month.year < 2099 or month.month < 12 %}<a class="button secondary small" aria-label="Next month" href="{{ url_for('calendar') }}?month={{ following }}&amp;habit={{ filter_habit or '' }}">→</a>{% endif %}
    </header>
    <div class="calendar-grid">
      {% for label in weekdays %}<span class="weekday">{{ label }}</span>{% endfor %}
      {% for week in weeks %}{% for day in week %}
        {% if day.month == month.month %}
          <a class="calendar-day" href="{{ url_for('calendar') }}?month={{ month.strftime('%Y-%m') }}&amp;day={{ day }}&amp;habit={{ filter_habit or '' }}"{% if day == selected %} aria-current="date"{% endif %} aria-label="{{ day.strftime('%B') }} {{ day.day }}{% if day in marked_days %}, recorded activity{% endif %}">{{ day.day }}{% if day in marked_days %}<span aria-hidden="true">•</span>{% endif %}</a>
        {% else %}<span class="calendar-day muted" aria-hidden="true">{{ day.day }}</span>{% endif %}
      {% endfor %}{% endfor %}
    </div>
    <p class="legend"><span aria-hidden="true">•</span> Recorded activity</p>
  </section>
  <section class="card">
    <h2>{{ selected.strftime('%A, %B') }} {{ selected.day }}</h2>
    <form method="get" action="{{ url_for('calendar') }}" class="filter">
      <input type="hidden" name="month" value="{{ month.strftime('%Y-%m') }}"><input type="hidden" name="day" value="{{ selected }}">
      <label for="habit-filter">Filter by habit</label><div class="actions"><select id="habit-filter" name="habit"><option value="">All habits</option>{% for id, habit in habits.items() %}<option value="{{ id }}"{% if filter_habit == id %} selected{% endif %}>{{ habit.name }}</option>{% endfor %}</select><button class="button secondary small">Apply</button></div>
    </form>
    {% for item in items %}
      <div class="list-row"><div class="grow"><h3>{{ item.title }}</h3><p>{{ item.time }}</p><span class="pill">{{ item.status|replace('_', ' ')|capitalize }}</span></div><a class="button secondary small" href="{{ url_for('occurrence_details', occurrence_id=item.id) }}?habit={{ filter_habit or '' }}">View details</a></div>
    {% else %}<p class="empty">No scheduled or logged occurrences for this date.</p>{% endfor %}
  </section>
</div>
{% endblock %}
```

---

<a id="doc-037"></a>

# log.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/activity/templates/log.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Log habit{% endblock %}
{% block content %}
{% if origin == 'habit' %}{% set back = url_for('habit_details', habit_id=occurrence.habit) %}{% elif origin == 'calendar' %}{% set back = url_for('occurrence_details', occurrence_id=occurrence_id) %}{% else %}{% set back = url_for('today') %}{% endif %}
<a class="back" href="{{ back }}">← Back</a>
<header class="page-head"><div><p class="eyebrow">{{ occurrence.day }} · {{ occurrence.time }} · {{ occurrence.kind }}</p><h1>Log habit</h1><p>{{ occurrence.title }}</p></div></header>
{% set values = form if form is defined else {} %}
{% if occurrence.logging_available or form is defined %}
<form class="card form-card" method="post" action="{{ url_for('submit_log', occurrence_id=occurrence_id) }}?origin={{ origin|urlencode }}">
  <input type="hidden" name="operation_id" value="{{ operation_id }}">
  {% macro options(name, choices, selected) %}
    <div class="choices">{% for value, label in choices %}<label><input type="radio" name="{{ name }}" value="{{ value }}"{% if value == selected %} checked{% endif %}> {{ label }}</label>{% endfor %}</div>
  {% endmacro %}
  {% if occurrence.kind == 'Reduce' %}
    <input type="hidden" name="original_outcome" value="{{ occurrence.outcome or '' }}">
    <fieldset class="step"><legend>Daily outcome</legend>{{ options('outcome', [('', 'Not recorded'), ('avoided_completely', 'Avoided completely'), ('reduced_partially', 'Reduced partially'), ('not_avoided', 'Not avoided')], values.get('outcome', occurrence.outcome or '')) }}</fieldset>
  {% else %}
    {% for step in occurrence.configured_steps %}{% set name = 'step_' ~ step.id %}{% set record = occurrence.step_records.get(step.id) %}
      <input type="hidden" name="original_{{ name }}" value="{{ record.status if record else '' }}">
      <fieldset class="step"><legend>{{ step.label }}</legend>{{ options(name, [('', 'Not recorded'), ('completed', 'Completed'), ('partial', 'Partially completed'), ('not_completed', 'Not completed')], values.get(name, record.status if record else '')) }}</fieldset>
    {% endfor %}
  {% endif %}
  <div class="actions"><button class="button">Save log</button><a class="button secondary" href="{{ back }}">Cancel</a></div>
</form>
{% else %}<p>This occurrence is unavailable for logging.</p>{% endif %}
{% endblock %}
```

---

<a id="doc-038"></a>

# occurrence.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/activity/templates/occurrence.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Occurrence details{% endblock %}
{% block content %}
<a class="back" href="{{ url_for('calendar') }}?month={{ occurrence.day.strftime('%Y-%m') }}&amp;day={{ occurrence.day }}&amp;habit={{ filter_habit }}">← Back to calendar</a>
<header class="page-head"><div><p class="eyebrow">{{ occurrence.day }} · {{ occurrence.kind }}</p><h1>{{ occurrence.title }}</h1><p>{{ occurrence.time }} · {{ occurrence.status|replace('_', ' ')|capitalize }}</p></div>
{% if occurrence.logging_available %}<a class="button" href="{{ url_for('log_occurrence', occurrence_id=occurrence_id) }}?origin=calendar">{{ 'Edit log' if occurrence.has_activity else 'Log habit' }}</a>{% endif %}</header>
<section class="card form-card">
  <header class="section-head"><h2>{{ 'Recorded outcome' if occurrence.kind == 'Reduce' else 'Recorded steps' }}</h2><span class="pill">{{ occurrence.confirmed_xp }} XP{% if occurrence.xp_provisional %} · Provisional{% endif %}</span></header>
  {% if occurrence.kind == 'Reduce' %}<p>{{ (occurrence.outcome or 'not recorded')|replace('_', ' ')|capitalize }}</p>{% endif %}
  {% for step in occurrence.configured_steps %}
    {% set record = occurrence.step_records.get(step.id) %}
    <div class="list-row"><div class="grow"><h3>{{ step.label }}</h3>{% if record %}<p>Action {{ record.action_at }} · Confirmed {{ record.confirmed_at }}</p>{% endif %}</div><span class="pill">{{ (record.status if record else 'not recorded')|replace('_', ' ')|capitalize }}</span></div>
  {% endfor %}
</section>
{% endblock %}
```

---

<a id="doc-039"></a>

# today.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/activity/templates/today.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Today{% endblock %}
{% block content %}
<header class="page-head"><div><p class="eyebrow">{{ demo_date.strftime('%A, %B %d, %Y') }}</p><h1>Today</h1></div><a class="button secondary" href="{{ url_for('calendar') }}">View calendar ↗</a></header>
<div class="overview">
  <section class="hero"><p class="eyebrow">Daily progress</p><div class="hero-value">{{ logged }} <span>/ {{ items|length }} occurrences logged</span></div><progress value="{{ logged }}" max="{{ items|length or 1 }}" aria-label="Occurrences logged today"></progress></section>
  <a class="card xp-card" href="{{ url_for('progress') }}"><span class="symbol" aria-hidden="true">✧</span><span class="eyebrow">Level {{ progress.level }}</span><strong>{{ progress.balance }} <small>XP</small></strong><span>View progress ↗</span></a>
</div>
{% macro occurrence_row(item) %}
<article class="card habit-row">
  <span class="symbol" aria-hidden="true">◇</span>
  <div class="grow"><h3><a href="{{ url_for('habit_details', habit_id=item.habit) }}">{{ item.title }}</a></h3>
    {% if item.configured_steps %}<p>{{ item.configured_steps[0].label }} · {{ item.configured_steps[0].duration_minutes }} min</p>{% endif %}
    <div class="meta"><span>{{ item.kind }}</span><span>{{ item.time }}</span><span>{{ item.day }}</span></div>
  </div>
  <div class="row-actions"><span class="pill">{{ item.status|replace('_', ' ')|capitalize }}</span>
    {% if item.logging_available and not item.has_activity %}<a class="button small" href="{{ url_for('log_occurrence', occurrence_id=item.id) }}">Log habit</a>
    {% else %}<a class="button secondary small" href="{{ url_for('occurrence_details', occurrence_id=item.id) }}">View details</a>{% endif %}
  </div>
</article>
{% endmacro %}
<section class="section"><header class="section-head"><h2>Your habits</h2></header>
{% if state == 'new' %}<div class="card"><h3>Start with an identity</h3><a class="button" href="{{ url_for('new_identity') }}">Create my first identity</a></div>
{% elif state == 'setup' %}<div class="card"><h3>Set up an active habit</h3><a class="button" href="{{ url_for('identities') }}">Continue setup</a></div>
{% elif state == 'empty' %}<div class="card"><h3>No habits scheduled today</h3><a class="button secondary" href="{{ url_for('identities') }}">View habits</a></div>{% endif %}
{% for item in items %}{{ occurrence_row(item) }}{% endfor %}
</section>
{% if earlier %}<section class="section"><h2>Earlier occurrences still editable</h2>{% for item in earlier %}{{ occurrence_row(item) }}{% endfor %}</section>{% endif %}
{% endblock %}
```

---

<a id="doc-040"></a>

# activity_controller.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/activity_controller.py`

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

<a id="doc-041"></a>

# controller.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/controller.py`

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

<a id="doc-042"></a>

# errors.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/errors.py`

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

<a id="doc-043"></a>

# lifecycle_controller.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/lifecycle_controller.py`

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

<a id="doc-044"></a>

# models.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/models.py`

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

<a id="doc-045"></a>

# progression_controller.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/progression_controller.py`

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

<a id="doc-046"></a>

# reminder_controller.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/reminder_controller.py`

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

<a id="doc-047"></a>

# repository.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/repository.py`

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

<a id="doc-048"></a>

# router.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/router.py`

```python
import os
from datetime import date, datetime, timezone
from typing import Annotated
from uuid import UUID
from zoneinfo import ZoneInfo

from fastapi import APIRouter, Depends, Query, Request

from . import activity_controller as activity, lifecycle_controller as lifecycle
from . import progression_controller as xp, reminder_controller as reminder, structure_controller as structure
from .controller import Context
from .models import (
    ArchiveInput, ArchivePreview, CalendarMonth, Goal, GoalDetails, GoalHabit, GoalPatch, Habit, HabitDetails,
    HabitPatch, Identity, IdentityDetails, IdentityGoal, IdentityInput, IdentityPatch, LogInput, NewGoal, NewHabit,
    OccurrenceDetails, Profile, ProgressSummary, ReminderDetails, ReminderInput, Resource,
    ScheduleDetails, Scope, SpontaneousInput, Today, TreeIdentity, XPHistory,
)

router = APIRouter(prefix="/api/v1")
LOCAL_PROFILE_ID = UUID("00000000-0000-4000-8000-000000000001")


def local_profile() -> Profile:
    zone = ZoneInfo(os.getenv("HABITS_TIME_ZONE", "America/Mexico_City"))
    return Profile(id=LOCAL_PROFILE_ID, time_zone=zone.key)


async def transaction(request: Request, profile: Annotated[Profile, Depends(local_profile)]):
    async with request.app.state.repository.transaction(profile) as records:
        yield Context(records, request.app.state.clock())


def utc_now():
    return datetime.now(timezone.utc)


Tx = Annotated[Context, Depends(transaction, scope="function")]


@router.get("/identities", response_model=list[Identity])
def identities(ctx: Tx):
    return structure.identities(ctx)


@router.post("/identities", response_model=Identity, status_code=201)
def create_identity(data: IdentityInput, ctx: Tx):
    return structure.create_identity(ctx, data)


@router.get("/identities/{identity_id}", response_model=IdentityDetails)
def identity_details(identity_id: UUID, ctx: Tx):
    activity.refresh(ctx)
    return structure.identity_details(ctx, identity_id)


@router.patch("/identities/{identity_id}", response_model=Identity)
def patch_identity(identity_id: UUID, data: IdentityPatch, ctx: Tx):
    return structure.patch_identity(ctx, identity_id, data)


@router.get("/goals", response_model=list[Goal])
def goals(ctx: Tx, available_for_identity_id: UUID | None = None):
    return structure.goals(ctx, available_for_identity_id)


@router.post("/goals", response_model=Goal, status_code=201)
def create_goal(data: NewGoal, ctx: Tx):
    return structure.create_goal(ctx, data)


@router.get("/goals/{goal_id}", response_model=GoalDetails)
def goal_details(goal_id: UUID, ctx: Tx):
    activity.refresh(ctx)
    return structure.goal_details(ctx, goal_id)


@router.patch("/goals/{goal_id}", response_model=Goal)
def patch_goal(goal_id: UUID, data: GoalPatch, ctx: Tx):
    return structure.patch_goal(ctx, goal_id, data)


@router.put("/identities/{identity_id}/goals/{goal_id}", response_model=IdentityGoal)
def link_goal(identity_id: UUID, goal_id: UUID, ctx: Tx):
    return structure.link_goal(ctx, identity_id, goal_id)


@router.delete("/identities/{identity_id}/goals/{goal_id}", status_code=204)
def unlink_goal(identity_id: UUID, goal_id: UUID, ctx: Tx):
    structure.unlink_goal(ctx, identity_id, goal_id)


@router.put("/goals/{goal_id}/completion", response_model=Goal)
def complete_goal(goal_id: UUID, ctx: Tx):
    return structure.complete_goal(ctx, goal_id)


@router.get("/habits", response_model=list[Habit])
def habits(ctx: Tx, available_for_goal_id: UUID | None = None):
    return structure.habits(ctx, available_for_goal_id)


@router.post("/habits", response_model=Habit, status_code=201)
def create_habit(data: NewHabit, ctx: Tx):
    return structure.create_habit(ctx, data)


@router.get("/habits/{habit_id}", response_model=HabitDetails)
def habit_details(habit_id: UUID, ctx: Tx):
    activity.refresh(ctx)
    return structure.habit_details(ctx, habit_id)


@router.patch("/habits/{habit_id}", response_model=HabitDetails)
def patch_habit(habit_id: UUID, data: HabitPatch, ctx: Tx):
    return structure.patch_habit(ctx, habit_id, data)


@router.put("/goals/{goal_id}/habits/{habit_id}", response_model=GoalHabit)
def link_habit(goal_id: UUID, habit_id: UUID, ctx: Tx):
    return structure.link_habit(ctx, goal_id, habit_id)


@router.delete("/goals/{goal_id}/habits/{habit_id}", status_code=204)
def unlink_habit(goal_id: UUID, habit_id: UUID, ctx: Tx):
    structure.unlink_habit(ctx, goal_id, habit_id)


@router.get("/habits/{habit_id}/schedule", response_model=ScheduleDetails)
def schedule(habit_id: UUID, ctx: Tx):
    return activity.schedule_details(ctx, habit_id)


@router.post("/habits/{habit_id}/occurrences/spontaneous", response_model=OccurrenceDetails)
def spontaneous(habit_id: UUID, data: SpontaneousInput, ctx: Tx):
    return activity.spontaneous(ctx, habit_id, data.action_at)


@router.get("/today", response_model=Today)
def today(ctx: Tx):
    return activity.today(ctx)


@router.get("/calendar", response_model=CalendarMonth)
def calendar(month: str, ctx: Tx, selected: Annotated[date | None, Query(alias="date")] = None,
             habit_id: UUID | None = None):
    return activity.calendar(ctx, month, selected, habit_id)


@router.get("/occurrences/{occurrence_id}", response_model=OccurrenceDetails)
def occurrence_details(occurrence_id: UUID, ctx: Tx):
    activity.refresh(ctx)
    return activity.occurrence_details(ctx, activity.get_occurrence(ctx, occurrence_id))


@router.post("/occurrences/{occurrence_id}/logs", response_model=OccurrenceDetails)
def log(occurrence_id: UUID, data: LogInput, ctx: Tx):
    return activity.log(ctx, occurrence_id, data)


@router.get("/progress", response_model=ProgressSummary)
def progress(ctx: Tx, scope: Scope = "profile", entity_id: UUID | None = None):
    activity.refresh(ctx)
    return xp.summary(ctx, scope, entity_id)


@router.get("/xp-events", response_model=XPHistory)
def xp_events(ctx: Tx, scope: Scope = "profile", entity_id: UUID | None = None,
              start: date | None = None, end: date | None = None,
              offset: Annotated[int, Query(ge=0)] = 0, limit: Annotated[int, Query(ge=1, le=100)] = 25):
    activity.refresh(ctx)
    return xp.history(ctx, scope, entity_id, start, end, offset, limit)


@router.get("/habits/{habit_id}/reminder", response_model=ReminderDetails)
def reminder_details(habit_id: UUID, ctx: Tx):
    return reminder.details(ctx, habit_id)


@router.put("/habits/{habit_id}/reminder", response_model=ReminderDetails)
def update_reminder(habit_id: UUID, data: ReminderInput, ctx: Tx):
    return reminder.update(ctx, habit_id, data)


@router.get("/relationship-tree", response_model=list[TreeIdentity])
def tree(ctx: Tx, identity_id: UUID | None = None, include_inactive: bool = False):
    return lifecycle.tree(ctx, identity_id, include_inactive)


@router.get("/archives")
def archives(ctx: Tx):
    return lifecycle.archives(ctx)


@router.get("/{resource}/{entity_id}/archive-preview", response_model=ArchivePreview)
def archive_preview(resource: Resource, entity_id: UUID, ctx: Tx):
    return lifecycle.preview(ctx, resource, entity_id)


@router.put("/{resource}/{entity_id}/archive", response_model=Identity | Goal | Habit)
def archive(resource: Resource, entity_id: UUID, ctx: Tx, data: ArchiveInput | None = None):
    return lifecycle.archive(ctx, resource, entity_id, data.affected_habit_ids if data else None)


@router.delete("/{resource}/{entity_id}/archive", response_model=Identity | Goal | Habit)
def restore(resource: Resource, entity_id: UUID, ctx: Tx):
    return lifecycle.restore(ctx, resource, entity_id)


@router.put("/{resource}/{entity_id}/activation", response_model=Identity | Goal | Habit)
def activate(resource: Resource, entity_id: UUID, ctx: Tx):
    return lifecycle.activate(ctx, resource, entity_id)


@router.put("/{resource}/{entity_id}/suspension", response_model=Identity | Goal | Habit)
def suspend(resource: Resource, entity_id: UUID, ctx: Tx):
    return lifecycle.suspend(ctx, resource, entity_id)
```

---

<a id="doc-049"></a>

# structure_controller.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/structure_controller.py`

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

---

<a id="doc-050"></a>

# web.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/backend/web.py`

```python
from typing import Annotated

from fastapi import Depends, Request
from fastapi.responses import RedirectResponse
from pydantic import ValidationError
from starlette.datastructures import FormData

from app.views import page

from .errors import DomainError


class FormError(Exception):
    def __init__(self, response):
        self.response = response


async def read_form(request: Request):
    return await request.form()


Form = Annotated[FormData, Depends(read_form)]


def rejected(request, template, exc, form, **context):
    if isinstance(exc, ValidationError):
        errors = [(str(error["loc"][-1]), error["msg"]) for error in exc.errors()]
        status = 422
    else:
        errors = [(exc.field, exc.message)]
        status = exc.status
    response = page(request, template, errors=errors, form=form, **context)
    response.status_code = status
    raise FormError(response)


def saved(request, route, **params):
    return RedirectResponse(request.url_for(route, **params).include_query_params(saved="1"), status_code=303)


def name_map(items):
    return {item.id: {"name": item.name if hasattr(item, "name") else item.title} for item in items}
```

---

<a id="doc-051"></a>

# router.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/router.py`

```python
from calendar import day_name
from datetime import date
from uuid import UUID

from fastapi import APIRouter, Request
from pydantic import ValidationError

from app.backend import activity_controller as activity, lifecycle_controller as lifecycle
from app.backend import structure_controller as controller
from app.backend.errors import DomainError
from app.backend.models import HabitPatch, IdentityInput, NewGoal, NewHabit
from app.backend.router import Tx
from app.backend.web import Form, name_map, rejected, saved
from app.views import page

router = APIRouter()
TEMPLATES = "habit_structure/templates"


def identity_view(ctx, item):
    data = controller.identity_details(ctx, item.id)
    return {**data, "goals": [goal.id for goal in data["goals"]],
            "xp": data["progress"].balance, "level": data["progress"].level}


def habit_view(ctx, habit):
    config = activity.configuration_for(habit, ctx.today)
    details = controller.habit_details(ctx, habit.id)
    schedule = config.schedule
    return {
        "name": habit.title, "description": habit.description, "behavior": habit.behavior,
        "kind": habit.type.capitalize(), "archived": habit.status == "archived",
        "goals": ctx.goals_for(habit.id), "icon": "◇",
        "steps": [(step.label, step.duration_minutes, step.difficulty) for step in config.steps],
        "schedule": {"unscheduled": "Unscheduled", "daily": "Every day", "weekly": "Selected days"}[schedule.frequency],
        "frequency": schedule.frequency,
        "days": [day_name[day] for day in schedule.weekdays],
        "time": ", ".join(value.strftime("%H:%M") for value in schedule.times),
        "xp": details["progress"].balance, "level": details["progress"].level,
    }


@router.get("/identites")
def identities(request: Request, ctx: Tx):
    return page(request, f"{TEMPLATES}/identities.html",
                identities={item.id: identity_view(ctx, item) for item in controller.identities(ctx)},
                goals=name_map(ctx.records.goals.values()))


@router.get("/identites/nouvelle")
def new_identity(request: Request):
    return page(request, f"{TEMPLATES}/entity_form.html", kind="identity", parent=None)


@router.post("/identites/nouvelle")
def submit_identity(request: Request, form: Form, ctx: Tx):
    try:
        item = controller.create_identity(ctx, IdentityInput(name=form.get("name"), description=form.get("description", "")))
    except (DomainError, ValidationError) as exc:
        rejected(request, f"{TEMPLATES}/entity_form.html", exc, form, kind="identity", parent=None)
    return saved(request, "identity_details", identity_id=item.id)


@router.get("/identites/{identity_id}")
def identity_details(request: Request, identity_id: UUID, ctx: Tx):
    item = ctx.get("identities", identity_id)
    activity.refresh(ctx)
    return page(request, f"{TEMPLATES}/identity.html", item=identity_view(ctx, item), identity_id=identity_id,
                goals=name_map(ctx.records.goals.values()))


@router.post("/identites/{identity_id}/activer")
def activate_identity(request: Request, identity_id: UUID, form: Form, ctx: Tx):
    item = ctx.get("identities", identity_id)
    try:
        lifecycle.activate(ctx, "identities", identity_id)
    except DomainError as exc:
        rejected(request, f"{TEMPLATES}/identity.html", exc, form, item=identity_view(ctx, item),
                 identity_id=identity_id, goals=name_map(ctx.records.goals.values()))
    return saved(request, "identity_details", identity_id=identity_id)


@router.get("/identites/{identity_id}/objectifs/nouveau")
def new_goal(request: Request, identity_id: UUID, ctx: Tx):
    parent = ctx.editable("identities", identity_id)
    return page(request, f"{TEMPLATES}/entity_form.html", kind="goal", parent=parent, parent_id=identity_id)


@router.post("/identites/{identity_id}/objectifs/nouveau")
def submit_goal(request: Request, identity_id: UUID, form: Form, ctx: Tx):
    parent = ctx.get("identities", identity_id)
    try:
        goal = controller.create_goal(ctx, NewGoal(identity_id=identity_id, title=form.get("name"),
                                                   description=form.get("description", "")))
    except (DomainError, ValidationError) as exc:
        rejected(request, f"{TEMPLATES}/entity_form.html", exc, form,
                 kind="goal", parent=parent, parent_id=identity_id)
    return saved(request, "goal_details", goal_id=goal.id)


@router.get("/objectifs/{goal_id}")
def goal_details(request: Request, goal_id: UUID, ctx: Tx):
    activity.refresh(ctx)
    data = controller.goal_details(ctx, goal_id)
    item = {**data, "name": data["title"], "identities": [identity.id for identity in data["identities"]],
            "habits": [habit.id for habit in data["habits"]], "xp": data["progress"].balance,
            "level": data["progress"].level}
    return page(request, f"{TEMPLATES}/goal.html", item=item, goal_id=goal_id,
                habits={habit.id: habit_view(ctx, habit) for habit in data["habits"]},
                identities=name_map(data["identities"]))


def goal_picker(ctx, identity_id):
    parent = ctx.editable("identities", identity_id)
    options = [(goal.id, goal.title, ", ".join(ctx.records.identities[i].name for i in ctx.identities_for(goal.id)))
               for goal in controller.goals(ctx, identity_id)]
    return {"resource": "goal", "options": options, "parent": parent, "parent_id": identity_id}


@router.get("/identites/{identity_id}/objectifs/associer")
def pick_goal(request: Request, identity_id: UUID, ctx: Tx):
    return page(request, f"{TEMPLATES}/picker.html", **goal_picker(ctx, identity_id))


@router.post("/identites/{identity_id}/objectifs/associer")
def link_goal(request: Request, identity_id: UUID, form: Form, ctx: Tx):
    context = goal_picker(ctx, identity_id)
    try:
        controller.link_goal(ctx, identity_id, UUID(str(form.get("selection"))))
    except (DomainError, ValueError) as exc:
        error = exc if isinstance(exc, DomainError) else DomainError(422, "Select a goal", "selection")
        rejected(request, f"{TEMPLATES}/picker.html", error, form, **context)
    return saved(request, "identity_details", identity_id=identity_id)


def habit_picker(ctx, goal_id):
    parent = ctx.editable("goals", goal_id)
    options = [(habit.id, habit.title, ", ".join(ctx.records.goals[i].title for i in ctx.goals_for(habit.id)))
               for habit in controller.habits(ctx, goal_id)]
    return {"resource": "habit", "options": options, "parent": {"name": parent.title}, "parent_id": goal_id}


@router.get("/objectifs/{goal_id}/habitudes/associer")
def pick_habit(request: Request, goal_id: UUID, ctx: Tx):
    return page(request, f"{TEMPLATES}/picker.html", **habit_picker(ctx, goal_id))


@router.post("/objectifs/{goal_id}/habitudes/associer")
def link_habit(request: Request, goal_id: UUID, form: Form, ctx: Tx):
    context = habit_picker(ctx, goal_id)
    try:
        controller.link_habit(ctx, goal_id, UUID(str(form.get("selection"))))
    except (DomainError, ValueError) as exc:
        error = exc if isinstance(exc, DomainError) else DomainError(422, "Select a habit", "selection")
        rejected(request, f"{TEMPLATES}/picker.html", error, form, **context)
    return saved(request, "goal_details", goal_id=goal_id)


def habit_form(ctx, goal_id, habit=None):
    parent = ctx.get("goals", goal_id)
    return {"item": habit_view(ctx, habit) if habit else None, "parent": {"name": parent.title},
            "goal_id": goal_id, "weekdays": list(day_name), "time_zone": ctx.zone.key}


def habit_payload(form):
    kind = form.get("kind", "build").lower()
    steps = []
    if kind == "build":
        steps.append({"label": form.get("first_action"), "duration_minutes": form.get("first_duration") or 2,
                      "difficulty": form.get("first_difficulty") or 1})
        steps.extend({"label": label, "duration_minutes": duration or None, "difficulty": difficulty}
                     for label, duration, difficulty in zip(form.getlist("step_label"), form.getlist("step_duration"),
                                                             form.getlist("step_difficulty"), strict=True))
    days = [i for i, label in enumerate(day_name) if label in form.getlist("days")]
    times = [value.strip() for value in form.get("scheduled_time", "").split(",") if value.strip()]
    return {
        "title": form.get("title"), "description": form.get("description", ""), "type": kind,
        "behavior": form.get("behavior") or None, "steps": steps,
        "schedule": {"frequency": form.get("frequency"), "weekdays": days, "times": times},
    }


@router.get("/habitudes/nouvelle")
def new_habit(request: Request, goal: UUID, ctx: Tx):
    ctx.editable("goals", goal)
    return page(request, f"{TEMPLATES}/habit_form.html", **habit_form(ctx, goal))


@router.post("/habitudes/nouvelle")
def submit_habit(request: Request, goal: UUID, form: Form, ctx: Tx):
    context = habit_form(ctx, goal)
    try:
        habit = controller.create_habit(ctx, NewHabit(goal_id=goal, **habit_payload(form)))
    except (DomainError, ValidationError, ValueError) as exc:
        error = exc if isinstance(exc, (DomainError, ValidationError)) else DomainError(422, "Invalid steps", "steps")
        rejected(request, f"{TEMPLATES}/habit_form.html", error, form, **context)
    return saved(request, "habit_details", habit_id=habit.id)


@router.get("/habitudes/{habit_id}")
def habit_details(request: Request, habit_id: UUID, ctx: Tx):
    habit = ctx.get("habits", habit_id)
    activity.refresh(ctx)
    item = habit_view(ctx, habit)
    occurrences = sorted([o for o in ctx.records.occurrences.values() if o.habit_id == habit_id],
                         key=activity.sort_key, reverse=True)
    actionable = next((o for o in reversed(occurrences) if o.scheduled_date == ctx.today and activity.can_log(ctx, o)), None)
    reminder = ctx.records.reminders.get(habit_id)
    upcoming = [o for o in reversed(occurrences) if o.scheduled_date >= ctx.today and o.cancelled_at is None
                and not o.spontaneous]
    return page(request, f"{TEMPLATES}/habit.html", item=item, habit_id=habit_id,
                goals=name_map(ctx.records.goals.values()), month=ctx.today.strftime("%Y-%m"),
                occurrence=actionable, active=bool(ctx.active_paths(habit_id)[1]), upcoming=upcoming[:1],
                reminder_enabled=bool(reminder and reminder.enabled),
                history=[(o, activity.status(ctx, o)) for o in occurrences if activity.has_activity(o)][:5])


@router.get("/habitudes/{habit_id}/modifier")
def edit_habit(request: Request, habit_id: UUID, ctx: Tx):
    habit = ctx.editable("habits", habit_id)
    return page(request, f"{TEMPLATES}/habit_form.html", **habit_form(ctx, ctx.goals_for(habit_id)[0], habit))


@router.post("/habitudes/{habit_id}/modifier")
def submit_habit_edit(request: Request, habit_id: UUID, form: Form, ctx: Tx):
    habit = ctx.get("habits", habit_id)
    context = habit_form(ctx, ctx.goals_for(habit_id)[0], habit)
    try:
        payload = habit_payload(form)
        if form.get("effective_date"):
            payload["effective_date"] = date.fromisoformat(form["effective_date"])
        controller.patch_habit(ctx, habit_id, HabitPatch(**payload))
    except (DomainError, ValidationError, ValueError) as exc:
        error = exc if isinstance(exc, (DomainError, ValidationError)) else DomainError(422, "Invalid form values")
        rejected(request, f"{TEMPLATES}/habit_form.html", error, form, **context)
    return saved(request, "habit_details", habit_id=habit_id)
```

---

<a id="doc-052"></a>

# entity_form.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/templates/entity_form.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}New {{ kind }}{% endblock %}
{% block content %}
{% if parent %}{% set back = url_for('identity_details', identity_id=parent_id) %}{% set submit = url_for('submit_goal', identity_id=parent_id) %}{% else %}{% set back = url_for('identities') %}{% set submit = url_for('submit_identity') %}{% endif %}
<a class="back" href="{{ back }}">← {% if parent %}{{ parent.name }}{% else %}My identities{% endif %}</a>
<header class="page-head"><div><h1>New {{ kind }}</h1>{% if parent %}<p>Linked identity · {{ parent.name }}</p>{% endif %}</div></header>
<form class="card form-card" method="post" action="{{ submit }}">
  <label class="field" for="name">{% if kind == 'identity' %}Who do you want to become?{% else %}Goal title{% endif %}<input id="name" name="name" maxlength="120" value="{{ form.get('name', '') if form is defined else '' }}" required placeholder="{{ 'A more active person' if kind == 'identity' else 'Move more each week' }}"></label>
  <label class="field">Description<textarea name="description">{{ form.get('description', '') if form is defined else '' }}</textarea></label>
  <div class="actions"><button class="button">Save {{ kind }}</button><a class="button secondary" href="{{ back }}">Cancel</a></div>
</form>
{% endblock %}
```

---

<a id="doc-053"></a>

# goal.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/templates/goal.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}{{ item.name }}{% endblock %}
{% block content %}
<nav class="breadcrumbs" aria-label="Breadcrumb"><a href="{{ url_for('identities') }}">My identities</a><span aria-hidden="true">/</span><a href="{{ url_for('identity_details', identity_id=item.identities[0]) }}">{{ identities[item.identities[0]].name }}</a></nav>
<header class="page-head"><div><p class="eyebrow">Goal</p><h1>{{ item.name }}</h1><span class="pill">{{ item.status|replace("_", " ")|capitalize }}</span></div><a class="button secondary" href="{{ url_for('progress') }}?scope=goal&amp;entity={{ goal_id }}">{{ item.xp }} XP · Level {{ item.level }}</a></header>
<section class="card"><header class="section-head"><h2>Linked habits</h2><div class="actions"><a class="button small" href="{{ url_for('new_habit') }}?goal={{ goal_id }}">+ Create a habit</a><a class="button secondary small" href="{{ url_for('pick_habit', goal_id=goal_id) }}">Link an existing habit</a></div></header>
{% for id in item.habits %}<div class="list-row"><span class="symbol" aria-hidden="true">{{ habits[id].icon }}</span><div class="grow"><h3>{{ habits[id].name }}</h3><p>{{ habits[id].kind }} · {{ habits[id].schedule }}</p></div><a class="text-link" href="{{ url_for('habit_details', habit_id=id) }}">View habit →</a></div>{% else %}<p class="empty">No habits linked yet.</p>{% endfor %}</section>
<section class="card section"><h2>Linked identities</h2><ul class="link-list">{% for id in item.identities %}<li><a href="{{ url_for('identity_details', identity_id=id) }}">{{ identities[id].name }}</a></li>{% endfor %}</ul></section>
<div class="section"><a class="button secondary" href="{{ url_for('lifecycle_confirmation', resource='goals', entity_id=goal_id, action='restore' if item.status == 'archived' else 'archive') }}">{{ 'Restore' if item.status == 'archived' else 'Archive' }} goal</a></div>
{% endblock %}
```

---

<a id="doc-054"></a>

# habit.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/templates/habit.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}{{ item.name }}{% endblock %}
{% block content %}
<nav class="breadcrumbs" aria-label="Breadcrumb"><a href="{{ url_for('identities') }}">My identities</a><span aria-hidden="true">/</span><a href="{{ url_for('goal_details', goal_id=item.goals[0]) }}">{{ goals[item.goals[0]].name }}</a></nav>
<header class="page-head"><div><p class="eyebrow">{{ item.kind }} habit</p><h1>{{ item.name }}</h1>{% if item.archived %}<span class="pill">Archived</span>{% endif %}</div>
<div class="actions">{% if item.archived %}<a class="button" href="{{ url_for('archive_confirmation', habit_id=habit_id, action='restore') }}">Restore</a>{% else %}<a class="button secondary" href="{{ url_for('edit_habit', habit_id=habit_id) }}">Edit</a>{% if occurrence %}<a class="button" href="{{ url_for('log_occurrence', occurrence_id=occurrence.id) }}?origin=habit">Log today</a>{% elif active %}<form method="post" action="{{ url_for('log_spontaneous', habit_id=habit_id) }}"><button class="button">Log an action</button></form>{% endif %}{% endif %}</div></header>
<div class="split">
  <section class="card"><h2>{{ "Behavior to reduce" if item.behavior else "Steps" }}</h2>{% if item.behavior %}<p>{{ item.behavior }}</p>{% endif %}{% for label, duration, difficulty in item.steps %}
    <div class="list-row"><span class="symbol" aria-hidden="true">{{ loop.index }}</span><div><h3>{{ label }}</h3><p>{{ duration }} min · Difficulty {{ difficulty }}{% if loop.first %} · First action{% else %} · Optional{% endif %}</p></div></div>
  {% endfor %}</section>
  <div class="stack">
    <section class="card"><h2>Schedule</h2><p>{{ item.schedule }}{% if item.time %} · {{ item.time }}{% endif %}</p>
    {% for next in upcoming %}<p>Next occurrence · {{ next.scheduled_date }}</p>{% endfor %}
    {% if not item.archived %}<a class="text-link" href="{{ url_for('reminder', habit_id=habit_id) }}">Configure reminder →</a><p>Reminder {{ 'on' if reminder_enabled else 'off' }}</p>{% endif %}</section>
    <section class="card"><h2>Progress</h2><p>{{ item.xp }} XP · Level {{ item.level }}</p><a class="text-link" href="{{ url_for('progress') }}?scope=habit&amp;entity={{ habit_id }}">View habit progress →</a></section>
  </div>
</div>
<section class="card section"><header class="section-head"><h2>Recent activity</h2><a class="button secondary small" href="{{ url_for('calendar') }}?month={{ month }}&amp;habit={{ habit_id }}">View history</a></header>
{% for entry, state in history %}<div class="list-row"><span class="grow">{{ entry.scheduled_date }} · {{ state|replace('_', ' ')|capitalize }}</span><a class="text-link" href="{{ url_for('occurrence_details', occurrence_id=entry.id) }}?habit={{ habit_id }}">View details →</a></div>{% else %}<p>No recorded activity.</p>{% endfor %}</section>
{% if not item.archived %}<div class="section"><a class="button secondary" href="{{ url_for('archive_confirmation', habit_id=habit_id, action='archive') }}">Archive habit</a></div>{% endif %}
{% endblock %}
```

---

<a id="doc-055"></a>

# habit_form.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/templates/habit_form.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}{{ 'Edit habit' if item else 'New habit' }}{% endblock %}
{% block content %}
{% set values = form if form is defined else {} %}
{% set back = request.url_for('habit_details', habit_id=request.path_params.habit_id) if item else url_for('goal_details', goal_id=goal_id) %}
{% set kind = values.get('kind', item.kind if item else 'Build') %}
<a class="back" href="{{ back }}">← {{ item.name if item else parent.name }}</a>
<header class="page-head"><div><h1>{{ 'Edit habit' if item else 'New habit' }}</h1><p>Linked goal · {{ parent.name }}</p></div></header>
<form class="stack form-card" method="post">
  <section class="card"><h2>Habit</h2><div class="fields">
    <label class="field">Title<input name="title" maxlength="120" required value="{{ values.get('title', item.name if item else '') }}"></label>
    <label class="field">Type<select name="kind">{% for option in ['Build', 'Reduce'] %}<option{% if option == kind %} selected{% endif %}>{{ option }}</option>{% endfor %}</select></label>
    <label class="field">Description<textarea name="description">{{ values.get('description', item.description if item else '') }}</textarea></label>
    <label class="field">Behavior to reduce<input name="behavior" value="{{ values.get('behavior', item.behavior or '' if item else '') }}"></label>
  </div></section>
  <section class="card" data-step-editor><h2>Build habit steps</h2>
    {% set first = item.steps[0] if item and item.steps else ['', 2, 1] %}
    <div class="step fields">
      <label class="field">First action<input name="first_action" value="{{ values.get('first_action', first[0]) }}"></label>
      <label class="field">Minutes<input name="first_duration" type="number" min="0.1" max="2" step="0.1" value="{{ values.get('first_duration', first[1]) }}"></label>
      <label class="field">Difficulty<input name="first_difficulty" type="number" min="1" max="5" value="{{ values.get('first_difficulty', first[2]) }}"></label>
    </div>
    {% macro extra_step(label='', duration='', difficulty=1) %}
      <fieldset class="step extra-step"><legend>Optional step</legend><div class="fields">
        <label class="field">Action<input name="step_label" value="{{ label }}"></label>
        <label class="field">Minutes<input name="step_duration" type="number" min="0.1" step="0.1" value="{{ duration or '' }}"></label>
        <label class="field">Difficulty<input name="step_difficulty" type="number" min="1" max="5" value="{{ difficulty }}"></label>
      </div><div class="actions"><button type="button" class="button secondary small" data-step-action="up">Move up</button><button type="button" class="button secondary small" data-step-action="down">Move down</button><button type="button" class="button secondary small" data-step-action="remove">Remove step</button></div></fieldset>
    {% endmacro %}
    <div data-extra-steps>
    {% if form is defined %}
      {% for label in form.getlist('step_label') %}{{ extra_step(label, form.getlist('step_duration')[loop.index0], form.getlist('step_difficulty')[loop.index0]) }}{% endfor %}
    {% elif item %}
      {% for label, duration, difficulty in item.steps[1:] %}{{ extra_step(label, duration, difficulty) }}{% endfor %}
    {% endif %}
    </div>
    <template data-step-template>{{ extra_step() }}</template>
    <button type="button" class="button secondary small" data-step-action="add">+ Add a step</button>
  </section>
  <section class="card"><h2>Schedule</h2>
    <div class="fields">
      {% set frequency = values.get('frequency', item.frequency if item else 'unscheduled') %}
      <label class="field">Frequency<select name="frequency">{% for value, label in [('unscheduled','Unscheduled'),('daily','Every day'),('weekly','Selected days')] %}<option value="{{ value }}"{% if value == frequency %} selected{% endif %}>{{ label }}</option>{% endfor %}</select></label>
      <label class="field">Local times <small>{{ time_zone }} · Use commas between times</small><input name="scheduled_time" placeholder="07:30, 18:00" value="{{ values.get('scheduled_time', item.time if item else '') }}"></label>
      {% if item %}<label class="field">Apply on <small>Defaults to tomorrow</small><input name="effective_date" type="date" value="{{ values.get('effective_date', '') }}"></label>{% endif %}
    </div>
    {% set days = form.getlist('days') if form is defined else item.days if item else [] %}
    <fieldset><legend>Days of the week</legend><div class="choices">{% for day in weekdays %}<label><input type="checkbox" name="days" value="{{ day }}"{% if day in days %} checked{% endif %}> {{ day }}</label>{% endfor %}</div></fieldset>
  </section>
  <div class="actions"><button class="button">Save habit</button><a class="button secondary" href="{{ back }}">Cancel</a></div>
</form>
{% endblock %}
```

---

<a id="doc-056"></a>

# identities.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/templates/identities.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}My identities{% endblock %}
{% block content %}
<header class="page-head"><div><h1>My identities</h1><p>Connect who you want to become with the goals and habits you practice.</p></div><a class="button" href="{{ url_for('new_identity') }}">+ New identity</a></header>
<div class="card-grid">
  {% for id, item in identities.items() %}
  <article class="card">
    <span class="symbol" aria-hidden="true">◇</span><span class="pill right">{{ item.status }}</span>
    <h2 class="card-title"><a href="{{ url_for('identity_details', identity_id=id) }}">{{ item.name }}</a></h2>
    {% for goal in item.goals %}<p>{{ goals[goal].name }}</p>{% else %}<p>No linked goals</p>{% endfor %}
    <a class="text-link" href="{{ url_for('identity_details', identity_id=id) }}">View identity →</a>
  </article>
  {% endfor %}
</div>
<div class="actions section"><a class="button secondary" href="{{ url_for('tree') }}">View tree</a><a class="button secondary" href="{{ url_for('archives') }}">View archives</a></div>
{% endblock %}
```

---

<a id="doc-057"></a>

# identity.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/templates/identity.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}{{ item.name }}{% endblock %}
{% block content %}
<a class="back" href="{{ url_for('identities') }}">← My identities</a>
<header class="page-head"><div><p class="eyebrow">Identity</p><h1>{{ item.name }}</h1><span class="pill">{{ item.status }}</span></div><a class="button secondary" href="{{ url_for('progress') }}?scope=identity&amp;entity={{ identity_id }}">{{ item.xp }} XP · Level {{ item.level }}</a></header>
{% if item.status in ['under_development', 'suspended'] %}<form method="post" class="section" action="{{ url_for('activate_identity', identity_id=identity_id) }}"><button class="button">Activate identity</button></form>{% endif %}
<section class="card">
  <header class="section-head"><h2>Linked goals</h2><div class="actions"><a class="button small" href="{{ url_for('new_goal', identity_id=identity_id) }}">+ Create a goal</a><a class="button secondary small" href="{{ url_for('pick_goal', identity_id=identity_id) }}">Link an existing goal</a></div></header>
  {% for id in item.goals %}<div class="list-row"><h3 class="grow">{{ goals[id].name }}</h3><a class="text-link" href="{{ url_for('goal_details', goal_id=id) }}">View goal →</a></div>{% else %}<p class="empty">No goals linked yet.</p>{% endfor %}
</section>
<div class="section"><a class="button secondary" href="{{ url_for('lifecycle_confirmation', resource='identities', entity_id=identity_id, action='restore' if item.status == 'archived' else 'archive') }}">{{ 'Restore' if item.status == 'archived' else 'Archive' }} identity</a></div>
{% endblock %}
```

---

<a id="doc-058"></a>

# picker.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/habit_structure/templates/picker.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Link a {{ resource }}{% endblock %}
{% block content %}
{% if resource == 'goal' %}
  {% set back = url_for('identity_details', identity_id=parent_id) %}
  {% set create = url_for('new_goal', identity_id=parent_id) %}
{% else %}
  {% set back = url_for('goal_details', goal_id=parent_id) %}
  {% set create = url_for('new_habit') ~ '?goal=' ~ parent_id %}
{% endif %}
<a class="back" href="{{ back }}">← {{ parent.name }}</a>
<header class="page-head"><div><h1>Link an existing {{ resource }}</h1><p>Add a relationship to {{ parent.name }}.</p></div></header>
<form class="card form-card" method="post">
  {% for id, name, relationships in options %}
  <label class="option"><input type="radio" name="selection" value="{{ id }}" {% if form is defined and form.get("selection") == id|string %}checked{% endif %} required><span><strong>{{ name }}</strong><small>Currently linked to {{ relationships }}</small></span></label>
  {% else %}<p>No available {{ resource }}s to link.</p>{% endfor %}
  <div class="actions">{% if options %}<button class="button">Link {{ resource }}</button>{% endif %}<a class="button secondary" href="{{ create }}">Create a {{ resource }}</a><a class="button secondary" href="{{ back }}">Cancel</a></div>
</form>
{% endblock %}
```

---

<a id="doc-059"></a>

# router.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/lifecycle/router.py`

```python
from typing import Literal
from uuid import UUID

from fastapi import APIRouter, Request

from app.backend import lifecycle_controller as controller
from app.backend.errors import DomainError
from app.backend.models import Resource
from app.backend.router import Tx
from app.backend.web import Form, name_map, rejected, saved
from app.views import page

router = APIRouter()
TEMPLATES = "lifecycle/templates"
DETAILS = {"identities": ("identity_details", "identity_id"), "goals": ("goal_details", "goal_id"),
           "habits": ("habit_details", "habit_id")}
Action = Literal["archive", "restore"]


@router.get("/arbre")
def tree(request: Request, ctx: Tx, identity: str = "", include_inactive: bool = False):
    try:
        selected = UUID(identity) if identity else None
    except ValueError as exc:
        raise DomainError(422, "Choose a valid identity", "identity") from exc
    return page(request, f"{TEMPLATES}/tree.html", branches=controller.tree(ctx, selected, include_inactive),
                identities=name_map(ctx.records.identities.values()), selected=selected, include_inactive=include_inactive)


@router.get("/archives")
def archives(request: Request, ctx: Tx):
    return page(request, f"{TEMPLATES}/archives.html", groups=controller.archives(ctx), details=DETAILS)


def archive_context(ctx, resource, entity_id, action):
    item = ctx.get(resource, entity_id)
    endpoint, parameter = DETAILS[resource]
    data = controller.preview(ctx, resource, entity_id)
    return {"item": item, "entity_id": entity_id, "resource": resource, "action": action,
            "singular": {"identities": "identity", "goals": "goal", "habits": "habit"}[resource],
            "detail_endpoint": endpoint, "params": {parameter: entity_id}, "affected": data["affected_habit_ids"],
            "habits": ctx.records.habits}


def render_confirmation(request, ctx, resource, entity_id, action):
    return page(request, f"{TEMPLATES}/confirm.html", **archive_context(ctx, resource, entity_id, action))


def confirm(request, ctx, resource, entity_id, action, form):
    try:
        if action == "archive":
            expected = {UUID(str(value)) for value in form.getlist("affected_habit_ids")}
            controller.archive(ctx, resource, entity_id, expected)
        else:
            controller.restore(ctx, resource, entity_id)
    except (ValueError, DomainError) as exc:
        error = exc if isinstance(exc, DomainError) else DomainError(422, "Invalid archive confirmation")
        rejected(request, f"{TEMPLATES}/confirm.html", error, form,
                 **archive_context(ctx, resource, entity_id, action))
    route, parameter = DETAILS[resource]
    return saved(request, route, **{parameter: entity_id})


@router.get("/habitudes/{habit_id}/archive/{action}")
def archive_confirmation(request: Request, habit_id: UUID, action: Action, ctx: Tx):
    return render_confirmation(request, ctx, "habits", habit_id, action)


@router.post("/habitudes/{habit_id}/archive/{action}")
def submit_archive(request: Request, habit_id: UUID, action: Action, form: Form, ctx: Tx):
    return confirm(request, ctx, "habits", habit_id, action, form)


@router.get("/cycle/{resource}/{entity_id}/{action}")
def lifecycle_confirmation(request: Request, resource: Resource, entity_id: UUID, action: Action, ctx: Tx):
    return render_confirmation(request, ctx, resource, entity_id, action)


@router.post("/cycle/{resource}/{entity_id}/{action}")
def submit_lifecycle(request: Request, resource: Resource, entity_id: UUID, action: Action, form: Form, ctx: Tx):
    return confirm(request, ctx, resource, entity_id, action, form)
```

---

<a id="doc-060"></a>

# archives.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/lifecycle/templates/archives.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Archives{% endblock %}
{% block content %}
<header class="page-head"><div><h1>Archives</h1><p>Open archived items to review their history.</p></div></header>
<div class="stack">
  {% for resource, items in groups.items() %}{% set route, parameter = details[resource] %}
  <section class="card"><h2>{{ resource|capitalize }}</h2>
    {% for item in items %}<div class="list-row"><div class="grow"><h3><a href="{{ url_for(route, **{parameter: item.id}) }}">{{ item.name or item.title }}</a></h3><p>Archived {{ item.archived_at.date() }}</p></div><a class="button secondary small" href="{{ url_for('lifecycle_confirmation', resource=resource, entity_id=item.id, action='restore') }}">Restore</a></div>
    {% else %}<p>No archived {{ resource }}.</p>{% endfor %}
  </section>
  {% endfor %}
</div>
{% endblock %}
```

---

<a id="doc-061"></a>

# confirm.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/lifecycle/templates/confirm.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}{{ action|capitalize }} {{ singular }}{% endblock %}
{% block content %}
{% set back = url_for(detail_endpoint, **params) %}
<a class="back" href="{{ back }}">← {{ item.name or item.title }}</a>
<header class="page-head"><div><h1>{{ action|capitalize }} {{ singular }}</h1><p>{{ item.name or item.title }}</p></div></header>
<form class="card form-card" method="post">
  {% if action == 'archive' %}
  <p>Archiving preserves recorded history. Habits that lose their last active path stop accruing XP and penalties.</p>
  {% if affected %}<h2>Habits that will become inactive</h2><ul>{% for id in affected %}<li>{{ habits[id].title }}<input type="hidden" name="affected_habit_ids" value="{{ id }}"></li>{% endfor %}</ul>{% endif %}
  {% else %}<p>Restoring returns the {{ singular }} to its previous state and preserves its history.</p>{% endif %}
  <div class="actions"><button class="button">{{ action|capitalize }} {{ singular }}</button><a class="button secondary" href="{{ back }}">Cancel</a></div>
</form>
{% endblock %}
```

---

<a id="doc-062"></a>

# tree.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/lifecycle/templates/tree.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Relationship tree{% endblock %}
{% block content %}
<header class="page-head"><div><h1>Relationship tree</h1></div><a class="button secondary" href="{{ url_for('identities') }}">My identities</a></header>
<form class="card filter" method="get"><label for="tree-identity">Filter by identity</label><div class="actions">
<select id="tree-identity" name="identity"><option value="">All identities</option>{% for id, item in identities.items() %}<option value="{{ id }}"{% if selected == id %} selected{% endif %}>{{ item.name }}</option>{% endfor %}</select>
<label><input type="checkbox" name="include_inactive" value="true"{% if include_inactive %} checked{% endif %}> Include inactive records</label><button class="button secondary small">Apply</button></div></form>
<div class="stack section">
{% for identity in branches %}
  <details class="card tree" open><summary>{{ identity.name }}</summary><div class="branch"><a class="text-link" href="{{ url_for('identity_details', identity_id=identity.id) }}">View identity →</a>
  {% for goal in identity.goals %}<details class="tree" open><summary>{{ goal.title }}</summary><div class="branch">
    <a class="text-link" href="{{ url_for('goal_details', goal_id=goal.id) }}">View goal →</a>
    {% for habit in goal.habits %}<details class="tree"><summary>{{ habit.title }}</summary><div class="branch"><a class="text-link" href="{{ url_for('habit_details', habit_id=habit.id) }}">View habit →</a>
    {% if habit.steps %}<ol>{% for step in habit.steps %}<li>{{ step.label }}</li>{% endfor %}</ol>{% endif %}
    </div></details>{% endfor %}
  </div></details>{% endfor %}
  </div></details>
{% else %}<p class="empty">No identities match this filter.</p>{% endfor %}
</div>
{% endblock %}
```

---

<a id="doc-063"></a>

# main.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/main.py`

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from fastapi.staticfiles import StaticFiles

from app.activity.router import router as activity
from app.backend.errors import DomainError
from app.backend.repository import PostgresRepository, Repository
from app.backend.router import router as api, utc_now
from app.backend.web import FormError
from app.habit_structure.router import router as habit_structure
from app.lifecycle.router import router as lifecycle
from app.progression.router import router as progression
from app.reminders.router import router as reminders
from app.sync.router import router as sync
from app.views import APP_DIR

def create_app(repository: Repository | None = None, clock=utc_now):
    @asynccontextmanager
    async def lifespan(app):
        await app.state.repository.initialize()
        yield

    app = FastAPI(title="Projet Habitudes", lifespan=lifespan)
    app.state.repository = repository if repository is not None else PostgresRepository()
    app.state.clock = clock
    app.mount("/static", StaticFiles(directory=APP_DIR / "static"), name="static")

    @app.exception_handler(DomainError)
    async def domain_error(request: Request, exc: DomainError):
        return JSONResponse(
            status_code=exc.status,
            content={"detail": [{"loc": ["request", exc.field] if exc.field else ["request"],
                                 "msg": exc.message, "type": "domain_error"}]},
        )

    @app.exception_handler(FormError)
    async def form_error(request: Request, exc: FormError):
        return exc.response

    for router in (activity, habit_structure, progression, reminders, lifecycle, sync, api):
        app.include_router(router)
    return app


app = create_app()
```

---

<a id="doc-064"></a>

# router.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/progression/router.py`

```python
from uuid import UUID

from fastapi import APIRouter, Request

from app.backend import activity_controller as activity, progression_controller as controller
from app.backend.errors import DomainError
from app.backend.models import Scope
from app.backend.router import Tx
from app.backend.web import name_map
from app.views import page

router = APIRouter()


@router.get("/progression")
def progress(request: Request, ctx: Tx, scope: Scope = "profile", entity: str = ""):
    try:
        selected = UUID(entity) if entity else None
    except ValueError as exc:
        raise DomainError(422, "Choose a valid entity", "entity") from exc
    resource = {"habit": "habits", "goal": "goals", "identity": "identities"}.get(scope)
    options = name_map(getattr(ctx.records, resource).values()) if resource else {}
    activity.refresh(ctx)
    if not resource or selected:
        summary = controller.summary(ctx, scope, selected)
        events = controller.history(ctx, scope, selected, None, None, 0, 25)["items"]
        key = controller.scope_key(ctx, scope, selected)
    else:
        summary, events, key = None, [], None
    return page(request, "progression/templates/progress.html", scope=scope, options=options,
                entity=selected, selected=options.get(selected), summary=summary, events=events,
                key=key, occurrences=ctx.records.occurrences)
```

---

<a id="doc-065"></a>

# progress.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/progression/templates/progress.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Progress{% endblock %}
{% block content %}
<header class="page-head"><div><h1>Progress</h1><p>Review your XP balance, level, and recent activity.</p></div></header>
<nav class="tabs" aria-label="Progress scope">
{% for key, label in [('profile', 'Overall'), ('habit', 'By habit'), ('goal', 'By goal'), ('identity', 'By identity')] %}
<a href="{{ url_for('progress') }}?scope={{ key }}"{% if key == scope %} aria-current="page"{% endif %}>{{ label }}</a>
{% endfor %}
</nav>
{% if scope != 'profile' %}
<form class="card filter section" method="get"><input type="hidden" name="scope" value="{{ scope }}"><label for="progress-entity">Choose {{ 'an' if scope == 'identity' else 'a' }} {{ scope }}</label><div class="actions"><select id="progress-entity" name="entity" required><option value="">Select one</option>{% for id, item in options.items() %}<option value="{{ id }}"{% if entity == id %} selected{% endif %}>{{ item.name }}</option>{% endfor %}</select><button class="button secondary small">View progress</button></div></form>
{% endif %}
{% if summary %}
<div class="overview section">
  <section class="hero"><div class="hero-rings" aria-hidden="true"></div><p class="eyebrow">{{ selected.name if selected else 'Overall balance' }}</p><div class="hero-value">{{ summary.balance }} <span>XP</span></div></section>
  <section class="card xp-card"><span class="symbol" aria-hidden="true">✧</span><span class="eyebrow">Current level</span><strong>{{ summary.level }}</strong><span>{{ summary.next_threshold - summary.balance }} XP to the next level</span></section>
</div>
{% endif %}
<section class="card section"><h2>XP history</h2>
{% for event in events %}
<div class="list-row"><div class="grow"><h3>{{ occurrences[event.occurrence_id].configuration.title }}</h3><p>{{ event.reason|replace('_', ' ')|capitalize }}{% if event.effective != event.theoretical %} · {{ event.theoretical }} XP before cap{% endif %}</p></div><span class="pill">{{ '%+d'|format(event.allocations[key]) }} XP</span><a class="text-link" href="{{ url_for('occurrence_details', occurrence_id=event.occurrence_id) }}">View entry →</a></div>
{% else %}<p class="empty">No XP changes for this selection.</p>{% endfor %}
</section>
{% endblock %}
```

---

<a id="doc-066"></a>

# router.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/reminders/router.py`

```python
from uuid import UUID

from fastapi import APIRouter, Request
from pydantic import ValidationError

from app.backend import reminder_controller as controller
from app.backend.errors import DomainError
from app.backend.models import ReminderInput
from app.backend.router import Tx
from app.backend.web import Form, rejected, saved
from app.views import page

router = APIRouter()
TEMPLATE = "reminders/templates/reminder.html"


def context(ctx, habit_id):
    habit = ctx.get("habits", habit_id)
    return {**controller.details(ctx, habit_id), "habit_id": habit_id, "item": habit, "time_zone": ctx.zone.key}


@router.get("/habitudes/{habit_id}/rappel")
def reminder(request: Request, habit_id: UUID, ctx: Tx):
    return page(request, TEMPLATE, **context(ctx, habit_id))


@router.post("/habitudes/{habit_id}/rappel")
def submit_reminder(request: Request, habit_id: UUID, form: Form, ctx: Tx):
    initial = context(ctx, habit_id)
    try:
        data = ReminderInput(enabled=form.get("enabled"), time=form.get("time") or None)
        controller.update(ctx, habit_id, data)
    except (DomainError, ValidationError) as exc:
        rejected(request, TEMPLATE, exc, form, **initial)
    return saved(request, "habit_details", habit_id=habit_id)
```

---

<a id="doc-067"></a>

# reminder.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/reminders/templates/reminder.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Reminder{% endblock %}
{% block content %}
{% set back = url_for('habit_details', habit_id=habit_id) %}
{% set values = form if form is defined else {} %}
{% set enabled = values.get('enabled', 'yes' if preference.enabled else 'no') %}
<a class="back" href="{{ back }}">← {{ item.title }}</a>
<header class="page-head"><div><h1>Reminder</h1><p>{{ item.title }}</p></div></header>
<form class="card form-card" method="post">
  <fieldset class="step"><legend>Reminder preference</legend><div class="choices">
    <label><input name="enabled" value="yes" type="radio" {% if enabled == 'yes' %}checked{% endif %}> Enable reminder</label>
    <label><input name="enabled" value="no" type="radio" {% if enabled == 'no' %}checked{% endif %}> Disable reminder</label>
  </div></fieldset>
  <label class="field">Reminder time <small>{{ time_zone }}</small><input name="time" type="time" value="{{ values.get('time', preference.time.strftime('%H:%M') if preference.time else '') }}"></label>
  <p>In-app delivery {{ 'available' if delivery_available else 'unavailable' }}.</p>
  <div class="actions"><button class="button">Save reminder</button><a class="button secondary" href="{{ back }}">Cancel</a></div>
</form>
{% endblock %}
```

---

<a id="doc-068"></a>

# sample_data.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/sample_data.py`

```python
from datetime import date

from fastapi import HTTPException

DEMO_DATE = date(2026, 12, 8)
DEMO_MONTH = DEMO_DATE.strftime("%Y-%m")
TIME_ZONE = "America/Mexico_City"
IDENTITIES = {
    "active": {"name": "A more active person", "status": "Active", "goals": ["movement"], "xp": 240, "level": 2},
    "focused": {"name": "A more focused person", "status": "Under development", "goals": ["focus"], "xp": 0, "level": 1},
}
GOALS = {
    "movement": {"name": "Move more each week", "identities": ["active"], "habits": ["walk"], "xp": 120, "level": 2},
    "focus": {"name": "Make space to focus", "identities": ["focused"], "habits": ["scroll"], "xp": 60, "level": 1},
}
HABITS = {
    "walk": {
        "name": "Take a morning walk", "kind": "Build", "icon": "↗",
        "goals": ["movement"], "schedule": "Monday, Tuesday, Thursday",
        "days": ["Mon", "Tue", "Thu"], "time": "07:30", "occurrence": "morning-walk",
        "steps": [("Put on walking shoes", 2, 1), ("Walk around the block", 10, 2)], "xp": 120, "level": 2,
    },
    "scroll": {
        "name": "Reduce bedtime scrolling", "kind": "Reduce", "icon": "◒",
        "goals": ["focus"], "schedule": "Every day", "days": [], "time": "21:30",
        "occurrence": "phone-break", "steps": [("Put the phone out of reach", 2, 1)], "xp": 60, "level": 2,
    },
    "stretch": {
        "name": "Stretch after work", "kind": "Build", "icon": "↔",
        "goals": ["movement"], "schedule": "Tuesday, Thursday", "days": ["Tue", "Thu"],
        "time": "18:00", "occurrence": "last-stretch",
        "steps": [("Roll out a mat", 2, 1)], "xp": 30, "level": 1, "archived": True,
    },
}
OCCURRENCES = {
    "morning-walk": {"habit": "walk", "day": DEMO_DATE},
    "phone-break": {"habit": "scroll", "day": DEMO_DATE, "logged_at": "21:34", "status": "Completed", "xp": "+10"},
    "last-stretch": {"habit": "stretch", "day": date(2026, 12, 3), "logged_at": "18:05", "status": "Partially completed", "xp": "0"},
}

WEEKDAYS = ("Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun")


def lookup(records, key):
    if key not in records:
        raise HTTPException(status_code=404, detail="Sample item not found")
    return records[key]
```

---

<a id="doc-069"></a>

# base.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/shared/templates/base.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{% block title %}Today{% endblock %} · Habitudes</title>
  <link rel="stylesheet" href="{{ url_for('static', path='/app.css') }}">
  <script src="{{ url_for('static', path='/app.js') }}" defer></script>
</head>
<body>
  <a class="skip" href="#main">Skip to content</a>
  <div class="shell">
    <aside class="sidebar">
      <a class="brand" href="{{ url_for('today') }}"><span class="brand-icon" aria-hidden="true">✳</span> Habitudes</a>
      {% set endpoint = request.scope.route.name %}
      {% set primary = [('today', '◫', 'Today'), ('identities', '◇', 'My identities'), ('calendar', '▦', 'Calendar'), ('progress', '↗', 'Progress')] %}
      {% set secondary = [('tree', '⌘', 'Relationship tree'), ('archives', '▤', 'Archives'), ('sync_queue', '↻', 'Sync queue')] %}
      {% set identity_pages = ['identity_details', 'new_identity', 'goal_details', 'new_goal', 'pick_goal', 'habit_details', 'new_habit', 'edit_habit', 'pick_habit', 'reminder'] %}
      <nav aria-label="Main">
        {% for group in [primary, secondary] %}
        <div class="nav-group">
          {% for route, icon, label in group %}
          <a href="{{ url_for(route) }}"{% if endpoint == route or (route == 'identities' and endpoint in identity_pages) %} aria-current="page"{% endif %}>
            <span aria-hidden="true">{{ icon }}</span>{{ label }}
          </a>
          {% endfor %}
        </div>
        {% endfor %}
      </nav>
      <div class="profile"><span class="avatar" aria-hidden="true">D</span><div><strong>Local profile</strong></div></div>
    </aside>
    <main id="main" class="main">
      {% if request.query_params.get('saved') %}<p role="status" class="notice">Changes saved.</p>{% endif %}
      {% if errors %}<div role="alert" class="notice"><ul>{% for field, message in errors %}<li>{% if field %}{{ field|replace('_', ' ')|capitalize }} · {% endif %}{{ message }}</li>{% endfor %}</ul></div>{% endif %}
      {% block content %}{% endblock %}
    </main>
  </div>
</body>
</html>
```

---

<a id="doc-070"></a>

# app.css

Fichier source · `12_Maquette_et_prototype/Habitudes/app/static/app.css`

```css
:root {
  color-scheme: light;
  font-family: "Avenir Next", "Segoe UI", system-ui, sans-serif;
  color: #25203a;
  background: #f7f6fb;
  --ink: #25203a;
  --muted: #625c74;
  --accent: #563bb3;
  --line: #e8e3f0;
  --soft: #f1ecfb;
  --white: #fff;
}
* { box-sizing: border-box; }
body { margin: 0; }
a { color: var(--accent); text-underline-offset: .16em; }
a:hover { text-decoration-thickness: 2px; }
a:focus-visible, button:focus-visible, input:focus-visible, select:focus-visible, summary:focus-visible { outline: 3px solid #8063df; outline-offset: 3px; }
h1, h2, h3, p { margin: 0; }
h1 { font-size: clamp(2.3rem, 5vw, 3.6rem); line-height: 1.03; letter-spacing: -.055em; }
h2 { font-size: 1.3rem; line-height: 1.2; letter-spacing: -.02em; }
h3 { font-size: 1.065rem; line-height: 1.3; }
h3 a, h2 a { color: inherit; text-decoration: none; }
h3 a:hover, h2 a:hover { text-decoration: underline; }
p { line-height: 1.55; color: var(--muted); }
h1 + p, h2 + p, h3 + p { margin-top: .4rem; }
button, select, input { font: inherit; }
button { cursor: pointer; }
.skip { position: fixed; z-index: 1; left: 1rem; top: 1rem; padding: .65rem; background: white; transform: translateY(-200%); }
.skip:focus { transform: none; }
.shell { min-height: 100vh; display: grid; grid-template-columns: 238px minmax(0, 1fr); }
.sidebar { position: sticky; top: 0; height: 100vh; display: flex; flex-direction: column; padding: 32px 20px 20px; background: #fff; border-right: 1px solid var(--line); }
.brand { display: inline-flex; gap: 10px; align-items: center; align-self: flex-start; color: var(--ink); text-decoration: none; font-size: 1.24rem; font-weight: 800; letter-spacing: -.035em; margin: 0 8px 37px; }
.brand-icon { display: grid; place-items: center; width: 36px; height: 36px; border-radius: 11px; background: var(--accent); color: white; font-size: 1.35rem; }
.nav-group { display: grid; gap: 5px; }
.nav-group + .nav-group { margin-top: 21px; padding-top: 20px; border-top: 1px solid var(--line); }
.nav-group a { display: flex; gap: 12px; align-items: center; padding: .66rem .7rem; border-radius: 10px; color: var(--muted); text-decoration: none; font-size: .9rem; font-weight: 650; white-space: nowrap; }
.nav-group a span { width: 1.15rem; text-align: center; color: var(--accent); }
.nav-group a:hover, .nav-group a[aria-current] { background: var(--soft); color: #472b9d; }
.profile { margin-top: auto; padding: 18px 4px 3px; border-top: 1px solid var(--line); display: flex; gap: 10px; align-items: center; font-size: .86rem; }
.avatar { display: grid; place-items: center; flex: 0 0 33px; height: 33px; border-radius: 50%; background: #dfefe8; color: #216448; font-weight: 750; }
.profile small, .option small { display: block; color: var(--muted); }
.main { width: 100%; max-width: 1320px; margin: 0 auto; padding: 50px clamp(24px, 5vw, 76px) 56px; }
.page-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: end; gap: 14px 22px; margin-bottom: 26px; }
.page-head h1 + .pill { margin-top: 12px; }
.eyebrow { font-size: .75rem; text-transform: uppercase; letter-spacing: .11em; font-weight: 750; margin-bottom: .55rem; }
.button { display: inline-flex; align-items: center; justify-content: center; gap: .55rem; border: 1px solid transparent; border-radius: 11px; padding: .66rem .9rem; color: white; background: var(--accent); font-size: .88rem; font-weight: 700; line-height: 1.35; text-decoration: none; }
.button:hover { background: #472c9e; }
.button.secondary { color: #51389d; background: white; border-color: #e2d9f1; }
.button.secondary:hover { background: #f5efff; }
.button.small { padding: .47rem .68rem; }
.overview, .card-grid, .split { display: grid; gap: 16px; align-items: start; }
.overview { grid-template-columns: minmax(0, 2fr) minmax(160px, .9fr); align-items: stretch; }
.card-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.split { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.card, .hero { border-radius: 18px; padding: clamp(16px, 2.5vw, 24px); min-width: 0; }
.card { background: white; border: 1px solid var(--line); }
.hero { position: relative; overflow: hidden; isolation: isolate; padding: clamp(20px, 3.5vw, 31px); background: linear-gradient(115deg, #402575 4%, #5736a3 75%, #6846bb); color: white; }
.hero .eyebrow, .hero p { color: #f1eaff; }
.hero-value { font-size: clamp(2.1rem, 5vw, 3.7rem); font-weight: 750; letter-spacing: -.055em; position: relative; }
.hero-value span { font-size: clamp(.95rem, 2.4vw, 1.3rem); font-weight: 600; letter-spacing: normal; }
.hero-rings { position: absolute; z-index: -1; width: 265px; height: 265px; border: 1px solid #ffffff38; border-radius: 50%; right: -69px; bottom: -115px; box-shadow: 0 0 0 25px #ffffff10, 0 0 0 51px #ffffff10, 0 0 0 78px #ffffff09; }
.hero progress { appearance: none; display: block; width: min(85%, 360px); height: 7px; margin: 9px 0 14px; border: 0; border-radius: 10px; background: #392660; color: #e4d5ff; }
.hero progress::-webkit-progress-bar { background: #392660; border-radius: 10px; }
.hero progress::-webkit-progress-value { background: #e4d5ff; border-radius: 10px; }
.hero progress::-moz-progress-bar { background: #e4d5ff; border-radius: 10px; }
.xp-card { display: flex; flex-direction: column; align-items: flex-start; gap: 6px; color: var(--muted); text-decoration: none; }
.xp-card[href]:hover { border-color: #a993da; }
.xp-card strong { font-size: 2.12rem; letter-spacing: -.04em; line-height: 1; color: var(--ink); }
.xp-card small { font-size: .9rem; letter-spacing: 0; }
.xp-card .eyebrow { margin: 0; }
.xp-card > :last-child { color: var(--accent); font-size: .83rem; font-weight: 650; }
.symbol { flex: 0 0 42px; width: 42px; height: 42px; border-radius: 12px; display: grid; place-items: center; font-size: 1.35rem; color: #5734ae; background: #f0eafa; font-weight: 650; }
.symbol.mint { background: #e2f1ea; color: #25684f; }
.xp-card .symbol { flex: none; width: 33px; height: 33px; margin-bottom: 4px; }
.section { margin-top: 25px; }
.section-head { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: .6rem; margin-bottom: .85rem; }
.count { color: var(--muted); font-size: .84rem; }
.habit-row, .list-row { display: flex; align-items: center; gap: 12px; }
.habit-row { margin-bottom: 10px; }
.habit-row p, .list-row p { font-size: .9rem; }
.grow { flex: 1; min-width: 0; }
.habit-row .grow { overflow-wrap: anywhere; }
.row-actions, .actions, .choices { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
.row-actions { justify-content: flex-end; }
.meta { display: flex; gap: 5px 12px; flex-wrap: wrap; margin-top: 6px; color: var(--muted); font-size: .76rem; }
.dot { color: var(--accent); }
.pill { display: inline-flex; align-items: center; border-radius: 999px; background: var(--soft); color: #503589; padding: .27rem .55rem; font-weight: 700; font-size: .74rem; line-height: 1.25; }
.pill.success { background: #e7f4ec; color: #235c44; }
.right { float: right; }
.card-title { margin-top: 12px; }
.text-link { font-size: .88rem; font-weight: 700; white-space: nowrap; }
.card p + .text-link { display: inline-block; margin-top: .65rem; }
.list-row { border-top: 1px solid var(--line); padding: 13px 0; flex-wrap: wrap; }
.list-row:last-child { padding-bottom: 0; }
.list-row p + .pill { margin-top: 6px; }
.back, .breadcrumbs { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; margin-bottom: 13px; color: var(--accent); font-size: .88rem; font-weight: 650; }
.stack { display: grid; gap: 14px; }
.form-card { max-width: 750px; }
.form-card > .actions, .card > p + .actions, .form-card > .notice + .actions { margin-top: 16px; }
.field { display: grid; gap: .43rem; font-weight: 650; font-size: .9rem; margin: .85rem 0; }
.fields { display: flex; gap: 12px; flex-wrap: wrap; }
.fields > .field { flex: 1 1 150px; }
.field small { color: var(--muted); font-weight: 500; }
input:not([type=radio], [type=checkbox]), select { min-width: 0; max-width: 100%; border: 1px solid #d8cee7; padding: .57rem .65rem; color: var(--ink); background: white; border-radius: 8px; }
input[type=radio], input[type=checkbox] { accent-color: var(--accent); }
fieldset { border: 0; padding: 0; margin: .7rem 0; min-width: 0; }
legend { padding: 0; font-weight: 750; }
.step { padding: .7rem 0; border-bottom: 1px solid var(--line); margin-bottom: 1rem; }
.step .choices, .extra-step .actions { margin-top: .55rem; }
.choices label { background: #f9f7fc; border: 1px solid var(--line); border-radius: 8px; padding: .35rem .48rem; font-size: .85rem; }
.option { display: flex; gap: .6rem; align-items: center; border: 1px solid var(--line); border-radius: 10px; padding: .8rem; margin-bottom: .6rem; }
.notice { background: #f0eafd; border: 1px solid #e5daf8; color: #4f377f; padding: .63rem .75rem; border-radius: 9px; font-size: .89rem; }
.main > .notice:first-child { margin-bottom: 16px; }
.card fieldset + .notice { margin-top: 1rem; }
.tabs { display: flex; flex-wrap: wrap; gap: 8px; }
.tabs a { border-radius: 8px; border: 1px solid var(--line); background: white; padding: .47rem .7rem; font-size: .86rem; font-weight: 700; text-decoration: none; }
.tabs a[aria-current] { color: white; background: var(--accent); }
.filter { margin-bottom: 12px; }
.filter label { display: block; margin-bottom: 5px; font-weight: 650; font-size: .85rem; }
.calendar-grid { display: grid; grid-template-columns: repeat(7, minmax(0, 1fr)); gap: 4px; text-align: center; margin-top: 1rem; }
.weekday { color: var(--muted); font-size: .72rem; padding-bottom: 3px; }
.calendar-day { display: grid; place-content: center; position: relative; min-height: 38px; border-radius: 8px; font-size: .83rem; color: var(--ink); background: #f7f4fb; text-decoration: none; }
.calendar-day span { position: absolute; right: 4px; bottom: 0; color: #7853bc; }
.calendar-day[aria-current] { background: var(--accent); color: white; }
.calendar-day[aria-current] span { color: white; }
.calendar-day:not([aria-current]):is(a):hover { background: #e9def8; }
.calendar-day.muted { background: transparent; color: #777086; }
.legend, .empty { margin-top: .75rem; font-size: .85rem; }
.legend span { color: #7853bc; }
.tree summary { cursor: pointer; font-weight: 750; padding: .27rem 0; }
.branch { border-left: 1px solid #ded3ee; margin: .4rem 0 .4rem .3rem; padding-left: .9rem; }
.preview-links { border-top: 1px solid var(--line); margin-top: 28px; padding-top: 14px; display: flex; flex-wrap: wrap; gap: 8px 14px; font-size: .78rem; color: var(--muted); }
@media (max-width: 980px) {
  .shell { grid-template-columns: 190px minmax(0, 1fr); }
  .sidebar { padding-inline: 13px; }
  .main { padding-inline: 25px; }
  .split { grid-template-columns: 1fr; }
}
@media (max-width: 700px) {
  .shell { display: block; }
  .sidebar { position: static; height: auto; border-right: 0; border-bottom: 1px solid var(--line); padding: 13px 14px; }
  .brand { margin: 0 0 8px; }
  .sidebar nav { display: flex; flex-wrap: wrap; gap: 2px; }
  .nav-group { display: flex; flex-wrap: wrap; gap: 2px; }
  .nav-group + .nav-group { margin: 0; border: 0; padding: 0; }
  .nav-group a { gap: 4px; padding: .39rem .4rem; font-size: .78rem; }
  .nav-group a span { width: .84rem; }
  .profile { display: none; }
  .main { padding: 24px 14px 36px; }
  .habit-row { flex-wrap: wrap; }
  .row-actions { width: 100%; justify-content: flex-start; margin-left: 54px; }
}
@media (max-width: 425px) {
  .overview, .card-grid { grid-template-columns: 1fr; }
  .xp-card { display: grid; grid-template-columns: auto 1fr auto; align-items: center; }
  .xp-card .symbol { margin: 0; }
  .xp-card > :last-child { grid-column: 2 / -1; }
}
```

---

<a id="doc-071"></a>

# app.js

Fichier source · `12_Maquette_et_prototype/Habitudes/app/static/app.js`

```javascript
document.querySelectorAll("[data-step-editor]").forEach((editor) => {
  const steps = editor.querySelector("[data-extra-steps]");
  const template = editor.querySelector("[data-step-template]");

  editor.addEventListener("click", (event) => {
    const button = event.target.closest("[data-step-action]");
    if (!button) return;

    const step = button.closest(".extra-step");
    switch (button.dataset.stepAction) {
      case "add":
        steps.append(template.content.cloneNode(true));
        steps.lastElementChild.querySelector("input").focus();
        break;
      case "remove":
        const next = step.nextElementSibling || step.previousElementSibling;
        step.remove();
        (next?.querySelector("input") || editor.querySelector("[data-step-action=add]")).focus();
        break;
      case "up":
        if (step.previousElementSibling) step.previousElementSibling.before(step);
        button.focus();
        break;
      case "down":
        if (step.nextElementSibling) step.nextElementSibling.after(step);
        button.focus();
        break;
    }
  });
});
```

---

<a id="doc-072"></a>

# router.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/sync/router.py`

```python
from fastapi import APIRouter, Request

from app.views import page

router = APIRouter()


@router.get("/synchronisation")
def sync_queue(request: Request):
    return page(request, "sync/templates/queue.html")
```

---

<a id="doc-073"></a>

# queue.html

Fichier source · `12_Maquette_et_prototype/Habitudes/app/sync/templates/queue.html`

```html
{% extends "shared/templates/base.html" %}
{% block title %}Sync queue{% endblock %}
{% block content %}
<header class="page-head"><div><h1>Sync queue</h1></div></header>
<section class="card"><p>This web version records activity while connected.</p><a class="button secondary" href="{{ url_for('today') }}">Back to Today</a></section>
{% endblock %}
```

---

<a id="doc-074"></a>

# views.py

Fichier source · `12_Maquette_et_prototype/Habitudes/app/views.py`

```python
from pathlib import Path

from fastapi.templating import Jinja2Templates

APP_DIR = Path(__file__).resolve().parent
templates = Jinja2Templates(directory=APP_DIR)


def page(request, template, **context):
    return templates.TemplateResponse(request=request, name=template, context=context)
```

---

<a id="doc-075"></a>

# compose.yaml

Fichier source · `12_Maquette_et_prototype/Habitudes/compose.yaml`

```yaml
services:
  app:
    build:
      context: .
      target: runtime
    command: ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload", "--reload-dir", "app"]
    ports:
      - "${HOST:-127.0.0.1}:${PORT:-8000}:8000"
    volumes:
      - ./app:/srv/app:ro
    environment: &app_environment
      PGHOST: db
      PGPORT: "5432"
      HABITS_TIME_ZONE: ${HABITS_TIME_ZONE:-America/Mexico_City}
      PGDATABASE: ${POSTGRES_DB:-habitos}
      PGUSER: ${POSTGRES_USER:-habitos}
      PGPASSWORD: ${POSTGRES_PASSWORD:-habitos-dev}
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-habitos}
      POSTGRES_USER: ${POSTGRES_USER:-habitos}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-habitos-dev}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U \"$$POSTGRES_USER\" -d \"$$POSTGRES_DB\""]
      interval: 2s
      timeout: 5s
      retries: 15

  tests:
    profiles: ["test"]
    build:
      context: .
      target: test
    environment: *app_environment

volumes:
  postgres_data:
```

---

<a id="doc-031"></a>

# .dockerignore

Fichier source · `12_Maquette_et_prototype/Habitudes/.dockerignore`

```text
**
!requirements.txt
!requirements-test.txt
!app/
!app/**
!tests/
!tests/**
**/__pycache__/
**/*.pyc
**/.DS_Store
```

---

<a id="doc-076"></a>

# requirements-test.txt

Fichier source · `12_Maquette_et_prototype/Habitudes/requirements-test.txt`

```text
httpx>=0.27,<1
```

---

<a id="doc-077"></a>

# requirements.txt

Fichier source · `12_Maquette_et_prototype/Habitudes/requirements.txt`

```text
fastapi>=0.121,<1
jinja2>=3.1.6,<4
psycopg[binary]>=3.2,<4
python-multipart>=0.0.18,<1
uvicorn>=0.34,<1
```

---

<a id="doc-078"></a>

# postgres_integration.py

Fichier source · `12_Maquette_et_prototype/Habitudes/tests/postgres_integration.py`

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

<a id="doc-079"></a>

# test_domains.py

Fichier source · `12_Maquette_et_prototype/Habitudes/tests/test_domains.py`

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

<a id="doc-080"></a>

# test_http.py

Fichier source · `12_Maquette_et_prototype/Habitudes/tests/test_http.py`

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
