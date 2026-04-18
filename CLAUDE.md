# 30 Days Of Python

**Summary**: A free, markdown-based 30-day Python curriculum — one lesson folder per day — with example code, exercises, and community translations. Agents working here almost always edit lesson prose or example snippets, not production code.

## What this is

A step-by-step Python tutorial by Asabeneh Yetayeh, distributed primarily as `readme.md` at the repo root plus 30 numbered day folders. Each day's folder contains a single markdown lesson (`NN_topic.md`) and, occasionally, example `.py` scripts or assets. The repo is actively maintained via community PRs — most changes are typo fixes, translation updates, or code-example corrections.

## Stack

- **Language**: Python (targets Python 3.6+; examples assume 3.7+)
- **Content format**: Markdown (GitHub-flavored)
- **Web example** (`python_for_web/`, Day 26 + Day 29): Flask 1.1.1 with Jinja2 templates; `Procfile` present for Heroku-style deployment
- **Packaging example** (`mypackage/`): plain Python package used in the Day 12 modules lesson
- **Data/exercises**: CSV and text files under `data/`, `files/`, `numpy_files/`, `test_files/`
- **Images**: `images/` (referenced from lesson markdown)

There is no build system, no test suite, no CI — content IS the product.

## Folder map

- `readme.md` — Day 1 lesson + master index linking to all other days.
- `NN_Day_<Topic>/` — one folder per day (01–30). Primary file is `NN_<topic>.md`. Some include `.py` examples.
- `python_for_web/` — Flask app used as the running example in Days 26 and 29.
- `mypackage/`, `mymodule.py` — example module/package for the Day 12 modules lesson.
- `data/`, `files/`, `numpy_files/`, `test_files/` — sample datasets referenced from lessons.
- `images/` — screenshots and banners used across lessons.
- `numpy.md` — standalone numpy reference (not in the 30-day sequence).
- `Chinese/`, `German/`, `Korean/`, `Persain/`, `Portuguese/`, `Spanish/`, `Ukrainian/` — community translations. Each mirrors the day-folder structure. <!-- TODO: confirm `Persain/` spelling is intentional vs. `Persian/` -->
- `old_files/` — archived content; do not edit.
- `docs/` — this knowledge layer (decisions, runbooks, architecture, onboarding).

## Conventions

- **One lesson per day, one markdown file per lesson.** File name pattern: `NN_topic_with_underscores.md` inside `NN_Day_Topic_Name/`.
- **Day-to-day navigation:** each lesson ends with `[<< Day N-1]` / `[Day N+1 >>]` links using relative paths. Preserve this when editing.
- **Images are relative paths** to `./images/...` — never absolute GitHub URLs for in-repo images.
- **Code blocks are runnable.** Python snippets in lessons should execute as-is against Python 3.7+. Output is shown in comments or in an adjacent `# output` block.
- **Translations are independent.** Don't cascade English edits into language folders automatically — translators own those.
- **Commits:** free-form descriptive prose; PRs are squash-merged from forks.

## How to work in this repo

1. **Before editing a lesson** — skim `docs/decisions/` for constraints (e.g., folder structure, translation handling).
2. **When fixing a code example** — run it against Python 3.7+ and verify the output comment still matches.
3. **When asked to "update all translations"** — stop and check with the user. Translations are translator-owned; see ADR 0003.
4. **For week-one agent context** — start at `docs/onboarding/week-one.md`.

## Team context

Original author: Asabeneh Yetayeh. Maintenance is largely community-driven via GitHub PRs (715+ commits, most are contributor merges). There is no internal team — treat every change as public-facing.

## Out of scope

- This is not a Python package. Don't add `setup.py`, `pyproject.toml`, or publish to PyPI.
- No test infrastructure. Don't add pytest/unittest scaffolding unless the user asks.
- No CI/CD. Don't wire GitHub Actions for linting lessons.
- Don't refactor community-written lesson prose for style unless the user asks — the conversational tone is deliberate.
