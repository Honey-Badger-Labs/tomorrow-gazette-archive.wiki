# Insights (as of 18 Oct 2026)

| | |
|---|---|
| Open PRs | 0 (PRs #6–#9 merged 18 Oct) |
| Open issues | 0 |
| Last activity | 18 Oct 2026: failure alerts moved into `.github/workflows/` (PR #9) |
| Dependabot | Security updates on, 0 open alerts; no `dependabot.yml`, so no version-update PRs |
| Secret scanning | On (push protection off) |

## Reuse ideas
- **Failure alerts** came from the GH1MA pipeline-monitor pattern, and the same file already guards the production repo's weekly checks.
- **Falsifiers and `inconclusive`** came from the Reality Loop claims ledger.
- The claims files plus the story scout's "Open claims" matches make the Wednesday weekly check largely mechanical; an update Short can link from a history entry via `video`.

## Risks
- **Weekly link rot:** news sources move or die; the Monday run will fail and open a `ci-failure` issue. Prefer archived copies for old sources.
- **CodeQL language coverage:** a new language on `main` means every later PR must produce a result for it too (see [[Rules and decisions|Rules-and-Decisions]]).
- **Jekyll 3.10 pin** via `github-pages`: fine for a Markdown archive; a plugin outside the allow-list means switching to a plain `jekyll` Gemfile (new decision).
- **Single approver:** every public change waits on Jakes.
- **Public repo:** production files, unreleased episodes and private numbers never belong here.
