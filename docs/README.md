# docs/

**Summary**: Knowledge layer for this repo. Agent-readable. Maintained alongside content.

## Structure

- [decisions/](./decisions/README.md) — ADRs. One decision per file. Immutable once merged.
- [runbooks/](./runbooks/README.md) — Operational playbooks. Dated; verified on touch.
- [architecture/](./architecture/README.md) — How the content/code is organized and why.
- [onboarding/](./onboarding/README.md) — Week-one materials for new contributors and agent sessions.

## Conventions

- **Markdown only.** External tools (Notion, Confluence, Google Docs) are not the source of truth.
- **Summary line at top** of every substantive note: `**Summary**: <one sentence>`.
- **ISO dates** (`2026-04-17`).
- **Relative paths** for internal references. No `https://github.com/...` URLs pointing back into this repo.

## Maintenance

Run `scripts/lint.sh` before merging doc changes. Run the LLM lint pass weekly.

Stale is worse than missing — if a runbook is wrong, mark it `STALE` and file an issue rather than leaving misleading steps.
