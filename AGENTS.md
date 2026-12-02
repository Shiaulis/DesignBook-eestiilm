# AGENTS.md

## Overview

The design book for Eesti Ilm, an iOS weather app for Estonia. It is the shared source of truth for the design language (colours, type, weather symbols, app icon, website look) used by the app repo [Shiaulis/Eesti-Ilm](https://github.com/Shiaulis/Eesti-Ilm) and the website repo [Shiaulis/Website-eestiilm](https://github.com/Shiaulis/Website-eestiilm).

A design change starts here, then becomes follow-up tickets in each project. The projects keep their own copies of the assets they use; never add this repo to them as a submodule.

This file describes the setup; update it in the same commit that changes the setup.

## Layout

| Path | Contents |
| --- | --- |
| `index.html` | The design book: one self-contained page, opened directly in a browser |
| `assets/icon/` | App icon sources (`EestiIlm.icon`) and rendered variants |
| `assets/symbols/` | Weather symbol renders in light and dark |
| `assets/website/` | Website section files: Nunito ExtraBold (with its OFL licence) and App Store badges |
| `assets/*.png` | "Don't" examples for the icon section |

## Deploy

This repo has no deploy workflow and needs no deploy secrets. [eestiilm.app/design/](https://eestiilm.app/design/) is published by the deploy workflow in [Shiaulis/Website-eestiilm](https://github.com/Shiaulis/Website-eestiilm).

- That workflow pulls `index.html` and `assets/` from this repo's `master` branch into `dist/design/` and uploads them with the rest of the website.
- It runs on every push to `master` in `Website-eestiilm`, or manually through `workflow_dispatch`. A push here goes live on the next website deploy; run the website's deploy workflow by hand to publish it sooner.
- Only `index.html` and `assets/` are published. Repo docs and hidden files are never uploaded.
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

- One local branch per `EES` ticket, named with the ticket's git branch name, in its Orca worktree. It exists only because a worktree needs one: never push it to `origin` and never open a PR for it.
- Push straight to `master`, no PRs (owner decision, 2 December 2026). The worker lands its own ticket: rebase on `origin/master` (`git pull --rebase`), then `git push origin HEAD:master`. If the push is rejected, run `git pull --rebase` again and push again. Never force-push `master`; it keeps linear history.
- Put the ticket ID in the commit message body as `Refs EES-123` (not `Closes`: the coordinator moves the ticket to `Done`).
- Commit, push and comment on GitHub as `telbin-bot`.
- Never create or push tags.
