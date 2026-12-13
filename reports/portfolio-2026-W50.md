# Portfolio review — 2026-W50

Scheduled Sunday run, 2026-12-13. Method: github-portfolio-builder, followed by hand. Audience: collaborators. Labels: verified / reported / unresolved.

**Reviewed:** the three repos reviewed longest ago: `feed-quality-gate` and `kinz-margin-guardian-pipeline` (2026-11-22), then `btc-llm-sentiment` (2026-11-29; first in registry order among that run's three).
- `feed-quality-gate` @ `2e186c3` (2026-12-11)
- `kinz-margin-guardian-pipeline` @ `0a9bbaa` (2026-12-10)
- `btc-llm-sentiment` @ `6eba14d` (2026-10-22)

## feed-quality-gate
Six PRs landed since W47 (#11-#16). Every README command still behaves as documented: 122 tests pass, ruff is clean, `fqg check` prints the documented output and exits 1, and `--report/--clean/--quarantine/--html`, `explain` and `init` all work. Both relative links resolve. One README promise runs ahead of the code.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | The exit-code table promises `2` for an "unparseable" feed, but a malformed `.json` exits 1 with a traceback. Already a backlog bug, so the code should change, not the README | [README](https://github.com/Kinz-org/feed-quality-gate/blob/2e186c3/README.md) exit table; [IMPROVEMENTS.md](https://github.com/Kinz-org/feed-quality-gate/blob/2e186c3/docs/IMPROVEMENTS.md) open item | left for kinz-polish |
| verified | Push and PR events still start no Actions run. All 16 runs ever were `workflow_dispatch`, so the badge only reflects manual runs | `actions/runs` | needs owner |
| verified | `ci.yml` still calls astk a private repo. README and `pyproject.toml` say it is public | `.github/workflows/ci.yml` Install step | needs owner (workflow file) |

## kinz-margin-guardian-pipeline
Quick start verified: `scripts/demo.py` and `price_floor.py --cogs 30` (58.819 TND) print what the README says, and the CI-equivalent suite gives 215 passed, 1 skipped. `main` is green. The Airflow 2.9, Postgres 16, 60-minute JWT and 40% default threshold claims match the code. The repository tree was missing six files.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | Tree omitted `tests/test_auth_defaults.py` (#31), `dashboard/analysis.py`, `.pre-commit-config.yaml`, the issue template and the `api/` `__init__` files | `git ls-files` vs README | fixed in [PR #38](https://github.com/Kinz-org/kinz-margin-guardian-pipeline/pull/38) (merged) |
| verified | "real-time" tagline vs a daily 06:00 batch on simulated prices | `airflow/dags/margin_guardian_dag.py` schedule | needs owner (wording, since W44) |
| verified | `make check` skips `tests/test_alert_manager.py` (its venv lacks astk and the API deps) | carried from W47 | needs owner (Makefile) |

## btc-llm-sentiment
No commit on `main` since 2026-10-22. CI on `main` is still red on Docker build. New since W48: #9 (creative, Sharpe significance), which also fails only Docker build. All relative README links resolve.

| label | finding | evidence | outcome |
|---|---|---|---|
| verified | Every `make` target fails on `main` (spaces, not tabs) | `Makefile:26` | fix waits in [PR #8](https://github.com/Kinz-org/btc-llm-sentiment/pull/8), blocked by Docker build |
| verified | Docker build red on `main`, #7, #8 and #9; the fix edits `ci.yml` | [PR #4](https://github.com/Kinz-org/btc-llm-sentiment/pull/4) (`hold`) | needs owner |
| verified | Phase 2 README table vs `outputs/*.csv` disagree | carried from W44 | needs owner |
| reported | "production-grade"; Streamlit badge points at a personal `nassim0014` app | README:10 | needs owner |

## Needs the owner
- btc-llm-sentiment: merge #4 (`ci.yml`, Trivy `load: true`). Until then `main` stays red and #7, #8 and #9 cannot merge.
- feed-quality-gate: Actions only runs on manual dispatch. Check the repo/org Actions settings so push and PR events trigger CI.
- feed-quality-gate: reword the "private repo" comment in `ci.yml`.
- margin-guardian: keep or drop "real-time"; should `make setup` install astk and the API deps so `make check` runs everything?
- btc-llm-sentiment: keep the personal Streamlit link, or move it to Kinz-org; regenerate `outputs/` or update the Phase 2 table.
