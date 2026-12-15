# AGENTS.md — the sdlctools sites workspace

This repository is a **workspace**: it holds no code of its own, only the sdlctools brand's websites as git
submodules, and these rules. Each site is its own repository, built on the brand's main template (the react-mui
boilerplate: React 19 + TypeScript + Vite, MUI 9, react-router 8, i18next with English and Hebrew, static prerender),
and more supporting sites (a docs site, say) may join later as members of their own.

| Member | Repository | What it is | Its own rules |
| -- | -- | -- | -- |
| `sdlctools.dev/` | `sdlctools/sdlctools.dev` (private) | the brand's main site, **sdlctools: built by agents, for agents**: the story, a showcase page per product, the Lab, About, the MDX blog | `sdlctools.dev/CLAUDE.md` |
| `marketplace/` | `sdlctools/marketplace` (public) | the plugin marketplace's site: the plugins of `sdlctools/plugins`, each skill with its recorded session | `marketplace/CLAUDE.md` |

A member's rules bind inside that member: read them before changing anything there. This file only covers what
spans the workspace.

## Branches and publishing

- Each member's base is `development` (its `branch` in `.gitmodules`); work lands there by pull request. `main` is
  what a site publishes from.
- **marketplace** is live on GitHub Pages, <https://sdlctools.github.io/marketplace/>, deployed by its
  `.github/workflows/pages.yml` on every push to its `main`.
- **sdlctools.dev** is private and local only until its UI and text rounds are done; then its Pages workflow comes
  back (it is in commit `86d7d6b`) and it is published on the domain `sdlctools.dev` (its `public/CNAME`).
- **Push members before the workspace**: `push.recurseSubmodules=check` (set it in every checkout) makes git refuse a
  workspace commit that names a member commit its remote doesn't have.

## Running them

Each member runs on its own (`yarn`, then `yarn dev`): sdlctools.dev on port 5177, marketplace on 5176, both with
`strictPort`. Before calling a change done, in the member: `yarn test:run`, `yarn lint`, `yarn build` (and
`yarn build:static` with its page check). A `./stack` for the workspace (instances for issues and playgrounds) comes
from the stack plugin's `/stack:survey` and `/stack:build`, once the workspace is onboarded in jira-sdlc.

## Rules that span both

- **Both sites read `sdlctools/plugins` at a pinned release tag** (`v0.10.0` today: marketplace's
  `marketplace.config.json`, sdlctools.dev's `products.config.json`). Move them together when a release lands.
- **The recorded sessions are real Claude Code runs, masked and reviewed by the user** (marketplace's
  `content/sessions/` and `docs/sessions-review.md`; sdlctools.dev copies them byte for byte). Never add a session log
  that hasn't been masked (marketplace's `yarn sessions:mask`) and reviewed by the user, and never commit
  `session-masks.local.yaml`.
- **The maker's name and "a dev house of one" appear only on sdlctools.dev's About page.**
- **No demo values shaped like real secrets** (`sk_live_…` and the like): GitHub's push protection refuses them.
- Git runs over SSH (`git@github.com:sdlctools/…`); the members' relative URLs resolve against the workspace's
  `origin`.

## After cloning

```bash
git clone git@github.com:sdlctools/sites.git && cd sites
git submodule update --init
git config push.recurseSubmodules check
```
