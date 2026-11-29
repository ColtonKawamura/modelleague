# ModelLeague architecture

Where the code is and what each part owns. Why it is that way is in [`DECISIONS.md`](DECISIONS.md). The game design is in [`SPEC.md`](SPEC.md), which this file does not restate.

## File and directory map

| Path | Owns |
| --- | --- |
| `data/league.json` | The only data file, schema v1 (SPEC.md, "Architecture"). Holds `site` (season, `gate_enabled`, `gate_sha256`, contact), `leagues.frontier` and `leagues.open` (teams, model pool, standings, weeks), and `scoring` (the Index components and the event table). |
| `site/build.py` | Renders every page from `data/league.json` into `docs/`, or into `--out DIR`. Standard library only. |
| `site/draft.html` | The draft and team page. Copied into the output by the build. Fetches `data/league.json` at runtime. |
| `site/assets/style.css` | The stylesheet. Copied verbatim into `docs/assets/`. |
| `site/assets/gate.js` | The password gate. Hashes the entered password with SHA-256 and compares it with `site.gate_sha256`. Copied into `docs/assets/`. |
| `docs/` | The built site, committed. Generated; do not hand-edit. Includes `docs/data/league.json`, a copy of the data for the draft page. |
| `SPEC.md` | The full game spec, maintained by the maintainer. At the root so that Pages never serves it. |
| `README.md` | Public description, repository layout, build, data policy. |
| `LICENSE` | License text. |
| `.github/workflows/ci.yml` | On push and pull request: rebuilds and fails if `docs/` drifted from the data. |
| `.github/workflows/deploy.yml` | On push to `main`, and on manual run: builds and publishes `docs/` to GitHub Pages. |
| `.github/workflows/update-league.yml` | On `repository_dispatch` (type `league-update`) and on manual run: applies a join or leave to `data/league.json`, rebuilds, and commits to `main`. |
| `.gitignore` | Ignores `.DS_Store`, `__pycache__/` and `*.pyc`. |

## Data flow

```
data/league.json
  -> site/build.py (build(), PAGES at lines 22-30)
  -> docs/   index.html, rules.html, methodology.html, frontier/index.html, open/index.html,
             draft.html, data/league.json, assets/style.css, assets/gate.js
  -> committed to main
  -> deploy.yml (push to main): rebuilds from the same data, uploads docs/ as the Pages artifact
  -> https://coltonkawamura.github.io/modelleague/
```

In the browser, an inline script in each page's head runs before first paint and hides the league content until the password is entered for the session. `draft.html` reads `data/league.json` relative to `docs/`.

## Build and deploy

- **Local:** `python3 site/build.py`.
- **CI** (`ci.yml`, on push and pull request): Python 3.12, runs the build, then `git diff --exit-code -- docs/`. A mismatch fails the run and says to rebuild and commit.
- **Deploy** (`deploy.yml`, on push to `main` and on manual run): Python 3.12, runs the build, then `configure-pages`, `upload-pages-artifact` of `docs/`, and `deploy-pages`.
- **Pages build type** is `workflow` (GitHub API, read 2026-11-29). README.md (lines 45-46) and SPEC.md (lines 129-130) still say Pages serves `main /docs`. That is the setup commit `1d2e114` describes; commit `a90ece4` moved Pages to the workflow.

## What writes to the repo by itself

- **`update-league.yml` is the only workflow that commits.** It runs on `repository_dispatch` or manual dispatch with the inputs `league`, `action`, `team_name`, `owner_name`, `slot` and `model_ids`. It edits `data/league.json`, runs `site/build.py`, then runs `git add -A`, `git commit -m "Update league data: ..."` and `git push`. It uses `GITHUB_TOKEN` (lines 33-34, 42, 147-157). Its commits are authored as `github-actions[bot]`: `82bd272`, `ff5ced3`, `7c552e0`.
- `ci.yml` and `deploy.yml` write nothing to the repo.
- **Observed in run history** (`gh run list`, read 2026-11-29, the 12 most recent runs): none of the three bot commits started a push-triggered run of `build` (`ci.yml`) or `Build and deploy` (`deploy.yml`). The deploy for `82bd272` was a manual `workflow_dispatch` run. This matches GitHub's rule that events caused by `GITHUB_TOKEN` do not start new workflow runs, except `workflow_dispatch` and `repository_dispatch`. So a bot commit does not redeploy Pages by itself; a human has to run `deploy.yml` or push to `main`.

## Rules the code keeps

- `site/build.py` imports only the standard library (lines 11-16). The README and the deploy header both say the build needs no network and no dependencies.
- Every path in `PAGES` must exist after the build. Otherwise the build exits with `build error: missing <file>` (lines 565-567).
- Every page gets the same header, navigation and footer from `doc()` (lines 48-132). The footer states that every number is dated and sourced.
- The gate is client-side. `doc()` puts an inline script in the head (lines 69-81) that marks `<html>` as gated until `sessionStorage` holds the `modelleague-auth` flag. Setting `site.gate_enabled` to `false` removes the gate (commit `3d9ef9c`).
- The Index formula appears as text on the methodology page (lines 364-365). No code in the repo computes an Index score.

## How to add a feature

1. If it needs data, add the field to `data/league.json` first. The pages are projections of that file.
2. For a new page, write a function in `site/build.py` that returns the body HTML, wrapped by `doc()` so it gets the shared header, footer and gate. Add its output path to the `pages` dict in `build()` and to `PAGES` (lines 22-30), so the missing-file check covers it.
3. For a header link, add it to `nav` in `doc()` (lines 54-61).
4. Run `python3 site/build.py`, check that `git status` shows only the `docs/` changes you expect, and commit `docs/` together with the source change. CI fails if the committed `docs/` differs from what the build produces.
5. Record the decision in `DECISIONS.md`. It is a draft until the maintainer confirms it.

## Known gaps

- **Not in the repo:** the weekly tick, the Index computation, and bet settlement. SPEC.md places the weekly pipeline in phase 2 (lines 137-149, 174-186). No tracked script implements it.
- **Stale statement:** README.md (lines 45-46) and SPEC.md (lines 129-130) say Pages serves `main /docs`. The Pages API reports `workflow` (see Build and deploy).
- **Dangling reference:** commit `1d2e114` says the data policy is "enforced by AGENTS.md/README + SPEC". No AGENTS.md was tracked at that commit. This repo's AGENTS.md is the first one.
- **Password in history (flagged for the maintainer):** the subject line of commit `8a9a662` ("Update site password to ...") contains the gate password in plain text. The repo is public, so anyone can read it from history, and the client-side gate does not hide it. The value is not copied here. Changing it is a one-field edit to `site.gate_sha256` in `data/league.json`, plus a rebuild (commit `3d9ef9c`).
- **UNVERIFIED:** the live site and the gate in a browser were not opened for this document. The build reproduces the committed `docs/` exactly (checked by building to a scratch directory and diffing), but that is not a browser check.
