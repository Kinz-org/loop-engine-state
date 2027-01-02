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
