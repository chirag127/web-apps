---
type: Architecture
description: The web-apps repository is an index-only umbrella for standalone web apps, nested as submodules under apps/.
tags: [web-apps, architecture, umbrella]
generated: { by: claude-code, at: 2026-12-10 }
verified: 2026-12-10
---

# Architecture

The repository holds `README.md` (the app index), `AGENTS.md`, `LICENSE`
(MIT) and this `okf/` bundle. It has no source code, package manifest,
build or tests. Child apps go under `apps/<repo>` as Git submodules.

## Indexed apps

Checked with `gh repo view` on 2026-12-10. All are public and archived,
so none is nested yet.

- `chirag127/prepaid-plan-compare-india`: Vite and React prepaid plan
  comparison.
- `chirag127/time-to-money-calculator`: Astro calculators.
- `chirag127/games`: offline browser games PWA.
- `chirag127/multisearchx`: multi-engine search page.
- `chirag127/LyricLens-AI-Song-Meaning-Web-App`: client-side lyrics and
  song-meaning app.

## Not nested

`chirag127/ldcds` redirects to `chirag127/my-lenden-club-portfolio-analysis`
(checked 2026-12-10). It is the loan dashboard planned to move into a
private repository, so it stays out of this public umbrella.

## GitHub

The repository has only the `main` branch. A ReviewSensei workflow is still
registered on GitHub from a closed PR branch; it is not in `main` and does
not run on pushes.
