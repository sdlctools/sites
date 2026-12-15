# Stack: sites

Written by /stack:survey on 2026-12-15 from development at 13782c2.

## What it is

The sdlctools brand's websites as one workspace. The root holds no code, only rules (`AGENTS.md`) and two git submodules,
each its own repository: `sdlctools.dev` (the brand's main site) and `marketplace` (the plugin marketplace's site).
Both are front-end-only Vite apps (React 19 + TypeScript, MUI 9, react-router 8, i18next, static prerender) with no
backend and no database. Before it starts, each runs `yarn sync`: it reads released facts from the network (the
`sdlctools/plugins` tarball at a pinned tag, and npm and PyPI for sdlctools.dev), caches them in its `.cache/` and
writes `src/generated/`. The two sites don't talk to each other at runtime. Their links point at the production URLs.

## Project type

| | Value | Evidence |
| -- | -- | -- |
| Repo layout | `submodules` | `.gitmodules`: `sdlctools.dev` (the main site, private repo) and `marketplace` (the marketplace site, public repo), both on branch `development`. Work happens in both (`AGENTS.md`, the jira-sdlc team config's `JST_MEMBERS=sdlctools.dev marketplace`). No other submodule. |
| Run pattern | `submodule-workspace` of `vite-spa` | each member is one Vite dev server with no backend of its own, and an instance is two dev servers, one per member |

Members: sdlctools.dev marketplace

## Components

| Component | What it does | Runs as | Listens on (main) | Ready when |
| -- | -- | -- | -- | -- |
| sdlctools.dev web | the brand's site, dev server | `yarn dev` in `sdlctools.dev/` (its `predev` runs `yarn sync` first, and a failed sync stops it) | :5177 (`vite.config.ts`, `strictPort`) | `GET /` → 200 |
| marketplace web | the marketplace's site, dev server | `yarn dev` in `marketplace/` (its `predev` runs `yarn sync` first) | :5176 (`vite.config.ts`, `strictPort`) | `GET /` → 200 |
| sdlctools.dev MDX editor | the same dev server with the Blog's editor on, which writes into the checkout's own `src/views/blog/articles/` | `yarn mdx-editor`, by hand, in place of `yarn dev` | :5177, the same port | not run by the stack |
| `vite preview` | serves a built `dist/`, by hand | `yarn preview` | :4173, Vite's default, not strict | not run by the stack |

An instance's dev server takes its port on the command line: `yarn dev --port <P>` (Vite's flag wins over the
config, and `strictPort` stays on, so a taken port fails instead of drifting).

## Resources in two places

