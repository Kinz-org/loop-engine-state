# Idea: COGS ceiling and margin stress grid for kinz-margin-guardian-pipeline

The pipeline already answers "how low can the competitor price go" (`src/price_floor.py`),
but not the other half of a margin squeeze: "how much can our supplier cost rise before a
product alerts", nor what happens when both move at once. Add a pure `src/stress.py`
(`cogs_ceiling`: the highest COGS, to the millime, at which the real engine raises no alert
at a given competitor price; `stress_grid`: the number of alerting products for every
combination of competitor-price drop and COGS rise) and a `scripts/stress_grid.py` CLI that
prints both for the demo catalogue.

Repo: Kinz-org/kinz-margin-guardian-pipeline. Branch: `claude/loop-creative-20261226-stress-grid`.

## Success checks

1. `pytest tests/test_stress.py -q` passes and contains at least 8 tests.
2. **The ceiling agrees with the real engine.** For each of the 5 products in
   `scripts/demo.py`'s `DEMO_PRODUCTS`, at its competitor price from
   `simulate_competitor_prices(DEMO_PRODUCTS, 42)`, with the default threshold (40%) and B2B
   discount (0.85): calling `src.margin_engine.compute_product_margins` with
   `cogs = cogs_ceiling(...)` gives no alert on either channel, and with
   `cogs = ceiling + 0.001` gives at least one alert. (Confirm with a short Python snippet,
   not only by reading the tests.)
3. `python scripts/stress_grid.py --seed 42` exits 0 and prints (a) a per-product table with
   exactly 5 rows that includes a COGS-ceiling column, and (b) a grid of alert counts whose
   cell for 0% price drop and 0% COGS rise equals the number of rows that
   `python scripts/demo.py --seed 42` marks `ALERT`.
4. **The grid agrees with the real engine.** `python scripts/stress_grid.py --seed 42 --json
   <path>` writes the grid. Every cell equals the count a stranger gets by calling
   `compute_product_margins` directly for each demo product with
   `competitor_price = round(price * (1 - drop/100), 3)` and
   `cogs = round(cogs * (1 + rise/100), 3)` (seed-42 prices, default threshold and
   discount), counting products with any alert. Counts never decrease as the drop or the
   rise grows.
5. `python scripts/stress_grid.py --price-drops 5,abc` and
   `python scripts/stress_grid.py --price-drops 100` each exit non-zero with a one-line
   error message and no Python traceback.
6. `ruff check .` is clean and `pytest tests/ -q` passes on the branch (no new failures or
   skips compared with `main`).
