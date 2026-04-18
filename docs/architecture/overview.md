# Architecture Overview

**Summary**: This repo is a markdown curriculum, not a software product. The "architecture" is really the content model — how 30 daily lessons, their example code, their translations, and their shared assets relate to one another.

## The shape

```
repo root
├── readme.md                    ← master index + Day 1 lesson (ADR 0002)
├── NN_Day_<Topic>/              ← one folder per day, 02–30 (ADR 0001)
│   ├── NN_<topic>.md            ← the lesson
│   └── *.py                     ← optional example scripts
├── <Language>/                  ← translation mirrors (ADR 0003)
│   ├── README.md
│   └── NN_Day_<Topic>/
├── python_for_web/              ← Flask example for Days 26, 29 (ADR 0004)
├── mypackage/, mymodule.py      ← module example for Day 12
├── data/, files/, numpy_files/,
│   test_files/                  ← datasets referenced from lessons
├── images/                      ← screenshots and banners
├── old_files/                   ← archived; do not edit
└── docs/                        ← this knowledge layer
```

## Content flow

1. **Entry point:** a learner lands on `readme.md` via GitHub. They read Day 1 inline and find the index.
2. **Navigation:** each day's markdown ends with `[<< Day N-1]` and `[Day N+1 >>]` relative links. Breaking these breaks the whole sequence.
3. **Example code:** lessons embed Python in fenced code blocks. Where a file-based example is needed (modules, packages, web app, data files), the lesson links to a file in a supporting top-level folder.
4. **Translations:** a parallel universe per language. Independent lifecycle per ADR 0003.

## What agents should know

- **There is no build step.** Markdown is the artifact. Don't look for a generator.
- **No test suite** (ADR 0005). Code correctness is verified by human eyeball and by running the snippet manually (see `docs/runbooks/verify-a-code-example.md`).
- **Predictable globs:**
  - All English lesson markdown (Days 2–30): `[0-3][0-9]_Day_*/[0-3][0-9]_*.md`
  - Day 1 English lesson: `readme.md`
  - Per-language: `<Language>/README.md` (Day 1) and `<Language>/[0-3][0-9]_Day_*/[0-3][0-9]_*.md`
- **Cross-references to code:** lessons sometimes reference `./data/<file>.csv` or `./images/<name>.png` via relative paths. A path break in a shared asset folder can silently break many lessons.
- **No internal APIs, no services, no database.** The MongoDB lesson (Day 27) is narrative + example snippets; it does not run against a live MongoDB inside this repo.

## Where the "why" lives

For decisions that shaped the current state — why one folder per day, why Day 1 is in `readme.md`, why Flask, why no CI, how translations work — see `docs/decisions/`.
