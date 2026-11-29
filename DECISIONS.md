# ModelLeague decisions

Seeded 2026-11-29 from repo history; draft until the maintainer confirms.

Each entry gives the decision, the reason (quoted or closely paraphrased from the source, or "reason not recorded" when the repo gives none), and the source: a tracked file with line numbers, or a commit hash. Agent instructions are in [`AGENTS.md`](AGENTS.md). The architecture is in [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Game design

### D1. Scoring: the Index and its weights

- **Decision:** each model gets a 0-100 Index score: 50% Quality, 25% Value, 15% Momentum, 10% Adoption. Each component is normalized to 0-100 before weighting.
- **Why:** the design rationale (SPEC.md, "Design rationale"): Value "creates the sleeper lane (cheap-and-good scores well) so drafts diversify"; Momentum "makes release weeks feel different on the scoreboard"; Adoption is capped "so hype cannot dominate"; news events make "following the models" and "playing the game" the same activity.
- **Source:** `SPEC.md:83-101`. The formula is also rendered as text on the methodology page (`site/build.py:364-365`). No code computes it yet (see ARCHITECTURE.md).

### D2. Scoring table is the rulebook

- **Decision:** the scoring table in `data/league.json` is the rulebook. The weekly tick scores against it.
- **Why:** "The tick scores against it, not a private copy." (SPEC.md, "Data policy", item 4). That is the stated reason.
- **Source:** `SPEC.md:113-114`; `data/league.json` (`scoring`).

### D3. Points only, never real money

- **Decision:** bets, balances and scores are league points. No real money, ever.
- **Why:** reason not recorded. The repo lists it under "Decisions locked (user, 2026-11-09)" as "Betting: points only, never real money."
- **Source:** `SPEC.md:73-74`, `SPEC.md:193`; `README.md:22`; footer in `site/build.py:111-112`.

### D4. Teams and draft shape

- **Decision:** 4 to 5 teams per league, a snake draft of 5 rounds (25 picks), and a bot team that fills an unfilled founder slot and drafts on the Value component.
- **Why:** "small, tight" (SPEC.md:190) for the team count. The bot exists "so a 4-human league still runs a full snake" (SPEC.md:32-33).
- **Source:** `SPEC.md:29-33`, `SPEC.md:190`. `data/league.json` has 5 team slots per league. SPEC.md:30 says 5 teams, and SPEC.md:190 says 4 to 5 teams; both are the maintainer's statements and are kept as written.

### D5. Season shape

- **Decision:** 13 weeks, one tick each Sunday evening. Champion is the most total points, with ties broken by most weekly wins, then points against.
- **Why:** reason not recorded.
- **Source:** `SPEC.md:76-82`; `data/league.json` (`site.season_weeks` = 13).

### D6. Website is the primary surface

- **Decision:** the website is the primary surface. No Discord or chat delivery.
- **Why:** "The site is the primary surface (no chat/Discord delivery — the audience watches the site)." (SPEC.md:17-18).
- **Source:** `SPEC.md:16-18`, `SPEC.md:191`.

### D7. Name

- **Decision:** the game is called ModelLeague.
- **Why:** "'LLM League' is taken by 22bet" (SPEC.md:189).
- **Source:** `SPEC.md:189`; prior-art table `SPEC.md:164-166`.

### D8. Two-layer weekly pipeline (planned, not built)

- **Decision:** the weekly work is two layers. A deterministic data tick pulls the sources, computes the Index and settles bets, then a separate, small-context job writes the week page, commits, pushes and verifies the deploy.
- **Why:** the design follows "the no-agent-cron-pipeline pattern" (SPEC.md:137-138). It runs "Fully unattended: no notifications, commit history is the log, bounded retries then auto-revert on failure." (SPEC.md:146-149).
- **Source:** `SPEC.md:137-149`, `SPEC.md:180-183`. Status: phase 2. No tracked script implements it.

## Data and access

### D9. Full auto-collection, last-known fallback, no invented figures

- **Decision:** every tick pulls every source. A failed source is a labeled coverage gap with its last known value and date. No figure without a source and a date is rendered.
- **Why:** reason not recorded. The data policy calls itself "non-negotiable" (SPEC.md:103). The decision is listed as "Scraping: full auto-collection with last-known fallback" (SPEC.md:192).
- **Source:** `SPEC.md:103-112`, `SPEC.md:192`; `README.md:62-69`; `1d2e114` (subject: "Initial ModelLeague site").

### D10. Preseason: no scores, provisional pools, empty standings

- **Decision:** before Season 1 there are no scores on the site. Pools are marked provisional and the baseline is unset. Standings stay empty.
- **Why:** "in preseason state (no scores exist yet by design)" (commit `1d2e114`). "Preseason means no scores at all." (SPEC.md:108-109).
- **Source:** `1d2e114` (body); `SPEC.md:108-109`, `SPEC.md:176-181`. The pools are "provisional, assembled from current public leaderboards ... as of 2026-11-09 and frozen at the Season 1 draft" (`1d2e114`, body).

### D11. The gate is client-side, and the password is never in the page

- **Decision:** the site is gated by a password check in the browser. The page holds only the SHA-256 of the password, in `site.gate_sha256` in `data/league.json`. Setting `site.gate_enabled` to `false` removes the gate.
- **Why:** "GitHub Pages is static hosting with no server, so the gate is client-side" (commit `3d9ef9c`). "The password itself never appears in the page" (`3d9ef9c`).
- **Source:** `3d9ef9c` (body); `site/assets/gate.js`; `site/build.py:69-81`; `data/league.json` (`site.gate_enabled`, `site.gate_sha256`).
- **Note (flagged for the maintainer):** the subject line of `8a9a662` names the password in plain text. The repo is public, so the password is readable from history. The value is not copied here.

### D12. Repository is public; SPEC.md lives at the root

- **Decision:** the repo is public, because the site is a website, "like `whos-still-in`" (SPEC.md:129-130). `SPEC.md` is at the repo root, not in `docs/`.
- **Why:** "GitHub Pages serves the docs/ folder as the site root, so the full spec (rosters, design decisions, prior art) was being served publicly at /modelleague/SPEC.md with no gate. Root-level files are never served." (`3d9ef9c`, body).
- **Source:** `SPEC.md:129-130`; `README.md:28-30`; `3d9ef9c`.

## Site and build

### D13. Every page is rendered from one data file into a committed `docs/`

- **Decision:** `site/build.py` renders every page from `data/league.json` into `docs/`. The rendered `docs/` is committed to `main`.
- **Why:** "Everything on the site is a projection of this file." (`1d2e114`, body). "so what is deployed and what is reviewed are the same bytes" (`a90ece4`, body).
- **Source:** `SPEC.md:131-133`; `1d2e114`; `a90ece4`; `README.md:45-46`.

### D14. CI fails when committed `docs/` drifts from the data

- **Decision:** CI rebuilds the site and fails when `git diff --exit-code -- docs/` is not empty.
- **Why:** "The CI check (ci.yml) separately fails a PR when the committed docs/ drifts from the data file, so what is deployed and what is reviewed are the same bytes." (`a90ece4`, body).
- **Source:** `.github/workflows/ci.yml:15-22`; `a90ece4`; `SPEC.md:131-133`.

### D15. Standard library only, Python 3.9+

- **Decision:** the renderer uses only the Python standard library and runs on Python 3.9 or later. CI uses Python 3.12.
- **Why:** reason not recorded. The commit describes the property: "No dependencies, Python 3.9+." (`1d2e114`, body). The deploy header says "The build needs no network and no dependencies." (`deploy.yml:3-4`).
- **Source:** `1d2e114` (body); `README.md:58-59`; `site/build.py:11-16`.

### D16. Deploy by workflow: a push to `main` is a deployment

- **Decision:** GitHub Pages is deployed by a workflow. The build runs, `docs/` is uploaded as the Pages artifact, and the deploy job publishes it. A push to `main` triggers this.
- **Why:** "GitHub Pages for this repo is workflow-based (same pattern as the whos-still-in and apple-llm-performance project sites)." (`a90ece4`, body).
- **Source:** `a90ece4`; `.github/workflows/deploy.yml:3-8`. Pages API build type: `workflow` (read 2026-11-29). README.md (lines 45-46) and SPEC.md (lines 129-130) still say Pages serves `main /docs`, which is the setup `1d2e114` describes.

### D17. The draft page reads a copy of the data in `docs/data/`

- **Decision:** the build copies `data/league.json` to `docs/data/league.json`. `draft.html` fetches it relative to `docs/`.
- **Why:** the subject of `4ad67ad`: "Fix data path: serve league.json from docs/data/ for draft page." The page needs the file at that path.
- **Source:** `4ad67ad` (body); `site/build.py:559-563`; `site/draft.html:232`.

## Automation and access for updates

### D18. League updates go through a manual workflow, not a token in the browser

- **Decision:** league updates (join, leave) are applied by `update-league.yml`, started by a manual workflow run or a dispatch, and committed to `main` by the bot. The browser no longer holds a GitHub token.
- **Why:** "No more GitHub PAT needed" (`f0cd416`, body). The commit also says the deploy button shows the workflow URL with a pre-filled form, and that "Leave League also uses workflow dispatch."
- **Source:** `f0cd416`; supersedes `9a98044`, which had added a PAT input stored in `sessionStorage` ("cleared on browser close") and an automatic update through the API (`9a98044`, body). `.github/workflows/update-league.yml`.

## Conflicts in the sources

- `1d2e114` cites an AGENTS.md that was not tracked at that commit.
- README.md (lines 45-46) and SPEC.md (lines 129-130) say Pages serves `main /docs`. `a90ece4` and the Pages API say the workflow publishes it. The workflow is the current state.
