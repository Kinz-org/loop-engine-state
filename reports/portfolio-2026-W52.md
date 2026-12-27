# Portfolio review — 2026-W52

Scheduled Sunday run, 2026-12-27. Method: github-portfolio-builder, followed by hand. Audience: collaborators. Labels: verified / reported / unresolved.

**Reviewed:** the three repos reviewed longest ago: `Next.js-SaaS` and `kinz-fidelite` (2026-12-06), then `btc-llm-sentiment` (2026-12-13; first in registry order among that run's three).
- `Next.js-SaaS` @ `0624ba7` (2026-12-25)
- `kinz-fidelite` @ `639b0d8` (2026-10-11)
- `btc-llm-sentiment` @ `6eba14d` (2026-10-22)

## Next.js-SaaS
Ten commits since W49 (#57-#69, #80, #81: budget alerts, rate-limit pruning, redirect hardening, GDPR audit row, `pnpm env:check`). The README kept up: the new `env:check` paragraph matches `scripts/env-check.ts` (`--production`, `--json`), every script it names is in `package.json`, all 9 relative doc links resolve, the plan table matches `src/lib/billing/plans.ts`, "25 models" matches `prisma/schema.prisma`, and no `any` appears in `src/`. No new small fix.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | Version badge 1.1.0 vs `package.json` 1.0.0 | README L9, `package.json:3` | needs owner (unchanged since W43) |
| verified | Dependabot #79 (`@ai-sdk/react` 1 → 4) red on Build and Security Scans; needs the chat UI migrated, not a bump | check-runs on #79 head | needs owner (or a dedicated migration PR) |
| reported | "4-6 weeks" saved, "0 minutes" to billing, "the **only** AI SaaS boilerplate that ships with MCP" | README "Why use this?" | needs owner (no evidence in repo) |
| reported | Contact, credits and copyright name the personal `@nassim0014` account | README, `LICENSE` | needs owner |

## kinz-fidelite
No commit since 2026-10-11, so the W43/W46/W49 findings still hold. Registry `worked_by: none`, so this job changed nothing.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | "Les trois espaces" table has four rows (`/admin`) | README | needs owner |
| verified | "La CI GitHub lance tout à chaque pull request", but Actions has 0 runs ever | `actions/runs` total_count 0 | needs owner |
| verified | `package.json` has no `license` field; LICENSE is MIT | `package.json` | needs owner |

## btc-llm-sentiment
No commit on `main` since 2026-10-22; the last push CI on `main` is still red (Docker build). Open PRs #7, #8, #9 still wait on held #4.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | Every `make` target fails on `main` (spaces, not tabs) | `Makefile` @ `6eba14d` | fix waits in [PR #8](https://github.com/Kinz-org/btc-llm-sentiment/pull/8), blocked by Docker build |
| verified | Docker build red on `main` and every PR; the fix edits `ci.yml` | [PR #4](https://github.com/Kinz-org/btc-llm-sentiment/pull/4) (`hold`) | needs owner |
| verified | Phase 2 README table vs `outputs/*.csv` disagree | carried from W44 | needs owner |
| reported | "production-grade"; Streamlit badge points at a personal `nassim0014` app | README:10 | needs owner |

## Needs the owner
- btc-llm-sentiment: merge #4 (`ci.yml`, Trivy `load: true`). Until then `main` stays red and #7, #8, #9 cannot merge.
- kinz-fidelite: Actions has never run; check the repo/org Actions settings so the README's "CI on every PR" is true.
- Next.js-SaaS: decide on #79 (`@ai-sdk/react` 4 needs a chat UI migration), pick the real version (badge 1.1.0 vs 1.0.0), and whether the "only boilerplate with MCP" and time-saved claims stay.
- Keep the personal `@nassim0014` links in Next.js-SaaS and btc-llm-sentiment, or move them to Kinz-org?
