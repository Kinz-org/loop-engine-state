# Weekly summary 2026-W51 (8 - 14 Dec)

## Shipped (16 PRs merged)
- margin-guardian #39: POST /auth/token rate-limited (5/minute) against password guessing (polish, 14 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/39
- margin-guardian #38: README tree lists the files that were missing from it (portfolio, 13 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/38
- margin-guardian #32: PUT /products rejects an empty or overlong name (422), like POST (polish, 10 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/32
- margin-guardian #33-#37: Dependabot bumps (pydantic, httpx, psycopg2-binary, sqlalchemy, pandas) (upkeep, 10 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pulls?q=is%3Amerged
- Next.js-SaaS #65: nightly cron prunes expired rate_limit_windows rows (polish, 14 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/65
- Next.js-SaaS #64: checkBudget() reads quota and billing period from the same subscription (polish, 11 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/64
- feed-quality-gate #16: --clean/--quarantine CSVs keep values exactly as written (no 007 -> 7) (polish, 11 Dec). https://github.com/Kinz-org/feed-quality-gate/pull/16
- feed-quality-gate #15: `fqg init` refuses a header-only sample (exit 2) (polish/heartbeat, 9 Dec). https://github.com/Kinz-org/feed-quality-gate/pull/15
- kinz-competitor-intelligence #13: tests for get_market_overview city grouping and counts (heartbeat, 12 Dec). https://github.com/Kinz-org/kinz-competitor-intelligence/pull/13
- accounting-analysis #19, #20, #21: test-only cover for the Shopify read-only guard, the ReadOnlyOdoo wrapper, and the monthly runner's main() (ledger, 8/10/13 Dec). https://github.com/Kinz-org/kinz-accounting-analysis-20260623-102129/pulls?q=is%3Amerged

## Broken or stuck
All unchanged from last week. Upkeep found nothing mergeable on 6 of 7 nights.
- Next.js-SaaS: 10 Dependabot PRs (#47-#63) fail only gitleaks, because GITLEAKS_LICENSE is not set as a Dependabot secret (owner-only setting).
- btc-llm-sentiment: Docker build red. The fix (#4) edits ci.yml and waits for you; #7, #8 and now the Lab PR #9 are blocked behind it.
- secure-commerce-hub: main red on Security scans since October. One-line ci.yml fix in #7, on hold for you; #5/#6 blocked.
- analytics-service-toolkit: Actions never runs, so agent PRs #4-#10 cannot merge.
- On hold for you: accounting #8-#11, #13, #15-#17 (change how figures are derived); margin-guardian Dependabot #11 (edits workflows); kinz-competitor-intelligence #7 (scraper fix). Vault #4 waits by design (now covers W43-W50).
- Market watch (8 Dec): batch-2 of the scrape still saves nothing (466 products lost that week).
- kinz-fidelite, kinz-stock-sync, kinz-price-bridge and the vault have no CI runs on main.

## Jobs that did not run
- None missing. Every cloud job has a record for each expected fire, 8 Dec night to 14 Dec morning:
  upkeep 7/7, heartbeat 7/7 (5 skipped because work had landed, 2 merged a fix), polish 3/3
  (9 Dec partial: CI still running, merged next night), ledger 3/3, market-watch 1/1, lab 1/1,
  portfolio 1/1, vault 1/1, digest 1/1.
- kinz-genesis (laptop, Wed 9 Dec): no record. It has never written one here since moving to Kinz-org.

## Creative verdict
Lab ran 12 Dec: Sharpe-ratio significance report for btc-llm-sentiment (#9), judged VERIFIED (6/6).
It is green except the Docker build, so it waits behind #4 like the other btc PRs.
All 10 experiments so far ended VERIFIED, 6 in a row on the first try since 7 Nov. The judge did
check numbers independently this time (Sharpe, PSR), but a streak this long still deserves a look.

## Next week
Rotation cursor is 0: analytics-service-toolkit and btc-llm-sentiment again. Both are blocked
(no Actions runs; red Docker build), so polish will keep skipping past them until #4 lands and Actions runs.
All 12 registry repos are attached.
