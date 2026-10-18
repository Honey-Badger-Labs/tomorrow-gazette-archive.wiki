# Workflows and schedules

All times are SAST (UTC+2).

| Workflow | File | Runs | What it does |
|---|---|---|---|
| Site | `.github/workflows/site.yml` | Every PR, push to `main`, **Mondays 08:00 SAST** (`0 6 * * 1` UTC), manual | Tests the checks, checks episode and claims files, builds Jekyll, checks every link; deploys to Pages from `main` (not on the scheduled run) |
| Failure alerts | `.github/workflows/failure-alerts.yml` | After every Site run (not PR runs) | A failed run on `main` or on schedule opens one issue labelled `ci-failure`; later failures comment on it; the next green run closes it. Reads runs and writes issues only, no code checkout |
| CodeQL | GitHub default setup | PRs and `main` | Security scanning; its results are required by the ruleset (see [[Rules and decisions|Rules-and-Decisions]]) |

A Monday failure is usually a source link that died: fix the link (or swap in an archived copy) on a branch and open a PR.
