# 2027-01-02 · kinz-competitor-intelligence · nearest rivals, priced per 100 ml / 100 g

Loop: kinz-lab. Run: https://claude.ai/code/session_01FRg7pEjiGobTq8YxAgpAK6
Branch: `claude/loop-creative-20270102-nearest-rivals`

## Idea

For each KINZ product, list the few competitor products that are most like it (same
category, closest product name), so Nassim can compare against real rival products instead
of a category-wide median. Prices are also shown per 100 ml or per 100 g, read from the
product's size, so a 30 ml KINZ oil is not judged against a 100 ml competitor bottle by
shelf price alone.

## Success checks

1. `python scripts/kinz_rivals.py --demo` exits 0 with no database, network or secrets, and
   prints a table with, per rival: the KINZ product, the competitor and its product, both shelf
   prices, both prices per 100 ml/g, and a per-100 ratio (rival / KINZ). At least one row
   pairs products of different sizes, and its per-100 figures are arithmetically right
   (price / size x 100; a stranger can check one row by hand).
2. Rivals are only ever taken from the same category as the KINZ product, never from a
   competitor whose name contains "kinz", and a KINZ product that shares no meaningful
   name word (after dropping accents, sizes and filler words like "de", "au", "la") with any
   same-category competitor product gets no rival at all rather than an arbitrary one.
   Tests in `tests/test_kinz_rivals.py` prove each of the three.
3. Sizes are read from names or the `volume` column in ml, cl, l, g and kg
   (e.g. "50ml", "5 cl", "1L", "250 g", "0,5 kg"); a product with no readable size still
   appears with its shelf price and "-" for the per-100 figure, and no per-100 ratio is
   given between a ml product and a g product. Tested.
4. With `--kinz <csv>` the script reads competitor products from the database read-only
   (the new module has no `session.add`, `commit`, `delete` or `merge`), `--csv <path>` writes
   the rows with a header, and on a database that was never initialised it exits 2 with a
   one-line hint instead of a traceback. Tested.
5. `pytest -q` (whole suite) and `ruff check .` both pass, and CI (Tests and Lint) is green
   on the PR head commit.

## Verdict (fresh Opus judge, given only repo path, branch and this file)

**VERIFIED**: all 5 checks PASS.

1. PASS: `--demo` exits 0 under `env -i` and with `socket.connect` patched to fail; `src.database` never imported. Different-size rows checked by hand: figue 30 ml @149 = 496.67/100ml vs 15 ml @95 = 633.33, ratio 1.28; argan 50 ml @39 = 78 vs 100 ml @45 = 45, ratio 0.58; hydrolat 17 vs 11, ratio 0.65.
2. PASS: tests `test_rivals_only_from_the_same_category`, `test_kinz_own_competitor_row_is_never_a_rival`, `test_no_shared_word_means_no_rival_not_an_arbitrary_one`. Judge's own inputs: filler-only or size-only overlap gives no rival; accents folded; "Kinz Oils", "les produits KINZ", "Kinzou" excluded; cross-category ignored. Caveat: `--exclude X` replaces the default `kinz` exclusion (documented behaviour).
3. PASS: parametrised size tests plus judge's own (2 l, 1,5L, 75CL, 250G, 0.5KG, 100 gr); no-size row shows "-"; no ratio between ml and g.
4. PASS: no write calls in the module (guarded by a test); scratch DB sha256 unchanged after `--kinz ... --csv`, CSV header + correct rows, KINZ competitor excluded; uninitialised DB exits 2 with the error plus a hint, no traceback (two lines, not literally one).
5. PASS: 768 passed, `ruff check .` clean; CI Lint and Tests success on 3e4b2f2.

Merged as https://github.com/Kinz-org/kinz-competitor-intelligence/pull/16 (squash 3d68f1b).
