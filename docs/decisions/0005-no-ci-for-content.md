---
adr: 0005
title: No test suite or CI for lesson content
status: accepted
date: 2026-04-17
deciders: @asabeneh
supersedes: none
---

# ADR 0005: No test suite or CI for lesson content

**Summary**: The repo has no automated tests, no linting, and no CI workflows. Lesson code examples are verified by human review on PR. This is deliberate.

## Context

The repo is a narrative tutorial, not a shipped software product. Its artifacts are markdown files and illustrative `.py` snippets, not library code that needs regression coverage. Adding CI would raise the contribution bar for translators and learners who submit typo fixes, which is the dominant PR traffic (see ADR 0003).

There is no `.github/workflows/` directory, no `pytest.ini`, no `tox.ini`, no `requirements-dev.txt` — only `.github/FUNDING.yml`. The absence is intentional.

## Decision

- No CI. No GitHub Actions workflows for the content.
- No automated testing of example code snippets.
- Review is manual: a maintainer or trusted contributor eyeballs the PR, optionally runs the affected snippet locally (see `docs/runbooks/verify-a-code-example.md`).
- `python_for_web/requirements.txt` pins versions for the Flask example (ADR 0004), but there is no `requirements.txt` for the curriculum as a whole.

## Alternatives considered

- **Add pytest + CI for code snippets in lessons** — would require parsing fenced code blocks out of markdown, handling expected-output comments, and maintaining a test harness. High maintenance cost for a low-churn content repo.
- **Markdown linting (e.g., markdownlint, vale)** — would reject the author's stylistic choices and slow down non-native-English contributors.
- **Link checker in CI** — tempting, but external links in lessons are plentiful and often 302/403 from bots. Would produce more noise than signal.

## Consequences

**Positive:**
- Zero barrier to contribution. A translator fixing a typo doesn't need to install anything.
- No CI queue to wait on for doc-only PRs.

**Negative:**
- Broken code examples can land. Day-19 renumbering (commit `c86e262`) and Day-21 syntax fix (`257c413`) are examples of errors caught post-merge by learners.
- No drift detection for example outputs vs. current Python behavior.

**Neutral:**
- If this ever changes, the new ADR should scope tightly: test only fenced code blocks that declare an expected output, not free-form prose snippets.

## Related

- Code: `.github/` (contains only `FUNDING.yml`)
- Runbook: `docs/runbooks/verify-a-code-example.md`
- Related commits: `c86e262`, `257c413`, `0124a5d` (all are post-hoc fixes to code that a test suite might have caught)
