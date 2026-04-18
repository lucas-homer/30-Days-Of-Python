# Week One

**Summary**: Everything a new contributor (or a fresh agent session) needs to be productive in this repo in the first week.

## Day 1: Orient

1. Read `CLAUDE.md` at repo root — the map.
2. Read `docs/architecture/overview.md` — the content model.
3. Skim the five seed ADRs in `docs/decisions/`. They cover the load-bearing constraints:
   - 0001: folder-per-day structure
   - 0002: Day 1 is in `readme.md`
   - 0003: translations are translator-owned
   - 0004: Flask 1.1 is pinned for the web lessons
   - 0005: no CI, no tests
4. Open `readme.md` and follow it for five minutes as a learner would. This tells you more than any description.

## Day 2: Run the one piece of executable code

The only non-trivial runnable program is the Flask example:

```bash
cd python_for_web
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
# visit http://localhost:5000
```

If this works, you have everything you need to verify changes to Days 26 and 29. See `docs/runbooks/verify-a-code-example.md` for one-off snippet verification elsewhere.

## Day 3: Ship something small

Good first-PR candidates:
- Fix a typo in a lesson (grep for common misspellings).
- Run a lesson's code snippets and submit a fix if any output comment no longer matches. Recent examples: `0124a5d` (variable-name typo), `1abcf7e` (output mismatch), `9ae712f` (typo in index variable).
- Add an expected-output comment where one is missing.

Avoid for a first PR:
- Anything in `old_files/`.
- Anything that renames a folder or file — navigation links will break across many lessons.
- Cascading English edits into translation folders (see ADR 0003).

## Key people

- **Asabeneh Yetayeh** — original author and primary maintainer. Decisions on structure, pedagogy, and sponsorship flow through him.
- **Community translators** — own their respective language folders. Do not edit their content without their sign-off.

## Key systems

- **GitHub repo** — the source of truth. PRs are squash-merged from forks.
- **Sponsorship** — configured in `.github/FUNDING.yml`. Don't touch without asking.

## Red flags — ask before doing

- **Renaming `Persain/` to `Persian/`** — the typo is long-standing. Fixing it breaks inbound links. See ADR 0003.
- **Upgrading Flask** from 1.1.1 to 2.x/3.x — material lesson rewrite. See ADR 0004.
- **Adding CI, tests, or linting** — explicitly declined. See ADR 0005.
- **Bulk-updating translations** — translators own those folders. See ADR 0003.
- **Editing `old_files/`** — archived content. Do not modify.
