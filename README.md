# Eesti Ilm Design Book

The design book is the shared source of truth for the Eesti Ilm design language: colours, type, weather symbols, the app icon and the look of the website. Two projects use it:

- the iOS app, [Shiaulis/Eesti-Ilm](https://github.com/Shiaulis/Eesti-Ilm)
- the website, [Shiaulis/Website-eestiilm](https://github.com/Shiaulis/Website-eestiilm)

## Viewing

Open `index.html` in a browser. There is no build step and nothing to install.

The published copy is at [eestiilm.app/design/](https://eestiilm.app/design/).

## Deploy

Every push to `master` publishes `index.html` and `assets/` to `eestiilm.app/design/` through `.github/workflows/deploy.yml` (`rsync` over SSH). The workflow uses the same six `SSH_*` GitHub Actions secrets as the website repo: `SSH_PRIVATE_KEY`, `SSH_KNOWN_HOSTS`, `SSH_HOST`, `SSH_PORT`, `SSH_USER` and `SSH_TARGET_DIR`.

## Making a design change

A design change starts here. Once it is merged, it becomes follow-up tickets in each project that needs it. Each project keeps its own copies of the assets it uses, so nothing is shared through submodules or links to this repo's files.
