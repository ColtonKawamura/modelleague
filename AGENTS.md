# ModelLeague: agent instructions

Fantasy football for large language models, built as a static site. One data file, one build script, one committed output folder, served by GitHub Pages. The game design is in [`SPEC.md`](SPEC.md).

## Where things are

Read these in order at the start of a session:

1. This file: commands and standing rules.
2. [`SPEC.md`](SPEC.md): the full game design, data policy, architecture and phases. It is the maintainer's document and carries its own status line.
3. [`ARCHITECTURE.md`](ARCHITECTURE.md): file map, data flow, build and deploy, and the workflows that commit to `main` on their own.
4. [`DECISIONS.md`](DECISIONS.md): the decisions the repo states, with reasons and sources. A draft until the maintainer confirms it.
5. [`README.md`](README.md): the public description and the data policy in short.

There is no progress file in this repo.

## Commands

```sh
python3 site/build.py              # render docs/ from data/league.json (Python 3.9+, standard library only)
python3 site/build.py --out DIR    # render into DIR instead, leaving docs/ alone
git diff --exit-code -- docs/      # CI's drift check, run after a build: fails if docs/ changed
```

No test suite and no linter are tracked. The only check CI runs is the rebuild plus the drift check (`.github/workflows/ci.yml`).

## Standing rules

1. `docs/` is generated. Do not hand-edit it. Run `python3 site/build.py` and commit the result (README.md, "Repository layout"; `ci.yml`).
2. `data/league.json` is the only data file. Every page is a projection of it (commit `1d2e114`). Its scoring table is the rulebook: the weekly tick scores against it, not against a private copy (SPEC.md, "Data policy", item 4).
3. Render no figure without a source and a date. A failed source is a labeled coverage gap with its last known value and date, never "no news" and never a fresh fetch (SPEC.md, "Data policy", items 1-3).
4. Preseason means no scores at all (SPEC.md, "Data policy", item 2).
5. Points only, never real money (SPEC.md, "Betting"; README.md).
6. `SPEC.md` stays at the repo root. GitHub Pages serves `docs/`, so a root file is never served (README.md, "Repository layout"; commit `3d9ef9c`).
7. A push to `main` is a deployment (`.github/workflows/deploy.yml`, line 3).
8. The gate password never appears in the page. The page holds only its SHA-256, in `site.gate_sha256` in `data/league.json` (commit `3d9ef9c`). Commit `8a9a662` is a known exception; see ARCHITECTURE.md, "Known gaps".
9. `update-league.yml` commits data to `main` as `github-actions[bot]`. It can move `main` between your pull and your push.
