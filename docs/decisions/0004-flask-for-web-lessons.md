---
adr: 0004
title: Flask is the web framework for Days 26 and 29
status: accepted
date: 2026-04-17
deciders: @asabeneh
supersedes: none
---

# ADR 0004: Flask is the web framework for Days 26 and 29

**Summary**: The web-development lessons (Day 26: Python for Web, Day 29: Building API) use Flask 1.1.1 with Jinja2 templates, against a small example app in `python_for_web/`. A `Procfile` is present for Heroku-style deployment.

## Context

The curriculum needs a web-development lesson accessible to learners who have just finished the language-fundamentals days. Flask is deliberately smaller in surface area than Django or FastAPI, making it teachable in two lessons without introducing ORMs, migrations, async/await, or an async type system. The supporting code in `python_for_web/app.py:1-42` is short enough to read in one sitting.

Recent commit `54ad026` ("Add missing import statement for os module in Day 29") shows Day 29 is actively maintained against this stack.

## Decision

- `python_for_web/` is the canonical example app for the web lessons.
- Pinned dependencies from `python_for_web/requirements.txt`: Flask 1.1.1, Jinja2 2.10.3, Werkzeug 0.16.0, itsdangerous 1.1.0, Click 7.0, MarkupSafe 1.1.1.
- Deployment target in the lesson is Heroku-style via `Procfile` + `PORT` env var (`app.py:41` reads `os.environ.get("PORT", 5000)`).
- Templates live in `python_for_web/templates/`, static assets in `python_for_web/static/`.
- Do not upgrade to Flask 2.x or 3.x as part of unrelated work. A version bump requires a separate ADR because it changes app-factory patterns and the `@app.route` decorators in the lesson copy.

## Alternatives considered

- **Django** — too much ceremony for a two-day lesson. Requires teaching the ORM and admin up front.
- **FastAPI** — requires teaching type hints and async before the lesson can start. Day 15 introduces type errors, but async is never covered.
- **No framework, just `http.server`** — too low-level to illustrate real web concepts.

## Consequences

**Positive:**
- Small, focused codebase that fits on one screen per file.
- Flask 1.1 syntax matches what learners will find in older Stack Overflow answers, which is still most of the corpus they'll search.

**Negative:**
- Flask 1.1.1 is end-of-life upstream. The lesson eventually needs a version bump, which is a material rewrite (see "do not upgrade" note above).
- Heroku's free tier ended in 2022, so the deployment step in the lesson may no longer be free. Not a blocker for pedagogy — still illustrates the concepts.

**Neutral:**
- The `python_for_web/venv/` paths appear in `.gitignore` (entries `flask_project/venv`, etc. are legacy from an earlier folder name).

## Related

- Code: `python_for_web/app.py`, `python_for_web/requirements.txt`, `python_for_web/Procfile`
- Lessons: `26_Day_Python_web/26_python_web.md`, `29_Day_Building_API/29_building_API.md`
- Related commits: `54ad026`
