# Eesti Ilm Design Book

The design book is the shared source of truth for the Eesti Ilm design language: colours, type, weather symbols, the app icon and the look of the website. Two projects use it:

- the iOS app, [Shiaulis/Eesti-Ilm](https://github.com/Shiaulis/Eesti-Ilm)
- the website, [Shiaulis/Website-eestiilm](https://github.com/Shiaulis/Website-eestiilm)

## Viewing

Open `index.html` in a browser. There is no build step and nothing to install.

The published copy is at [eestiilm.app/design/](https://eestiilm.app/design/).

## Deploy

This repo has no deploy workflow and needs no deploy secrets. The website repo, [Shiaulis/Website-eestiilm](https://github.com/Shiaulis/Website-eestiilm), publishes the design book: its deploy workflow pulls `index.html` and `assets/` from this repo's `master` branch into `dist/design/`. The website deploys only when started by hand (Actions > Deploy to Hostinger > Run workflow), so a change pushed here goes live on the next website deploy.

## Making a design change

A design change starts here. Once it is pushed, it becomes follow-up tickets in each project that needs it. Each project keeps its own copies of the assets it uses, so nothing is shared through submodules or links to this repo's files.

## Related

- [Eesti Ilm app](https://github.com/Shiaulis/Eesti-Ilm)
- [eestiilm.app](https://eestiilm.app) ([Website-eestiilm](https://github.com/Shiaulis/Website-eestiilm)), which publishes this book

Made by [telbin.dev](https://telbin.dev). Shared rules for all telbin.dev projects (git workflow, agent setup, web stack) live in [telbin-home](https://github.com/Shiaulis/telbin-home), a private repo.
