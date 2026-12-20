# Portfolio review — 2026-W51

Scheduled Sunday run, 2026-12-20. Method: github-portfolio-builder, followed by hand. Audience: collaborators. Labels: verified / reported / unresolved.

**Reviewed:** the three repos reviewed longest ago: `kinz-price-bridge` and `kinz-secure-commerce-hub` (2026-11-29), then `analytics-service-toolkit` (2026-12-06; first in registry order among that run's three).
- `kinz-price-bridge` @ `c4f3327` (2026-10-11)
- `kinz-secure-commerce-hub` @ `d5724cf` (2026-10-22)
- `analytics-service-toolkit` @ `03cf46e` (2026-10-14)

None of the three has a commit on `main` since its last review. Earlier findings were re-checked against the current tree and still hold. No new small fix, so no PR this run. Every fix that is possible here is either in an open PR that cannot merge (red or missing CI) or needs the owner.

## kinz-price-bridge
Working code with tests behind a README that still calls it an empty scaffold. Registry `worked_by: none`, so this job changes nothing.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | README:18 "**Scaffold** … No functional code yet" and README:34 `pytest -q  # no tests yet`; `tests/` holds 39 test functions | [README](https://github.com/Kinz-org/kinz-price-bridge/blob/c4f3327/README.md) | needs owner |
| verified | Layout block lists `docs/` (README:54); no `docs/` in the tree | `ls` @ `c4f3327` | needs owner |

## kinz-secure-commerce-hub
Tree, quick start and docs match the code. `main` is still red on "Security scans" only (the other five checks pass on `d5724cf`), so the README CI badge shows failing and #5/#6 cannot merge. The cause is known: with SARIF output Trivy ignores the severity filter; the fix is #7, held because it edits `ci.yml`.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | "Security scans" red on `main`; fix in [#7](https://github.com/Kinz-org/kinz-secure-commerce-hub/pull/7) (`hold`, edits `ci.yml`) | check-runs on `d5724cf` | needs owner |
| verified | CONTRIBUTING:20 "Backend (67 tests, ~5s)" is stale | `CONTRIBUTING.md:20` | fix waits in [#6](https://github.com/Kinz-org/kinz-secure-commerce-hub/pull/6), blocked by Security scans |
| verified | README:45 "real KINZ product data, real EDA" vs `docs/threat-model.md:62` "Sample dataset is synthetic" | both files | needs owner (since W42) |
| reported | "A production-grade, security-first … platform" (README:12) | no deployment or load evidence in the repo | needs owner (wording) |

## analytics-service-toolkit
The quick start works as written: `pip install -e ".[dev]"`, `pytest` (84 passed, 2 skipped), `astk demo` runs end to end with no config, `astk version` prints 0.1.0 matching `pyproject.toml`. The blocker is GitHub Actions: it has never run in this org, so PRs #4-#10 have no checks.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | Actions has 0 runs; `ci.yml` is active but push/pull_request never trigger, so #4-#10 cannot merge | `actions/runs` total_count 0 | needs owner (check Actions settings for the repo) |
| verified | Quick start, CLI commands and version match the code | local run @ `03cf46e` | nothing to fix |
| verified | Of the four services README:17-19 names, only `kinz-margin-guardian-pipeline` imports `astk` (plus `feed-quality-gate` mentions it); a collaborator may read "Why this exists" as a list of users | grep of the sibling repos | needs owner (wording, optional) |
| verified | Side note: `kinz-margin-guardian-pipeline/src/config.py:13` calls this repo "private"; it is public | that file | for next margin-guardian review |

## Needs the owner
- analytics-service-toolkit: GitHub Actions has never run here (0 runs). Until it does, nothing in this repo can merge.
- kinz-secure-commerce-hub: merge #7 (`ci.yml`, Trivy SARIF severity) to turn `main` green and unblock #5/#6.
- kinz-price-bridge: README still says "scaffold, no tests"; it has 39 tests. Repo is not worked by the loops.
