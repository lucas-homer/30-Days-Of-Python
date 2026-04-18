---
runbook: verify-a-code-example
last_verified: 2026-04-17
owner: @asabeneh
on_call_relevant: false
---

# Runbook: Verify a code example

**Summary**: Confirm that a Python snippet embedded in a lesson still runs under Python 3.7+ and produces the output comment next to it. Run this whenever a PR touches a fenced Python code block.

## When to use

- A PR modifies a fenced ```python code block inside any `NN_Day_*/NN_*.md`.
- A reader reports that an example's output doesn't match what Python produces.
- You're about to cite an example in a new ADR or runbook.

## Prerequisites

- Python 3.7 or newer on PATH (`python3 --version`).
- The lesson file open so you can copy the snippet.

## Steps

1. **Check your Python version.**
   ```
   python3 --version
   ```
   **Expected output:** `Python 3.7.x` or newer. Older versions may pass some snippets but fail on f-strings with `=`, walrus operator, etc.

2. **Copy the snippet into a scratch file.** Use a throwaway path — do not commit it.
   ```
   # /tmp/verify.py
   <paste snippet>
   ```

3. **Run it.**
   ```
   python3 /tmp/verify.py
   ```
   **Expected output:** matches the `# output: ...` comment (or adjacent output block) in the lesson.

4. **If the snippet depends on files** (Day 19 File Handling, Day 25 Pandas, Day 24 Statistics, numpy examples): run from the repo root so relative paths like `./data/names.txt` or `./files/example.txt` resolve.
   ```
   cd <repo-root>
   python3 /tmp/verify.py
   ```

5. **If the snippet uses a library** (`requests`, `pandas`, `numpy`, `flask`, `pymongo`, `bs4`): install into a scratch venv.
   ```
   python3 -m venv /tmp/verify-venv
   source /tmp/verify-venv/bin/activate
   pip install <library>
   python3 /tmp/verify.py
   ```

## Verification

- Actual stdout matches the lesson's stated output comment character-for-character, ignoring trailing whitespace.
- If they differ, update the lesson's output comment in the same PR — do NOT leave a mismatch.

## Rollback

Not applicable — this runbook only reads. If you discover a bad example, open a PR with the fix; don't leave a note in the lesson.

## Related

- ADR: `docs/decisions/0005-no-ci-for-content.md` (why there's no automated version of this)
- Commits that this runbook would have caught pre-merge: `0124a5d`, `1abcf7e`, `9ae712f`, `c86e262`, `257c413`
