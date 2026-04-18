---
adr: 0003
title: Translations live in sibling language folders, owned by translators
status: accepted
date: 2026-04-17
deciders: @asabeneh, community translators
supersedes: none
---

# ADR 0003: Translations live in sibling language folders

**Summary**: Each translation is a top-level folder named after the language (`Chinese/`, `German/`, `Korean/`, `Persain/`, `Portuguese/`, `Spanish/`, `Ukrainian/`) that mirrors the English day structure. Translators own their folders — English edits do NOT cascade automatically.

## Context

The curriculum is actively translated by community volunteers. Recent commit traffic shows heavy per-language PR activity (e.g., `625e4c3` "Update Persian readme", `883c2e4` "Refine Persian translations", `3f3179c` "Update Persian translations and structure for Days 14 to 30"). Translators work at their own cadence and frequently fall behind or ahead of the English source. A monorepo of translations keeps attribution, review, and search simple, but requires clear ownership boundaries.

## Decision

- Each language gets one top-level folder: `<Language>/` (capitalized English name of the language).
- Inside each folder, the structure mirrors the English root: a `README.md` containing the localized Day 1 + index, plus `NN_Day_*/NN_*.md` subfolders for Days 2–30.
- **Translators own their folder.** An edit to an English lesson does NOT imply editing the corresponding translated lesson. The translator will pick it up on their next pass.
- Do NOT machine-translate or cascade English edits into language folders. If an agent is asked to "update all lessons," the scope is English only unless the user explicitly says otherwise.

## Alternatives considered

- **Separate repos per translation** — fragments community, complicates cross-linking, and loses the single-source-of-truth property for tooling.
- **Parallel i18n files (JSON/PO)** — wrong tool for narrative prose; kills the readability of each translation as a standalone tutorial.
- **Auto-cascade English edits via a translation pipeline** — breaks translator ownership and would produce low-quality output for nuanced pedagogy.

## Consequences

**Positive:**
- Translators have clear ownership and can work asynchronously.
- Each language folder is a complete, shippable tutorial — not dependent on the English root for rendering.

**Negative:**
- Translations drift out of sync with English. There is no indicator of staleness surfaced to the learner.
- Folder naming includes a long-standing typo: `Persain/` should be `Persian/`. Renaming it now would break every inbound link and PR reference, so it stays. <!-- TODO: confirm with @asabeneh whether a rename + redirect is ever in scope -->

**Neutral:**
- The `readme.md` master index currently links out to only some translations (Portuguese, Chinese) from its header. Others are discoverable only via the folder list.

## Related

- Code: `Chinese/`, `German/`, `Korean/`, `Persain/`, `Portuguese/`, `Spanish/`, `Ukrainian/`
- Related commits: `625e4c3`, `883c2e4`, `3f3179c`, `7d9daed`, `e128354`, `c65d0e5`, `7c549f3`
