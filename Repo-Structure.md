# Repo structure and running it

| Path | What it is |
|---|---|
| `_episodes/` | One Markdown file per **published** episode; data in front matter ([episode schema](https://github.com/Honey-Badger-Labs/tomorrow-gazette-archive/blob/main/docs/episode-schema.md)) |
| `_data/claims/` | One claims file per aired episode: the living archive's predictions, falsifiers and verdict history ([claims schema](https://github.com/Honey-Badger-Labs/tomorrow-gazette-archive/blob/main/docs/claims-schema.md)) |
| `_data/images.yml`, `_data/episode_stills.yml` | Studio images and episode stills |
| `_layouts/`, `_includes/`, `assets/css/` | Layouts and shared pieces: verdict stamp, verdict history, DOT, citations ([style guide](https://github.com/Honey-Badger-Labs/tomorrow-gazette-archive/blob/main/docs/style-guide.md)) |
| `index.md`, `episodes/`, `about.md`, `404.html` | The site's pages |
| `tools/check_episodes.rb`, `tools/check_claims.rb` | Fail the build on a draft, a missing field, an unsourced claim, a future date or a `TODO-` placeholder |
| `tools/check.sh` | Everything CI checks, in one command |
| `tools/check-links.sh`, `lychee.toml` | Link check (lychee) |
| `tools/make_images.py` | Image helper |
| `test/` | Tests and fixtures for the checks |
| `docs/` | Schemas, style guide, decisions, screenshots |
| `collab/` | Backlog and working agreement |

## Run locally
Needs Ruby 3 and Bundler, plus [lychee](https://github.com/lycheeverse/lychee#installation) for links.

```bash
bundle install
bundle exec jekyll serve      # http://localhost:4000/tomorrow-gazette-archive/
tools/check.sh                # episode + claims checks and tests, build, links
```

## Deploy
Merging to `main` runs the **Site** workflow, which builds and deploys to Pages. There is no manual deploy step.

## Add an episode (air day only)
1. Add `_episodes/<n>-<slug>.md` with every required field and a `publish_date` that has passed.
2. Add `_data/claims/<same name>.yml` with the first history entry `check: aired`.
3. Open a PR; CI must pass and Jakes approves.

Nothing goes in before air: seeds for upcoming episodes stay in the private production repo until air day.
