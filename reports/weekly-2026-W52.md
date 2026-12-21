# Weekly summary 2026-W52 (15 - 21 Dec)

## Shipped (15 PRs merged)
- Next.js-SaaS #69: auth callback and login no longer follow an off-site or javascript: ?redirect= (polish, 21 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/69
- Next.js-SaaS #68: stripe 23.3.0 with the API version it requires; replaces Dependabot #51 (upkeep, 20 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/68
- Next.js-SaaS #67: 8 green Dependabot updates batched on a loop branch, the gitleaks-only failures closed (upkeep, 19 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/67
- Next.js-SaaS #66: removing a team member requires members:remove, so a VIEWER can't remove others (polish, 18 Dec). https://github.com/Kinz-org/Next.js-SaaS/pull/66
- margin-guardian #46: PUT /thresholds updates products.updated_at (polish, 21 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/46
- margin-guardian #40: JWTs must carry exp and sub; no default admin role (polish, 16 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/40
- margin-guardian #41-#45: Dependabot bumps (pytest, fastapi, uvicorn, psycopg, streamlit) (upkeep, 18 Dec). https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pulls?q=is%3Amerged
- feed-quality-gate #18: the gate fails when the configured id_column is missing from the feed (polish, 18 Dec). https://github.com/Kinz-org/feed-quality-gate/pull/18
- feed-quality-gate #17: empty or corrupt feed files exit 2 with one line, not a traceback (polish, 16 Dec). https://github.com/Kinz-org/feed-quality-gate/pull/17
- kinz-competitor-intelligence #14: KINZ category gap report (lab, 19 Dec). https://github.com/Kinz-org/kinz-competitor-intelligence/pull/14
- accounting-analysis #22: the read-only CI gate now fails closed on blank methods or a missing column (ledger, 15 Dec). https://github.com/Kinz-org/kinz-accounting-analysis-20260623-102129/pull/22

## Broken or stuck
- Next.js-SaaS: the old gitleaks-blocked Dependabot pile is cleared (#67, #68). Dependabot opened a fresh batch #70-#79 this morning; #79 (@ai-sdk/react 1 -> 4) replaces #62 and still needs a chat UI migration.
- btc-llm-sentiment: Docker build red. The fix (#4) edits ci.yml and waits for you; #7, #8, #9 blocked behind it.
- secure-commerce-hub: main red on CI since October. One-line ci.yml fix in #7, on hold for you; #5/#6 blocked.
- analytics-service-toolkit: Actions never runs, so agent PRs #4-#10 cannot merge.
- On hold for you: accounting #8-#11, #13, #15-#17 and new #23 (TVA wording; changes how a figure is presented); margin-guardian Dependabot #11 (edits workflows); kinz-competitor-intelligence #7 (scraper fix). Vault #4 waits by design (now W43-W51).
- Market watch (15 Dec): batch-2 of the scrape still saves nothing; 24 N-Z competitors, kinzoils.com included, are lost each week.
- kinz-fidelite, kinz-stock-sync and the vault have no CI runs on main; price-bridge and feed-quality-gate last ran CI on main on 11 Oct (feed-quality-gate's two merges this week had green PR CI).

## Jobs that did not run
- **17 Dec: both fires missing.** No record at all for upkeep (01:45), ledger (Thu 01:45) or heartbeat (06:45). The routine either did not fire or died before writing anything. Every other day ran.
- Counts, 15 Dec night to 21 Dec morning: upkeep 6/7, heartbeat 6/7 (all 6 skipped because work had landed), ledger 2/3, polish 3/3, market-watch 1/1, lab 1/1, portfolio 1/1, vault 1/1, digest 1/1.
- kinz-genesis (laptop, Wed 16 Dec): no record. It has never written one here since moving to Kinz-org.

## Creative verdict
Lab ran 19 Dec: KINZ category gap report for kinz-competitor-intelligence (#14), judged VERIFIED (5/5), merged.
The judge reran the checks against a scratch database and read the tests.
All 11 experiments so far ended VERIFIED, 7 in a row on the first try since 7 Nov. The checks are concrete, but a streak this long still deserves a look at whether the success checks are set too easy.

## Next week
Rotation cursor is 0: analytics-service-toolkit and btc-llm-sentiment again. Both are blocked
(no Actions runs; red Docker build), so polish keeps skipping past them until #4 lands and Actions runs.
All 12 registry repos are attached.
