# Experiment 2026-12-12 · btc-llm-sentiment · Is the Sharpe real?

Loop: kinz-lab · Run: https://claude.ai/code/session_01FRg7pGEvE68V7HmNM2byJZ
Branch: `claude/loop-creative-20261212-sharpe-significance`

## Idea

The README headlines Sharpe ratios (baseline 3.1, simple strategy 2.55) measured on only
~110 daily returns, where the uncertainty is huge. Add a statistical-significance report,
`scripts/backtest_significance.py` backed by `src/backtest/significance.py`, that takes
`outputs/portfolio_values_over_time.csv` and gives each strategy a block-bootstrap 95%
confidence interval for its annualized Sharpe, the Probabilistic Sharpe Ratio (Bailey &
López de Prado) against zero, and the bootstrap probability of beating buy-and-hold.

## Success checks

1. `python scripts/backtest_significance.py` (from the repo root, numpy + pandas only) exits 0
   and prints a markdown table with exactly one row per strategy column of
   `outputs/portfolio_values_over_time.csv` (5 rows: baseline, lightweight, regularized,
   bilstm, buy_hold), with columns for Sharpe, CI low, CI high, PSR and P(beat buy_hold).
2. The Sharpe point estimate printed for `buy_hold` equals the annualized Sharpe
   (mean/std(ddof=1) × √252 of daily returns) computed independently from the same CSV,
   to 2 decimals; every printed CI contains its point estimate.
3. Running the command twice with the same `--seed` gives byte-identical output, and
   `--out <file>.csv` writes the same rows as a CSV.
4. `pytest tests/test_significance.py` passes with at least 8 tests, including a known-answer
   PSR check and a case where a pure-noise series gets a CI that straddles 0.
5. `ruff check src/ scripts/ tests/` and `bandit -r src/ scripts/ -ll -ii -x tests/` pass, and the
   full `pytest tests/` suite still passes in the CI's lightweight environment.
6. The README documents the command and what PSR / the CI mean, in one short section.

## Verdict (fresh judge, opus, 2026-12-12) — VERIFIED

PR: https://github.com/Kinz-org/btc-llm-sentiment/pull/9 (head d729154). Judge ran everything in a fresh venv with only the CI lightweight deps.

1. PASS — exits 0, table with 5 rows (baseline, lightweight, regularized, bilstm, buy_hold) and Sharpe / CI low / CI high / PSR / P(beat buy_hold) columns; regularized shown as — (never moves).
2. PASS — independent pandas Sharpe for buy_hold 2.8862 over 109 returns; script prints 2.89. All printed CIs contain their point estimate (seeds 42 and 7).
3. PASS — two `--seed 7` runs byte-identical (`cmp`); `--out` CSV has the same 5 rows and matching values.
4. PASS — 13 tests pass; known-answer PSR 0.838913 independently confirmed (skew 0, kurtosis 1, z = 0.99, Φ(0.99)); pure-noise test asserts ci_low < 0 < ci_high.
5. PASS — ruff clean; bandit 0 medium/high; full suite 107 passed, 1 skipped.
6. PASS — README section "Is the Sharpe real? (significance check)" documents the command, CI, PSR and P(beat).
