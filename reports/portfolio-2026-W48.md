# Portfolio review — 2026-W48

Scheduled Sunday run, 2026-11-29. Method: github-portfolio-builder, followed by hand. Audience: collaborators. Labels: verified / reported / unresolved.

**Reviewed:** the three repos reviewed longest ago: `kinz-price-bridge` and `kinz-secure-commerce-hub` (2026-11-08), then `btc-llm-sentiment` (2026-11-15; first in registry order among that run's three).
- `kinz-price-bridge` @ `c4f3327` (2026-10-11)
- `kinz-secure-commerce-hub` @ `d5724cf` (2026-10-22)
- `btc-llm-sentiment` @ `6eba14d` (2026-10-22)

None of the three has a new commit on `main` since its last review. Every earlier finding was re-checked against the current tree and still holds. No new small fix was found, so this run opened no PR. The fixes from earlier runs are still open, blocked by red CI jobs on `main`.

## kinz-price-bridge
The code does more than the README says (39 test functions, CI Lint and Tests green on `main`). Registry `worked_by: none`, so this job changed nothing.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | README "**Scaffold** … No functional code yet" and `pytest -q  # no tests yet`; `tests/` holds 39 tests | [README](https://github.com/Kinz-org/kinz-price-bridge/blob/c4f3327/README.md) | needs owner (repo not worked by loops) |
| verified | Layout lists `docs/`, which is not in the tree | README layout block; `ls` | needs owner |
| verified | All relative README links resolve; CI green on `main` | check-runs on `c4f3327` | nothing to fix |

## kinz-secure-commerce-hub
Tree, quick start and docs match the code (verified 2026-11-08, no commit since). `main` has had a red "Security scans" job since 2026-10-22: the Trivy image scan exits 1 on HIGH/CRITICAL findings not in `.trivyignore`. That red job blocks the W45 fix (#6) and every other PR.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | CONTRIBUTING "Backend (67 tests, ~5s)" is stale (109 ran at W45) | `CONTRIBUTING.md:20` | fix waits in [PR #6](https://github.com/Kinz-org/kinz-secure-commerce-hub/pull/6), blocked by Security scans |
| verified | "Security scans" red on `main` and on #5/#6; the README CI badge shows failing | check-runs on `d5724cf` (Trivy step, exit 1) | needs owner / upkeep |
| verified | README:45 "real KINZ product data, real EDA" vs `docs/threat-model.md:62` "Sample dataset is synthetic" | both files | needs owner (since W42) |
| reported | "A production-grade, security-first … platform" (README:12) | no deployment or load evidence in the repo | needs owner (wording) |
| unresolved | External links (shields.io, docs.astral.sh, python.org, opensource.org) could not be fetched from the sandbox | proxy returned no response | recheck by hand |

## btc-llm-sentiment
Unchanged since W44. The Makefile still uses spaces instead of tabs (`Makefile:26`), so every `make` target fails. The fix (#8) is green except Docker build, which stays red until held PR #4 (`ci.yml`) lands.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | Every `make` target fails on `main` (spaces, not tabs) | `Makefile:26` @ `6eba14d` | fix waits in [PR #8](https://github.com/Kinz-org/btc-llm-sentiment/pull/8), blocked by Docker build |
| verified | Docker build red on `main` and on #7/#8; the fix edits `ci.yml` | [PR #4](https://github.com/Kinz-org/btc-llm-sentiment/pull/4) (`hold`) | needs owner |
| verified | Phase 2 README table vs `outputs/*.csv` disagree | carried from W44 | needs owner |
| reported | "production-grade"; Streamlit badge points at `nassim0014-btc-llm-sentiment.streamlit.app` | README:10 | needs owner |
| verified | Both Colab notebook paths exist in `notebooks/` | `ls notebooks/` | nothing to fix |

## Needs the owner
- btc-llm-sentiment: merge #4 (`ci.yml`, Trivy `load: true`). Until then `main` stays red and #7/#8 cannot merge.
- kinz-secure-commerce-hub: Trivy "Security scans" red on `main` since 2026-10-22; fix the image CVEs or extend `.trivyignore` so #5/#6 can merge.
- kinz-price-bridge: update the "Scaffold / no tests" README, or put the repo in loop rotation (`worked_by`) so this job can.
- kinz-secure-commerce-hub: "real KINZ data" vs "synthetic dataset", and the "production-grade" wording.
- btc-llm-sentiment: keep the personal `nassim0014` Streamlit link, or move it to Kinz-org; regenerate `outputs/` or update the Phase 2 table.
