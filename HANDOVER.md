# Upstream model refit fix, 12 December 2026

## What happened
- Scheduled refresh and chained deploy failed at 01:03/01:04 UTC. Cause: sportsdataverse 0.2.0 (released 11 Dec 22:30 UTC) switched the fourth-down model pair to nflverse's December 2026 refit (sportsdataverse-data `nfl_model_artifacts` release assets re-uploaded 3 Dec). The Gate1 regression test hard-coded the pre-refit win probabilities for the 2020 NFC Championship reference play; the refit moved the field-goal WP ~1.5 pp and flipped the play out of the 1 pp toss-up band, failing "Validate generated data invariants" (and the deploy job's identical pytest step).

## Changes
- `pipeline/tests/test_pipeline.py` (e4eae90): Gate1 test asserts the play's stable facts (options AVAILABLE, "go" preferred, WP sanity band abs=0.05) and verifies the verdict classification follows the documented rules from the current model's outputs, rather than pinning one model revision's exact margin. Deterministic toss-up/boundary logic stays covered by TestVerdictAndBoundaries with mocked rows.
- `pipeline/build_data.py` (3691c1d): `model_version` in meta.json is read from the installed sportsdataverse package at build time (was hardcoded "0.1.4", stale after the refit).
- No production logic changed; verdicts now come from the refit official models for all games.

## Verification
- Local: 45/45 pipeline tests, 50/50 frontend tests, production build, ruff clean on touched files. Gate1 test exercised against fabricated toss-up/leaned/strong model outputs (all branches pass).
- CI: Deploy runs on e4eae90 and 3691c1d succeeded. Manual refresh run 48918528602 succeeded and committed data d29fb11 (data_as_of 2026-12-12 02:21 UTC, weeks 1-14); its chained deploy succeeded. Live site serves the fresh meta.json. Failure issue #10 closed with the diagnosis.

## Notes for Antigravity
- Expect verdict shifts across historical games in d29fb11: the refit recomputed every 2026 decision (~65k lines changed in decisions.json).
- The model-comparison layer (build_model_comparison.py) compares primary against nfl4th's dev rebuild; now that the primary models are the refit, differences may shrink. Not assessed here.

# Data freshness and refresh alerts, 12 November 2026

## Changes
- Header shows the metadata timestamp and week coverage on every tab, wrapping rather than clipping on small screens. Removed the hardcoded fallback date: missing metadata says unavailable.
- Refresh schedule (UTC): Sunday 23:00; Monday and Tuesday 08:00/12:00; Friday 08:00/12:00. Sunday catches early games, Monday catches the rest of Sunday, Tuesday follows MNF, Friday follows TNF. Upstream data availability still governs when games appear.
- A separate failure-only job opens a GitHub issue or updates the existing bot-owned issue with the latest failed-run link. Issue write permission is limited to that job. Alert jobs are serialized to avoid duplicate issues. Close the issue after confirming recovery.

## Checks before merge
- Python pipeline suite: 45 passed (four upstream Polars deprecation warnings).
- Frontend tests, production build and actionlint validation passed.
- Chromium checks: stamp visible at 1280, 390 and 320px; missing metadata shows unavailable. Desktop and mobile screenshots inspected.
- Failure-alert create/update paths tested with a mocked GitHub API, without manufacturing a failed production run or test issue.

## Remaining verification
- Confirm PR checks, merge once, then verify Pages deployment and live timestamp.
- A real future scheduled refresh and a real failure will confirm the external scheduling/issue permissions end to end. No intentional production failure was introduced.

Pull the final merged main with a clean tree before resuming edits. No model or data files changed.
