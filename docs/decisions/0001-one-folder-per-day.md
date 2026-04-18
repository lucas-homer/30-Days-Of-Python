---
adr: 0001
title: One folder per day, one markdown file per lesson
status: accepted
date: 2026-04-17
deciders: @asabeneh
supersedes: none
---

# ADR 0001: One folder per day, one markdown file per lesson

**Summary**: Each of the 30 lessons lives in a numbered folder `NN_Day_<Topic>/` containing a single primary markdown file `NN_<topic>.md`, plus any supporting code or assets that belong to that lesson.

## Context

The curriculum is 30 discrete daily lessons. Learners consume one per day in sequence, and contributors regularly submit typo/code fixes scoped to a single day. A flat structure (all lessons in root) would bury navigation; a deeply nested structure would break the one-click GitHub browsing UX. The current layout has been stable since the curriculum's second edition (July 2021, per `readme.md` author block).

## Decision

- Lessons live in `NN_Day_<TopicWithUnderscores>/` where `NN` is the two-digit day number (01–30).
- The primary lesson file inside each folder is `NN_<topic>.md` — same number, lowercase topic slug.
- Supporting files (example `.py` scripts, small data files) go in the same folder.
- Large shared assets (images, datasets) live in top-level `images/`, `data/`, `files/` and are referenced by relative path.

## Alternatives considered

- **Flat `dayNN.md` files in root** — would make the root unreadable and prevent per-lesson code colocation.
- **`docs/` or `lessons/` parent folder** — adds a level with no navigation benefit; the repo root IS the tutorial.

## Consequences

**Positive:**
- PR diffs are naturally scoped to a single day.
- Contributors can find content without a tool — folder name = day.
- Agents can locate lessons with a predictable glob: `NN_Day_*/NN_*.md`.

**Negative:**
- Each day folder often contains just one markdown file, which looks wasteful on GitHub. Accepted tradeoff.

**Neutral:**
- The topic slug in the folder name and the filename must stay in sync. A contributor who renames one without the other will break navigation links in neighboring lessons.

## Related

- Code: `readme.md` (master index linking every `NN_Day_*/NN_*.md`)
- Runbook: `docs/runbooks/verify-a-code-example.md`
