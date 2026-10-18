# Rules and decisions

## The four house verdicts
Every prediction gets exactly one of: **NAILED IT**, **PARTLY RIGHT**, **NOT YET**, **COMPLETELY BONKERS**. Nothing else is a verdict; `verdict: INCONCLUSIVE` fails the build.

## The living archive
- Checked predictions stay **open** and are re-checked every week, even when nothing changes.
- Each claim keeps a dated **verdict history** (oldest first), shown on the episode page as a timeline; cards show "Still open · Last checked …".
- Each check records a **check result**, separate from the verdict: `aired`, `unchanged`, `changed` or `inconclusive`. Only a `changed` check, with sources that settle it, can move a verdict. An `inconclusive` check (thin evidence, e.g. one secondary source) keeps the old verdict.
- Every claim has a **falsifier**, written before the evidence arrives: what would make it right and what would make it wrong, built only from facts its sources already support.
- The latest entry of an open claim names **one** `next_action` for the next weekly check.
- Full rules: [claims schema](https://github.com/Honey-Badger-Labs/tomorrow-gazette-archive/blob/main/docs/claims-schema.md).

## Sourcing and corrections
- Every fact links to a source (https). Unverified points are asked as questions, not stated.
- **Correction policy (decided 17 Oct 2026):** low-risk claims backed only by secondary sources may stay in. If one is challenged, the show makes an on-air apology and correction and credits whoever spotted it.

## Production checks upstream (in the private production repo)
- **Pre-air QC gate:** a scored pass / warn / block report on every finished cut (review-copy format, no clipped line endings, sound effects well under DOT's voice, every claim sourced).
- **Story scout:** a free weekly RSS and keyword scan that feeds the weekly living-archive check. Its results are leads, not sources.

## How changes land
- `main` is protected by the **Public Ruleset**: no deletion, no force-push, a PR with **1 approval**; stale approvals are dismissed on push; an extra approval is needed for changes pushed by someone else; **CodeQL results are required**.
- **CodeQL needs a result for every language already analysed on `main`** (Actions, Ruby and Python). A PR whose scan misses one stays blocked even with green checks: push a commit (an empty one works) so the scan re-runs and covers it.
- **Bring the PR up to date with `main` before asking for approval.** Updating afterwards changes the merge base and dismisses the approval.
- Authors can't approve their own PRs. Jakes approves every public change.

## Decision log
| ID | Date | Decision |
|---|---|---|
| AD1 | 15 Oct 2026 | Jekyll via the `github-pages` gem, built and deployed by GitHub Actions; episodes are a Jekyll collection. Revisit if Phase 2 is approved |

Source: [docs/decisions.md](https://github.com/Honey-Badger-Labs/tomorrow-gazette-archive/blob/main/docs/decisions.md)
