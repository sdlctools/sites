# Stack: sites

Written by /stack:survey on 2026-12-16 from development at 3da58fe.

## What it is

The sdlctools brand's websites as one workspace. The root holds no code, only rules (`AGENTS.md`), the stack and the
release workflows, and two git submodules, each its own repository: `sdlctools.dev` (the brand's main site) and
`marketplace` (the plugin marketplace's site). Both are front-end-only Vite apps (React 19 + TypeScript, MUI 9,
react-router 8, i18next, static prerender) with no backend and no database. Before it starts, each runs `yarn sync`: it
reads released facts from the network (the `sdlctools/plugins` tarball at a pinned tag, and for sdlctools.dev also npm,
PyPI and GitHub's API), caches them in its `.cache/` and writes `src/generated/`. The two sites don't talk to each
other at runtime. Their links point at the production URLs.

## Project type

The layout is `submodules`. `.gitmodules` has two submodules, `sdlctools.dev` (private repo) and `marketplace` (public
repo), both on branch `development`, and the work changes both (`AGENTS.md`, the jira-sdlc team config's
`JST_MEMBERS=sdlctools.dev marketplace`, the members' own commits landing through the workspace). So both are members,
in `stack.d/stack.conf`'s `MEMBERS`, sdlctools.dev first. The order is the start order only: the two sites don't depend
on each other. There is no other submodule, so none is left out.

The run pattern is `submodule-workspace` of `vite-spa`: each member is one Vite dev server with no backend of its own,
so an instance is two dev servers, one per member.

## Branches

The workspace's features merge into `development` (its base), and `main` is what it releases (its production branch),
as `stack.d/stack.conf` records. The evidence agrees everywhere, so nothing was asked: the release workflows
(`cut-release.yml`, `release.yml` and `release-all.yml` cut from `development` and open the release PR into `main`), the
jira-sdlc team config (`.jst/jira-sdlc-tools.env`: `DEFAULT_BASE_BRANCH=development`, `PRODUCTION_BRANCH=main`), and
origin, which has both branches with `main` its default. Each member's base is `development` too (its `branch` in
`.gitmodules`), but a member's branches are recorded in its own `stack.d/stack.conf`, not here, and neither member has
one yet.

Hotfixes: `hotfix/<name>` is cut from `main` and its pull request goes into `main`. The merge is a patch release
(`release.yml` tags it), merged back into `development`.

## Components

| Component | What it does | Runs as | Listens on (main) | Ready when |
| -- | -- | -- | -- | -- |
| sdlctools.dev web | the brand's site, dev server | `yarn dev` in `sdlctools.dev/` (its `predev` runs `yarn sync` first, and a failed sync stops it) | :5177 (`vite.config.ts`, `strictPort`) | `GET /` → 200 |
| marketplace web | the marketplace's site, dev server | `yarn dev` in `marketplace/` (its `predev` runs `yarn sync` first) | :5176 (`vite.config.ts`, `strictPort`) | `GET /` → 200 |
| sdlctools.dev MDX editor | the same dev server with the Blog's editor on (`--mode mdx-editor`, the tracked `.env.mdx-editor`), which writes into the checkout's own `src/views/blog/articles/` | `yarn mdx-editor`, by hand, in place of `yarn dev` | :5177, the same port | not run by the stack |
| `vite preview` | serves a built `dist/`, by hand | `yarn preview` | :4173, Vite's default, not strict | not run by the stack |

An instance's dev server takes its port on the command line: `yarn dev --host 127.0.0.1 --port <P> --strictPort`
(Vite's flag wins over the config, and a taken port fails instead of drifting).

## Resources in two places

| Resource | Main checkout | Another checkout (instance N) | Why |
| -- | -- | -- | -- |
| Ports | sdlctools.dev :5177, marketplace :5176 (both `strictPort`) | **own copy**: the instance's block, offset 0 sdlctools.dev, offset 1 marketplace, passed as `--port` | two dev servers can't share a port |
| `node_modules` (each member) | installed by hand with `yarn` (not installed today) | **own copy**: `yarn install --frozen-lockfile` in each member, again when `yarn.lock` is newer than the last install | the user's decision: a branch that changes `yarn.lock` must not change main's or another instance's dependencies |
| `.cache/` (each member: the plugins tarball unpacked, and for sdlctools.dev the npm, PyPI and GitHub answers, each kept a day) | written by `yarn sync` | **copied in** from main when present, as a plain copy and **not hard links** | saves the downloads (a tag's tarball never changes) and GitHub's anonymous allowance. The sync rewrites its answer files in place, so a hard link would write through to main's cache. |
| `src/generated/` (each member) | written by `yarn sync` (and `yarn sync:fixtures` for sdlctools.dev's tests) | **own copy**: written by the instance's own sync | generated from the checkout's own `content/` and config, so it differs per branch |
| `dist/`, `dist-ssr/` (each member) | build output | **own copy**: the checkout's own build | build output of the branch's code |
| `sdlctools.dev/.env.local` (`SITE_*` variables for the optional legal pages; absent today) | read by `vite.config.ts` if present | **copied in** when present, with no per-instance values | the same build switches as main. Without it there are no legal pages, as in main today. |
| `marketplace/session-masks.local.yaml` (the private values `yarn sessions:mask` masks; absent today) | used by `yarn sessions:mask` if present | **copied in** when present | the user's decision: a session masked in a worktree must mask everything it would mask in main. It stays git-ignored there (`*.local.yaml`). |
| `sdlctools/plugins` at the pinned tag (`v0.11.0`: `products.config.json`, `marketplace.config.json`) | the public tarball from codeload.github.com, no credentials | **shared**, read only | a released tag, the same for every copy |
| npm registry, PyPI JSON API (sdlctools.dev's sync) | read over the network | **shared**, read only | public, read only |
| GitHub's API (sdlctools.dev's sync: each product repo's latest release and the repo itself) | read over the network, anonymous unless `GITHUB_TOKEN` is set | **shared**, read only, with `GITHUB_TOKEN` taken from the caller's environment when set, never written to a file | public, read only. Anonymous calls share one allowance per address (60 an hour), so a copied `.cache/` or a token keeps several cold instances from spending it. The sync sends the token to api.github.com only. |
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
  gh["GitHub tarball, sdlctools/plugins v0.11.0"]
  reg["npm, PyPI and GitHub API"]
  m_cache --> gh
  m_cache --> reg
  i_cache --> gh
  i_cache --> reg
```

## Instances and ports

| Decision | Value | Why |
| -- | -- | -- |
| Issues' worktrees | `16-31` | the default: sixteen at once (unchanged from `resources.conf`) |
| Playgrounds | `8-15` | the default |
| Jobs | `4-7` | the default |
| Trials | `2-3` | the default |
| Long-running services | 2: sdlctools.dev web, marketplace web | the user's decision: every instance runs both sites' dev servers |
| Ports per instance | 2 | 2 is already a power of two. A service added later (a docs site joining the workspace, say) means the next survey and build recompute `resources.conf`. |

## What the stack needs from the host

- **Ports**: offset 0 is sdlctools.dev's dev server and offset 1 is marketplace's, each passed as `--port <P>` with
  `--strictPort`. `stack.d/resources.conf` has `PORT_BASE=23200`, `PORT_COUNT=64`, `PORTS_PER_INSTANCE=2`
  (23200-23263), clear of 5173 and 5174 (other apps on this machine, per both `vite.config.ts` files) and of 5176 and
  5177 (the main checkout's, `MAIN_MARKETPLACE_PORT` and `MAIN_SDLCTOOLS_DEV_PORT`). `NAME_PREFIX=sites`.
- **Test and check servers**: none. Vitest runs on jsdom with no listener, the prerender imports the SSR bundle
  directly, and the dist checks read files. `vite preview` (:4173, by hand) is not part of an instance.
- **No subnet, no Docker, no names made**: no containers, networks, volumes or compose projects. An instance's only
  footprint outside its checkout is its home, `~/.local/state/sites/iN` (PID files, logs, its owner file).
- **Prerequisites**: Node 24 (the sync scripts are TypeScript run by Node directly) and Yarn classic 1.22 (never npm),
  both through fnm (`NODE_BIN` overrides the path), `tar` (the sync unpacks the tarball), curl, `ss`, `setsid`, git
  with submodules, and outbound HTTPS to codeload.github.com, api.github.com, registry.npmjs.org and pypi.org when a
  cache is cold or an answer is older than a day.
- **`GITHUB_TOKEN`** (optional): read from the environment by sdlctools.dev's sync, for GitHub's API only. The stack
  passes the caller's environment through and stores no token.
- **Shared services the main checkout must keep running**: none.
- **Members in a worktree**: both members are checked out on the issue's branch. Members are pushed before the
  workspace (`push.recurseSubmodules=check`, `AGENTS.md`).
- **Start order**: independent. sdlctools.dev, then marketplace, the order of `MEMBERS`.

## What can be checked with nothing running

In each member, with its `node_modules` installed:

- `yarn lint` (oxlint): needs nothing else.
- `yarn test:run` (also `test:unit`, `test:ui`, `test:coverage`): no services. In **sdlctools.dev** the `pretest*`
  scripts run `yarn sync:fixtures`, so they never touch the network. In **marketplace** the `pretest*` scripts run the
  real `yarn sync`, so they need the plugins tarball: a copied-in `.cache/` or network access.
- `yarn build` and `yarn build:static`, then `yarn check:static-build` (and in sdlctools.dev `yarn check:blog-build`):
  no services. The `prebuild` sync needs the network or a warm `.cache/`, and for sdlctools.dev also npm, PyPI and
  GitHub answers less than a day old.

None of the checks needs the instance's dev servers.

## Changes to the existing stack

The workspace has a contract-3 `./stack` (built 2026-12-15 from the last survey), and no per-checkout hook (no
`.jst/bootstrap.sh`). This survey moves it to contract 4 (`stack-survey.sh move`: its marker, `stack.d/main.sh` and the
release files, the plugin's).

| Today | Decided | Why |
| -- | -- | -- |
| the members come from `stack.d/STACK.md`'s `Members:` line (`./stack`'s header and `stack.d/README.md` say so) | from `stack.d/stack.conf`'s `MEMBERS` | stack contract 4: the document holds no line for a script |
| `stack.d/lib.sh`'s `members()` reads that `Members:` line, and the move left `lib.sh` as it was: only the moved `stack.d/main.sh` reads `stack.conf`, and only for `clone`, `discard` and `update`. With the line gone, `start`, `stop`, `status` and `bootstrap` refuse at "Check the members" | `lib.sh`'s `members()` reads `stack.d/stack.conf`'s `MEMBERS`, as `main.sh`'s does | the members have one record. Until `/stack:build` makes this change, the instance verbs don't run: deliver this survey and build right after |
| the release workflows name their branches in `env:` (`RELEASE_BASE_BRANCH`, `RELEASE_PRODUCTION_BRANCH`) | read from `stack.d/stack.conf`'s `BASE_BRANCH` and `PRODUCTION_BRANCH` (`release.sh branches`) | one record of the branch model |
| the release's bump and members are the document's `Release bump:` and `Release members:` lines | `stack.d/stack.conf`'s `RELEASE_BUMP` and `RELEASE_MEMBERS` | stack contract 4 |
| `stack.d/README.md`'s *Host prerequisites* lists codeload.github.com, registry.npmjs.org and pypi.org as unchecked outbound needs | adds api.github.com, and says that `GITHUB_TOKEN` passes through from the caller's environment | sdlctools.dev's sync now asks GitHub's API (its commit `eeac791`), and a refused call (an exhausted anonymous allowance) fails the step "Sync sdlctools.dev" |

## Before the build

none

## Open questions

none

## Notes

- **The main checkout is behind origin**: its local `development` is at `67407ce`, five commits behind
  `origin/development` (`3da58fe`, the release 0.1.0 merges), and its members are on the commits `67407ce` records
  (marketplace `d813c18`, sdlctools.dev `7f48c78`), not the base's (marketplace `7620ea2`, sdlctools.dev `13cb562`).
  `git submodule status` shows no `+` only because both are behind together. The survey read the members at the base's
  commits (`git show <sha>:<file>`). `git pull` and `git submodule update` in the main checkout (or `./stack update`)
  catch it up.
- **The main checkout's members have never been installed or synced**: no `node_modules`, `.cache/` or
  `src/generated/` in either. Run `yarn` (and `yarn dev` once, which syncs) in each before using the main checkout.
  Until then an instance has no `.cache/` to copy, downloads its own, and spends GitHub's anonymous allowance unless
  `GITHUB_TOKEN` is set.
- **Each member records its own branches** in its own `stack.d/stack.conf` (`development` and `main`, written by
  `/stack:release` on 2026-12-16 with a short `stack.d/STACK.md`). Release all reads them at the commit the workspace
  pins, and refuses a member whose pinned commit records none.
- `AGENTS.md` says sdlctools.dev's Pages workflow "comes back" later, but sdlctools.dev already has
  `.github/workflows/pages.yml` again (its commit `eeac791`), deploying on every push to its `main`.
- `sdlctools.dev/CLAUDE.md` names the sibling site at `~/projects/sdlctools/sdlctools-marketplace`. In this workspace
  it is `marketplace/`.
- The two sites pin the same `sdlctools/plugins` tag (`v0.11.0`) in separate files. `AGENTS.md` says to move them
  together.
- The survey's worktrees folder came from `STACK_WORKTREES_DIR` (`/home/lalala/projects/sdlctools/sdlctools-web-worktrees`),
  not the default `<main checkout>-worktrees` (`sites-worktrees`).

## Release

`/stack:release` decided these on 2026-12-15, and the workspace released v0.1.0 with them. The default bump is `minor`,
what a Release all run takes when it names none (the user's decision). Release all releases both members,
`sdlctools.dev` then `marketplace`, each by its own cut (the user's decision; the two don't depend on each other, so
the order is only `MEMBERS`'s). Both values are `stack.d/stack.conf`'s `RELEASE_BUMP` and `RELEASE_MEMBERS`. The
credential is `RELEASE_MEMBERS_TOKEN`: releasing a member pushes its release branch and opens and merges its PR in
another repo, which the built-in token can't, and the release PR's checks run only with the secret (the user's
decision). Each member's own `release.yml` tags the release it merges, and its branches are its own
`stack.d/stack.conf`'s, never this one's.

## Changes

- 2026-12-15 /stack:survey: written.
- 2026-12-15 /stack:release: written (bump minor, members sdlctools.dev and marketplace, `RELEASE_MEMBERS_TOKEN`).
- 2026-12-16 /stack:survey: re-surveyed at 3da58fe, moved to stack contract 4. The members, the branches
  (`development` and `main`, from the release workflows, the jira-sdlc config and origin) and the release's values move
  into `stack.d/stack.conf`. The plugins tag is `v0.11.0`. sdlctools.dev's sync now also reads GitHub's API, with an
  optional `GITHUB_TOKEN`.
- 2026-12-16 /stack:release: the root's workflows were current; each member gets the contract-4 release pair (its
  branches read from `stack.d/stack.conf`) and its own `stack.d/stack.conf` and short `stack.d/STACK.md`. The decisions
  are unchanged.
