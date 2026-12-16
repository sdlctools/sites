# The sdlctools sites workspace's stack

Pattern: `submodule-workspace` of `vite-spa`, plus a `yarn sync` per site (the released facts into `src/generated`)
and a copied `.cache` per site.
Written by /stack:build on 2026-12-15 from `stack.d/STACK.md` at 4ad7a8e; the human's answers: run the trial now
(assumed: no answer came, the recommendation was taken). Changed by /stack:build on 2026-12-16 from `stack.d/STACK.md`
at 781628f (stack contract 4: the members from `stack.conf`, api.github.com and `GITHUB_TOKEN`); the human's answers:
run the trial now.

| File | What it holds |
| -- | -- |
| `../stack` | the verbs, each a list of named steps; the main checkout and instance N side by side; the sites (one per member) and update's hooks |
| `resources.conf` | the host resources: the name prefix, the four instance ranges, the port block, the main checkout's two ports |
| `stack.conf` | the survey's machine-read values: `MEMBERS=sdlctools.dev marketplace`, the branches (`development`, `main`) and the release's bump and members |
| `STACK.md` | the survey's document, for people: why each value is what it is |
| `lib.sh` | generic helpers, the stack plugin's: `step`, `read_conf`, the ranges' check, the owner record, `--instance auto`'s numbers, services by PID file, ports, HTTP waits |
| `main.sh` | generic, the stack plugin's: the members (`stack.conf`'s `MEMBERS`, which "Check the members" reads too) and the main checkout's verbs, `clone`, `discard` and `update`; `./stack` supplies update's hooks |

## Services

One Vite dev server per member, started in `stack.conf`'s `MEMBERS` order. Each runs its `predev` (`yarn sync`) before
Vite; the stack runs the sync first as its own step, so a failed sync names itself.

| Service | Runs (in the member) | Main checkout | Instance N | Ready when |
| -- | -- | -- | -- | -- |
| sdlctools.dev | `yarn dev --host 127.0.0.1 --port <port> --strictPort` | 5177 (`MAIN_SDLCTOOLS_DEV_PORT`) | `PORT_BASE + (N - 1) × 2` | `GET /` → 200 |
| marketplace | `yarn dev --host 127.0.0.1 --port <port> --strictPort` | 5176 (`MAIN_MARKETPLACE_PORT`) | `PORT_BASE + (N - 1) × 2 + 1` | `GET /` → 200 |

With `PORT_BASE=23200`: instance 16 (the first issue) is on 23230 and 23231, a playground at 8 on 23214 and 23215.
Not run by the stack: the MDX editor (`yarn mdx-editor`, by hand, in place of the main checkout's sdlctools.dev dev
server, after `./stack stop`) and `vite preview`.

`update` restarts a site that runs from the main checkout when its pull changes what the dev server read once at
start: `package.json` or `yarn.lock` (then `yarn install --frozen-lockfile` first), or the sync's inputs
(`products.config.json`, `marketplace.config.json`, `scripts/`, `content/`). A dev server is never busy; there is no
data to migrate.

## What an instance shares and what it gets

| Asset | Shared or isolated | Why | How |
| -- | -- | -- | -- |
| ports | isolated | two dev servers can't bind one port | the instance's block: offset 0 sdlctools.dev, offset 1 marketplace, passed as `--port` with `--strictPort` |
| `node_modules` (each member) | isolated | a branch that changes `yarn.lock` must not change another checkout's (the user's decision) | `yarn install --frozen-lockfile` in the member, again when `yarn.lock` is newer than the last install |
| `.cache/` (each member) | copied | saves the download (a tag's tarball never changes) | a plain copy (`cp -a`, never hard links: the sync rewrites its files in place) from the main checkout's member, once, when it has one; else the sync downloads its own |
| `src/generated/` (each member) | isolated | generated from the branch's own `content/` and config | the instance's own `yarn sync` |
| `dist/`, `dist-ssr/` | isolated | the branch's build | the checkout's own `yarn build` |
| `sdlctools/plugins` at the pinned tag, npm, PyPI | shared, read only | released, public | unchanged config |
| `MARKETPLACE_DIR` | shared, read only, only when set | the sync only reads it | the caller's environment |
| browser storage | isolated in practice | each port is its own origin | nothing to do |

## Seed data

none: the sites own no data.

## Ignored files the app needs

| Path (in the main checkout) | Secret? | How the instance gets it | Per-instance keys rewritten |
| -- | -- | -- | -- |
| `sdlctools.dev/.env.local` (`SITE_*`, the legal pages; absent today) | no (build switches) | copied once, `0600`, when the main checkout has it | none |
| `marketplace/session-masks.local.yaml` (what `yarn sessions:mask` masks; absent today) | yes (private values) | copied once, `0600`, when the main checkout has it (the user's decision: a worktree masks what main masks) | none |

Neither is required: absent in the main checkout, absent in the instance. `.jst/jira-sdlc-tools.local.env` is the
host's, never read or copied.

## Shared services that must already run

none. The main checkout's PID files and logs are in `.stack/` (git-ignored); an instance's are in its home
(`STACK_INSTANCE_HOME`, else `~/.local/state/sites/iN`), and `teardown` removes all of it but the logs, and frees N.

## Host prerequisites

Each row is a check in the step "Check the host" (in `bootstrap` and `start`).

| What | Check |
| -- | -- |
| Node 24 and Yarn 1.22 through fnm (`NODE_BIN` overrides the path) | `$NODE_BIN/node` and `$NODE_BIN/yarn` are executable; Node's major version is 24 or later |
| curl, `ss` (iproute2), `setsid` (util-linux), `tar`, git | `command -v` each |

Not checked: outbound HTTPS to codeload.github.com, api.github.com, registry.npmjs.org and pypi.org, needed when a
site's `.cache` is cold or an answer in it is older than a day (the step "Sync <site>" fails without it).
sdlctools.dev's sync asks GitHub's API for each product repo and its latest release: anonymous calls share 60 an hour
per address, and a refused one (the allowance spent) fails the step "Sync sdlctools.dev". `GITHUB_TOKEN` (optional)
raises it: the stack passes the caller's environment through to the sync and the dev servers, never writes the token
to a file and never prints it; the sync sends it to api.github.com only. A `.cache` copied from the main checkout
keeps a cold instance from spending the allowance. The step "Check the members" fails when `stack.d/stack.conf` isn't
the contract's, or a member isn't checked out in the checkout.

## Trial notes

The main checkout's members have never been installed or synced (no `.cache` to copy), so the trial's instance
downloads the plugins tarball and the registry answers itself: it needs the network.
