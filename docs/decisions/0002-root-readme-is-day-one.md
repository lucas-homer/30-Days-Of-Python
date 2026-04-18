---
adr: 0002
title: Day 1 lesson lives in the root readme.md
status: accepted
date: 2026-04-17
deciders: @asabeneh
supersedes: none
---

# ADR 0002: Day 1 lesson lives in the root `readme.md`

**Summary**: The repo-level `readme.md` is both the master index for all 30 days AND the full Day 1 lesson. There is no separate `01_Day_Introduction/01_introduction.md` — only a `01_Day_Introduction/helloworld.py` example file.

## Context

GitHub renders `readme.md` on the repo landing page. Putting the table-of-contents AND the first lesson there means a new learner hits the repo URL and immediately has something to read — no extra click. This is the tutorial's primary acquisition surface.

The recent commit `7dd1c3f` ("Refactor and enhance clarity in the readme.md") confirms this pattern is actively maintained rather than being a legacy accident.

## Decision

- `readme.md` at repo root contains: sponsor block, master index table of all 30 days, then the full Day 1 lesson inline.
- `01_Day_Introduction/` contains only supporting example files (`helloworld.py`), not a duplicate lesson markdown.
- Days 2–30 follow the standard `NN_Day_*/NN_*.md` pattern (see ADR 0001).

## Alternatives considered

- **Separate `01_Day_Introduction/01_introduction.md`** plus a short root `readme.md` that just links out — loses the landing-page pedagogy.
- **Move Day 1 into its own folder, make root README a pure index** — would be more uniform but removes the "open GitHub and start learning" flow.

## Consequences

**Positive:**
- Zero-click start for new learners arriving via search or a share link.
- The sponsor block sits above the first lesson, which funds the project.

**Negative:**
- Day 1 is the only lesson without a predictable `NN_Day_*/NN_*.md` path. Agents writing tooling over the lesson set must special-case it.
- Translation folders must also special-case Day 1 — each language folder has its own root `README.md` containing the localized Day 1 (see `Portuguese/README.md`, `Chinese/README.md` references in root `readme.md`).

**Neutral:**
- Edits to Day 1 land in `readme.md`, not `01_Day_Introduction/`.

## Related

- Code: `readme.md`, `01_Day_Introduction/helloworld.py`
- Prior ADR: `docs/decisions/0001-one-folder-per-day.md`
