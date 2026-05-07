# QA card — ftm-no-protections

## Description

A repo with no protections enabled and a high flake rate (40%). Drives the "needs everything turned on" verdict family and the "biggest disruption" suggested-card bucket on the landing hero.

## Audit cells exercised

- §3.4 #2 next-action — "Start with Prevention. Enable Early Flake Detection."
- §5.2 #6 prevention verdict — "{N} new flaky tests reached your default branch this month. Prevention is off."
- §6.2 #4a/#4b mitigation verdict — "{N} flaky failures reached your pipelines this month."
- §2.5 suggested-card buckets: quick-enable (EFD off + has activity), biggest-disruption (≥20 pipeline failures)

## Required Datadog toggles

| Toggle | State | Notes |
| --- | --- | --- |
| EFD | **off** | Repo settings |
| PR Gate | **off** | No rule covers this repo |
| ATR | **off** | Repo settings |
| Policies | **none** | Default policy off |

## Special setup steps

None.

## Expected verdicts (after warm-up)

- §3.4 next-action: "Start with Prevention. Enable Early Flake Detection."
- §5.2 prevention verdict: "{N} new flaky tests reached your default branch this month. Prevention is off." where N matches `newFlakyTests` count
- §6.2 mitigation verdict: "{N} flaky failures reached your pipelines this month. Turn on Mitigation to recover them and isolate tests that keep flaking."

## Readiness

- T+3: biggest-disruption ≥20 pipeline failures (after dense `*/10 min` cron)
- T+14: full population including `newFlakyTests > 0`

## How to refresh

```bash
git commit --allow-empty -m "rerun" && git push
```