| Resource | Main checkout | Another checkout (instance N) | Why |
| -- | -- | -- | -- |
| Ports | sdlctools.dev :5177, marketplace :5176 (both `strictPort`) | **own copy**: the instance's block, offset 0 sdlctools.dev, offset 1 marketplace, passed as `--port` | two dev servers can't share a port |
| `node_modules` (each member) | installed by hand with `yarn` (not installed today) | **own copy**: `yarn install --frozen-lockfile` in each member | the user's decision: a branch that changes `yarn.lock` must not change main's or another instance's dependencies (both `vite.config.ts` files would also accept a symlink, but that isn't used) |
| `.cache/` (each member: the plugins tarball unpacked, and for sdlctools.dev npm and PyPI answers kept a day) | written by `yarn sync` | **copied in** from main when present, as a plain copy and **not hard links** | saves the download (a tag's tarball never changes). The sync rewrites its registry files in place with `writeFileSync`, so a hard link would write through to main's cache. |
| `src/generated/` (each member) | written by `yarn sync` (and `yarn sync:fixtures` for sdlctools.dev's tests) | **own copy**: written by the instance's own sync | generated from the checkout's own `content/` and config, so it differs per branch |
| `dist/`, `dist-ssr/` (each member) | build output | **own copy**: the checkout's own build | build output of the branch's code |
| `sdlctools.dev/.env.local` (`SITE_*` variables for the optional legal pages; absent today) | read by `vite.config.ts` if present | **copied in** when present, with no per-instance values | the same build switches as main. Without it there are no legal pages, as in main today. |
| `marketplace/session-masks.local.yaml` (the private values `yarn sessions:mask` masks; absent today) | used by `yarn sessions:mask` if present | **copied in** when present | the user's decision: a session masked in a worktree must mask everything it would mask in main. It stays git-ignored there (`*.local.yaml`). |
| `sdlctools/plugins` at the pinned tag (`v0.10.0`: `products.config.json`, `marketplace.config.json`) | the public tarball from codeload.github.com, no credentials | **shared**, read only | a released tag, the same for every copy |
| npm registry, PyPI JSON API (sdlctools.dev's sync) | read over the network | **shared**, read only | public, read only |
| `MARKETPLACE_DIR` (a local `sdlctools/plugins` checkout, only when the person sets it) | unset: the tarball is used | **shared**, read only, and only when set in the instance's environment | the sync only reads it |
| Content the MDX editor writes (`src/views/blog/articles/`) | the main checkout's files | **own copy**: the worktree's own tracked files | code under change, on its own branch |
| `.jst/jira-sdlc-tools.local.env` (workspace root) | the host's (jira-sdlc's) local settings | **absent** for the stack: neither read nor copied | jira-sdlc's file, not the sites' |

## Diagram

```mermaid
flowchart LR
  subgraph main["Main checkout"]
    m_dev["sdlctools.dev :5177"]
    m_mkt["marketplace :5176"]
    m_cache[("each member's .cache")]
    m_dev --> m_cache
    m_mkt --> m_cache
  end
  subgraph inst["Another checkout (instance N)"]
    i_dev["sdlctools.dev, port offset 0"]
    i_mkt["marketplace, port offset 1"]
    i_cache[("own .cache, copied from main")]
    i_dev --> i_cache
    i_mkt --> i_cache
  end
  gh["GitHub tarball, sdlctools/plugins v0.10.0"]
  reg["npm and PyPI registries"]
  m_cache --> gh
  m_cache --> reg
  i_cache --> gh
  i_cache --> reg
```

## Instances and ports

| Decision | Value | Why |
| -- | -- | -- |
| Issues' worktrees | `16-31` | the default: sixteen at once |
| Playgrounds | `8-15` | the default |
| Jobs | `4-7` | the default |
| Trials | `2-3` | the default |
| Long-running services | 2: sdlctools.dev web, marketplace web | the user's decision: every instance runs both sites' dev servers |
| Ports per instance | 2 | 2 is already a power of two. A service added later (a docs site joining the workspace, say) means the next survey and build recompute `resources.conf`. |

## What the stack needs from the host

- **Ports**: offset 0 is sdlctools.dev's dev server and offset 1 is marketplace's, each passed as `yarn dev --port <P>`.
  The instance blocks must avoid 5173 and 5174 (other apps on this machine, per both `vite.config.ts` files), and 5176
  and 5177 (the main checkout's). Vite's `strictPort` makes a collision fail at start instead of moving.
- **Test and check servers**: none. Vitest runs on jsdom with no listener, the prerender imports the SSR bundle
  directly, and the dist checks read files. `vite preview` (:4173, by hand) is not part of an instance.
- **No subnet, no Docker, no names made**: no containers, networks, volumes or compose projects.
- **Prerequisites**: Node 24 (the sync scripts are TypeScript run by Node directly; v24.22.2 here), Yarn classic 1.22
  (never npm; 1.22.22 here), `tar` (the sync unpacks the tarball), git with submodules, and outbound HTTPS to
  codeload.github.com, registry.npmjs.org and pypi.org when a cache is cold or a registry answer is older than a day.
- **Shared services the main checkout must keep running**: none.
- **Members in a worktree**: both members are checked out on the issue's branch. Each member's base is `development`.
  Members are pushed before the workspace (`push.recurseSubmodules=check`, `AGENTS.md`).
- **Start order**: independent. sdlctools.dev, then marketplace, matching the `Members:` line.
- No `stack.d/resources.conf` exists yet.

## What can be checked with nothing running

In each member, with its `node_modules` installed:

- `yarn lint` (oxlint): needs nothing else.
- `yarn test:run` (also `test:unit`, `test:ui`, `test:coverage`): no services. In **sdlctools.dev** the `pretest*`
  scripts run `yarn sync:fixtures`, so they never touch the network. In **marketplace** the `pretest*` scripts run the real
  `yarn sync`, so they need the plugins tarball: a copied-in `.cache/` or network access.
- `yarn build` and `yarn build:static`, then `yarn check:static-build` (and in sdlctools.dev `yarn check:blog-build`):
  no services. The `prebuild` sync needs the network or a warm `.cache/`, and for sdlctools.dev also npm and PyPI
  answers less than a day old.

None of the checks needs the instance's dev servers.

## Changes to the existing stack

none. The workspace has no `./stack`, no `stack.d/` and no per-checkout hook (no `.jst/bootstrap.sh`).

## Before the build

none

## Open questions

none

## Notes

- **The main checkout's members have never been installed or synced**: there is no `node_modules`, `.cache/` or
  `src/generated/` in either. Run `yarn` (and `yarn dev` once, which syncs) in each before using the main checkout.
  Until then an instance has no `.cache/` to copy and downloads its own.
- The survey's worktrees folder came from `STACK_WORKTREES_DIR` (`/home/lalala/projects/sdlctools/sdlctools-web-worktrees`),
  not the default `<main checkout>-worktrees` (`sites-worktrees`).
- `sdlctools.dev/README.md` → *Publishing* describes a `.github/workflows/pages.yml` that the repo doesn't have. It was
  removed while the site is private and local, and comes back from commit `86d7d6b` (`AGENTS.md`).
- `sdlctools.dev/CLAUDE.md` names the sibling site at `~/projects/sdlctools/sdlctools-marketplace`. In this workspace
  it is `marketplace/`.
- The two sites pin the same `sdlctools/plugins` tag (`v0.10.0`) in separate files. `AGENTS.md` says to move them
  together.
- Both members were on their recorded commits (`git submodule status`: no `+`), and their `development` branches
  matched origin when surveyed.

## Release

/stack:release's (JSW-143): the survey writes none, and keeps one it finds as it is.

| Decision | Value | Why |
| -- | -- | -- |
| Default bump | `minor` | release-all.yml's, when a run names none (the user's decision) |
| Members released with the workspace | `sdlctools.dev marketplace` | each one's own cut, by release-all.yml (the user's decision: both) |
| Credential | `RELEASE_MEMBERS_TOKEN` | releasing a member pushes its release branch and opens and merges its PR in another repo, which the built-in token can't, and the release PR's checks run only with the secret (the user's decision) |

Release bump: minor
Release members: sdlctools.dev marketplace

## Changes

- 2026-12-15 /stack:survey: written.
- 2026-12-15 /stack:release: written (bump minor, members sdlctools.dev and marketplace, `RELEASE_MEMBERS_TOKEN`).
