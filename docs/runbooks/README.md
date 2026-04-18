# Runbooks

**Summary**: Operational playbooks for recurring tasks. Each has YAML frontmatter with `last_verified`; refresh when you run it.

## Index

- [merge-a-translation-pr.md](./merge-a-translation-pr.md) — Vetting community translation PRs against the English lesson.
- [verify-a-code-example.md](./verify-a-code-example.md) — Running a lesson's Python snippets to confirm they still execute.

## Writing a new runbook

1. Copy `~/.claude/skills/repo-wiki/templates/runbook.md.template`.
2. Keep steps executable — exact commands, not prose.
3. Include a `Verification` section. "Command exited 0" is not enough.
4. Update `last_verified` every time you run the runbook end-to-end.
