# Decisions (ADRs)

**Summary**: One file per decision. Immutable once merged. Supersede with a new ADR rather than editing.

## Index

- [0001 — One folder per day, one markdown per lesson](./0001-one-folder-per-day.md)
- [0002 — Day 1 lesson lives in root `readme.md`](./0002-root-readme-is-day-one.md)
- [0003 — Translations live in sibling language folders](./0003-translations-as-sibling-folders.md)
- [0004 — Flask is the web framework for Days 26 and 29](./0004-flask-for-web-lessons.md)
- [0005 — No test suite or CI for lesson content](./0005-no-ci-for-content.md)

## Writing a new ADR

1. Copy the template from `~/.claude/skills/repo-wiki/templates/adr.md.template` (or the shape of an existing ADR).
2. Number sequentially. Don't reuse numbers — even if an ADR is superseded, keep the file.
3. Status is one of: `proposed`, `accepted`, `superseded by NNNN`, `deprecated`.
4. Every ADR must cite the specific commit, PR, or file path that triggered it. No fabrications.
