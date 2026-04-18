---
runbook: merge-a-translation-pr
last_verified: 2026-04-17
owner: @asabeneh
on_call_relevant: false
---

# Runbook: Merge a translation PR

**Summary**: Vet a community-submitted translation PR against the corresponding English lesson before merging. Run this for any PR that only touches files inside a `<Language>/` folder.

## When to use

- A PR modifies files under `Chinese/`, `German/`, `Korean/`, `Persain/`, `Portuguese/`, `Spanish/`, or `Ukrainian/`.
- A PR adds a new language folder.

## Prerequisites

- `gh` CLI authenticated to the repo, OR the GitHub web UI.
- Ability to read the target language well enough to spot structural issues (you do not need to spot translation-quality issues — the translator owns that per ADR 0003).

## Steps

1. **Identify the matching English lesson(s).** Translation folders mirror the English structure (see ADR 0003).
   ```
   gh pr diff <PR-NUMBER> --name-only
   ```
   For each changed file like `Persain/05_Day_Lists/05_lists.md`, the English counterpart is `05_Day_Lists/05_lists.md`.

2. **Check structural parity** — not translation quality. Compare:
   ```
   diff <(grep -E '^#{1,6} ' <English>.md) <(grep -E '^#{1,6} ' <Translated>.md)
   ```
   **Expected output:** roughly the same number of headings in roughly the same order. Minor skew is fine (translators sometimes merge or split sections). Large divergence (e.g., 20 English headings vs. 5 translated) is a red flag — ask the submitter.

3. **Check image/asset links still resolve.** Translated lessons should reference images with relative paths that escape the language folder, e.g., `../images/foo.png`.
   ```
   grep -oE '!\[.*\]\(([^)]+)\)' <changed-file>
   ```
   **Expected output:** paths starting with `../images/` or similar. Absolute GitHub URLs are a regression — flag them.

4. **Check day-to-day navigation links.** Each lesson ends with `<< Day N-1` and `Day N+1 >>` links. These must point inside the same language folder, not cross into English.
   ```
   tail -5 <changed-file>
   ```
   **Expected output:** relative links pointing to siblings inside the same `<Language>/` folder.

5. **Squash-merge.**
   ```
   gh pr merge <PR-NUMBER> --squash
   ```

## Verification

- The merged PR's files render correctly on the GitHub web UI for the target language folder.
- Navigation links in the preceding and following day's translated lesson still resolve.

## Rollback

If a merged PR broke navigation or images:
```
git revert <merge-commit-sha>
```
Then open an issue pinging the translator with the specific breakage.

## Related

- ADR: `docs/decisions/0003-translations-as-sibling-folders.md`
