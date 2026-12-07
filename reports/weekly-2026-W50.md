# Weekly summary 2026-W50 (30 Nov - 6 Dec, plus the 7 Dec night run)

## Shipped (13 PRs merged)
- Next.js-SaaS #57: cleared the high/critical pnpm audit advisories (next 16.5, zod 4, vitest 4) (upkeep, 5 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/57
- Next.js-SaaS #58: `pnpm env:check`, an offline .env doctor that never prints values (lab, 7 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/58
- Next.js-SaaS #59: budget alerts sent once per period, and the 100% alert is now actually sent (polish, 7 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/59
- margin-guardian #30: API default alert threshold follows DEFAULT_ALERT_THRESHOLD_PCT (polish, 5 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/30
- margin-guardian #31: API refuses logins while JWT_SECRET / API_PASSWORD are the shipped defaults (polish, 7 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/31
- margin-guardian #25-#29: Dependabot bumps (fastapi, python-multipart, numpy, uvicorn, plotly) (upkeep, 4-5 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pulls?q=is%3Amerged
- feed-quality-gate #14: unreadable feed file exits 2 with a one-line message (polish, 5 Dec). https://github.com/Kinz-org/feed-quality-gate/pull/14
- kinz-competitor-intelligence #12: clear init_db hint instead of a traceback in kinz_price_position (heartbeat, 6 Dec). https://github.com/Kinz-org/kinz-competitor-intelligence/pull/12
- accounting-analysis #18: tests for the Shopify client-credentials token exchange, test-only (ledger, 7 Dec). https://github.com/Kinz-org/kinz-accounting-analysis-20260623-102129/pull/18

## Broken or stuck
- Next.js-SaaS: 10 Dependabot PRs (#47-#63) fail only gitleaks, because GITLEAKS_LICENSE is not set as a Dependabot secret (owner-only setting). #49/#51 also fail the build on major bumps.
- Merging was again refused by the session permission check on 4 and 6 Dec (polish, heartbeat, lab, ledger, upkeep). Upkeep merged the waiting PRs on 5 and 7 Dec, so nothing green is left waiting.
- btc-llm-sentiment: Docker build red. The fix (#4) edits ci.yml and waits for you; #7/#8 blocked behind it.
- secure-commerce-hub: main red on Security scans since October. Cause found (Trivy SARIF mode ignores the severity filter); one-line ci.yml fix in #7, on hold for you. #5/#6 blocked.
- analytics-service-toolkit: Actions never runs, so agent PRs #4-#10 cannot merge.
- On hold for you: accounting #8-#11, #13, #15-#17 (change how figures are derived); margin-guardian Dependabot #11 (edits workflows); kinz-competitor-intelligence #7 (scraper fix). Vault #4 waits by design (now covers W43-W49).
- kinz-fidelite, kinz-stock-sync, kinz-price-bridge and the vault have no CI runs on main.

## Jobs that did not run
- **Nothing ran from Mon 30 Nov to Thu 3 Dec**: no record from either routine (night or morning) for 4 days. Jobs resumed on Fri 4 Dec without any change in this repo, so the routine itself did not fire (or died before writing anything).
- Missing because of that gap: upkeep 4 of 8, heartbeat 4 of 8, polish 2 of 4 (30 Nov, 2 Dec), ledger 2 of 3 (1, 3 Dec), market-watch 1 of 1 (1 Dec: the 30 Nov scrape was never checked), and last Monday's digest (no W49 report).
- Ran as planned after 4 Dec: upkeep 4/4, heartbeat 4/4 (2 skipped because work had landed), polish 2/2, lab, ledger, portfolio, vault.
- kinz-genesis: no record for Wed 2 Dec. It runs on the laptop and has never written a record here.

## Creative verdict
Lab ran 5 Dec: `pnpm env:check` in Next.js-SaaS, judged VERIFIED (6/6) and merged on 7 Dec (#58).
All 9 experiments so far ended VERIFIED. The judge rejected a first attempt twice (10 Oct, 24 Oct),
but has passed 5 in a row on the first try since 7 Nov. Worth watching: the judge may have gone soft.

## Next week
Rotation cursor is 0, so the next two repos are analytics-service-toolkit and btc-llm-sentiment.
Both are blocked (no Actions runs; red Docker build), so polish will likely skip past them.
All 12 registry repos are attached.
