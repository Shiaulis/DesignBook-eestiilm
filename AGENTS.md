# AGENTS.md

## Overview

The design book for Eesti Ilm, an iOS weather app for Estonia. It is the shared source of truth for the design language (colours, type, weather symbols, app icon, website look) used by the app repo [Shiaulis/Eesti-Ilm](https://github.com/Shiaulis/Eesti-Ilm) and the website repo [Shiaulis/Website-eestiilm](https://github.com/Shiaulis/Website-eestiilm).

A design change starts here, then becomes follow-up tickets in each project. The projects keep their own copies of the assets they use; never add this repo to them as a submodule.

This file describes the setup; update it in the same PR that changes the setup.

## Layout

| Path | Contents |
| --- | --- |
| `index.html` | The design book: one self-contained page, opened directly in a browser |
| `assets/icon/` | App icon sources (`EestiIlm.icon`) and rendered variants |
| `assets/symbols/` | Weather symbol renders in light and dark |
| `assets/website/` | Website section files: Nunito ExtraBold (with its OFL licence) and App Store badges |
| `assets/*.png` | "Don't" examples for the icon section |
| `.github/workflows/deploy.yml` | Publishes the design book to `https://eestiilm.app/design/` |

## Deploy

Every push to `master` runs `.github/workflows/deploy.yml`, which publishes the design book to [eestiilm.app/design/](https://eestiilm.app/design/) on the same Hostinger host as the website.

- Only `index.html` and `assets/` are published. Repo docs and hidden files are never uploaded.
- It uses `rsync --delete` over SSH into `$SSH_TARGET_DIR/design/`, so it only ever deletes files inside `design/`. The website's own deploy excludes `design/` from its `--delete`.
- It needs the same six GitHub Actions secrets as `Website-eestiilm`: `SSH_PRIVATE_KEY`, `SSH_KNOWN_HOSTS`, `SSH_HOST`, `SSH_PORT`, `SSH_USER` and `SSH_TARGET_DIR` (the website's web root, without `design/`).
- Keep the actions SHA-pinned and in step with `Website-eestiilm/.github/workflows/deploy.yml`.
- The page is meant to be found by search engines: keep its `<meta name="description">` and `<link rel="canonical" href="https://eestiilm.app/design/">`, and don't add `noindex`.
- Asset paths in `index.html` stay relative (`assets/...`), so the page works both opened locally and under `/design/`.

## Editing rules

- Keep `index.html` a single self-contained HTML file with inline CSS and JavaScript. No build step.
- No third-party dependencies, CDNs or remote fonts without the owner's approval.
- Keep existing section anchors stable (`#position`, `#icon`, `#palette`, `#type`, `#symbols`, `#website`, `#next`): other repos link to them, for example `index.html#website`.
- Keep changes scoped to the ticket. No drive-by refactoring.
- Never commit secrets or personal data.
- Never mention the owner's Apple Developer account, membership or its status.

## Ticket workflow

- Tickets are in Linear, team EES, project "Design Book", reached through the Orca CLI (`orca linear ... --workspace <id>`).
- Same Orca workflow and Linear conventions as the app repo ([Linear Conventions](https://linear.app/eestiilm/document/linear-conventions-3ead849b1742)): the coordinator stays on `master` and starts one worker per ticket in its own Orca worktree; move the ticket to `In Progress` and assign `telbin-bot` when a worker starts.

## Git workflow

- One branch per `EES` ticket, named with the ticket's git branch name.
- Commit, push, open PRs and comment on GitHub as `telbin-bot`. Never approve or directly merge PRs.
- Open PRs against `master` ready for review (no `--draft`). `.github/CODEOWNERS` requests `@Shiaulis`. Fix CI failures and review findings with follow-up commits.
- Enabling squash auto-merge (`gh pr merge --auto --squash`) is allowed only before `@Shiaulis` approves; never run `gh pr merge` on an already-approved PR.
- Never push to `master`. Never create or push tags.
