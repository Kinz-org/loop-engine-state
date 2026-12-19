# 2026-12-19 · kinz-competitor-intelligence · KINZ category gap report

**Idea.** A read-only report, `scripts/kinz_category_gaps.py`, that lists every product
category competitors sell in, how many distinct active competitors and products are in it and
their median price, and whether KINZ sells there too. Categories KINZ is missing are listed
first, ranked by how many competitors sell in them, so it reads as "where the market is that
KINZ isn't".

Branch: `claude/loop-creative-20261219-category-gaps` · Loop: `kinz-lab`

## Success checks

1. `python scripts/kinz_category_gaps.py --demo` exits 0 with no database, and prints a table
   with one row per category in the demo data, in which every row with status `gap` comes
   before every `covered` row, and gap rows are ordered by competitor count, highest first.
2. `python -m pytest tests/test_kinz_category_gaps.py` passes with at least 6 tests, including
   tests that (a) KINZ's own competitor row is not counted as a competitor, (b) inactive
   competitors are not counted, (c) a category only KINZ sells is reported as `KINZ only`, and
   (d) the competitor count is distinct competitors, not products.
3. `python scripts/kinz_category_gaps.py --kinz <csv> --csv out.csv` against an initialised
   database writes a CSV whose header is exactly
   `category,status,competitors,products,median_tnd,kinz_products`.
4. `python scripts/kinz_category_gaps.py --kinz <csv>` against a database file with no tables
   exits 2 with a message naming `init_db`, and prints no Python traceback.
5. The full suite (`python -m pytest tests/`) and `ruff check .` pass, and the PR's CI is green.

## Verdict (fresh Opus judge, run against c333dd6)

**VERIFIED**: 5/5 checks pass. PR: https://github.com/Kinz-org/kinz-competitor-intelligence/pull/14 (merged).

1. PASS: `--demo` exits 0 with DATABASE_URL pointing at a nonexistent path; `src.database` is never imported. 8 rows: Shampoing gap 4, Gommage gap 2, Masque gap 2, Huile/Savon/Hydrolat covered, Beurre/Coffret KINZ only.
2. PASS: 11 tests passed. The judge read them: (a) a KINZ competitor's category is excluded and comes back with `exclude=()`; (b) an inactive competitor's category is absent; (c) Beurre is `KINZ only` with 0 competitors; (d) products from A, A, "a " and B give competitors == 2 and products == 4.
3. PASS: scratch DB with `init_db()` and seeded rows; the CSV header is exactly `category,status,competitors,products,median_tnd,kinz_products`; KINZ and inactive rows were left out.
4. PASS: an empty sqlite file gives exit 2, no traceback, and the stderr names `init_db()` and `--demo`.
5. PASS: full suite 727 passed, `ruff check .` clean, CI Lint and Tests success.

Side note from the judge: an empty sqlite file grows to 4 KB on connect (WAL pragma in src/database.py) but still has no tables. Harmless.
