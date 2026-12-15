# Where the work stands, and what comes next

Handoff written 2026-12-15 (after a round of UI and product-catalogue fixes to sdlctools.dev in the playground
`playground/ui-fixes-vol-1`). Read `AGENTS.md` (above all *Working: test each change, commit each change*) and
`sdlctools.dev/CLAUDE.md` with `sdlctools.dev/.claude/rules/products.md` first, then this file.
To resume: "Read HANDOFF.md and continue."

## Where we stopped

The last change removed the "N products" count over each section of `/products` (`0bdd4f1`). Every change of the
round is committed locally in its own commit; **nothing is pushed**. The full checks of sdlctools.dev pass (below). The
user is giving UI fixes one at a time: wait for the next one. Don't touch the blog post or the section wording (below).

## How we work (agreed with the user)

- After each change, only that change's tests; then a local commit, one per change. The whole suite at the end of the
  round, before any push. ("after each change run tests only for this change, not a whole suite, whole suite comes at
  the end" / "after each local change make a commit", 2026-12-15; written into `AGENTS.md` and both members'
  `CLAUDE.md`.) `yarn test:run <files>` or `yarn test:run --changed` — but `--changed` misses a content-file change
  (`content/products/*.yaml`): name the tests that read it (products, HomeMain, SiteLayout, routes, staticPages,
  `scripts/products/sync.test.ts`).
- Committing needs no asking; **pushing and opening PRs still do.**
- Browser checks with the Claude in Chrome extension, **never install Playwright** (user, 2026-12-15). Open a new tab,
  close it after; if you toggle light/dark, toggle it back (it is the user's stored choice).
- Product words come only from the product's README or release; never invent claims.
- Section (family) names and their one-line descriptions are placeholders: the user rewrites them all later
  ("Currently it doesn't matter", 2026-12-15). Don't touch or raise them.
- The blog post *Introducing sdlctools*: "Leave for now" (2026-12-15), though it is stale (see Open decisions).
- Never read `.jst/*.local.env` or `~/.config/jira-sdlc/profiles/` (member rule; broken once this session — don't).

## Git state

- Branch `playground/ui-fixes-vol-1` in the workspace and both members; no upstream yet in the members.
- Local only: sdlctools.dev 24 commits over `origin/development` (`37240da` … `0bdd4f1`); marketplace 1 (`d60e291`,
  the rules in its `CLAUDE.md`); workspace 1 (`0c26b49`, `AGENTS.md`'s *Working* section) plus this handoff.
- Uncommitted: the workspace's member pointers (`M marketplace`, `M sdlctools.dev`) — by the rules they are committed
  at the end of the round, after the full checks. No stash.
- To finish, **only when the user says so** (members before the workspace, `push.recurseSubmodules=check`):
  1. marketplace's own checks first (`yarn test:run`, `yarn lint`, `yarn build`; not run this round — only its
     `CLAUDE.md` changed).
  2. `git -C sdlctools.dev push -u origin playground/ui-fixes-vol-1`, same for `marketplace`; PRs into `development`.
  3. In the workspace: `git add sdlctools.dev marketplace && git commit` (the pointers), then push and PR.

## Checks (2026-12-15, sdlctools.dev, at `0bdd4f1`, by exit code)

`yarn test:run` 0 (200 files, 4764 tests) · `yarn lint` 0 · `yarn build` 0 · `yarn check:blog-build` 0 ·
`DEPLOY_TARGET=gh VITE_SITE_URL=https://sdlctools.dev yarn build:static` 0 (34 pages) · `yarn check:static-build` 0.
Not investigated: the blog check says "3 of 4 published bodies measured".

## Open decisions (waiting on the user)

1. The blog post *Introducing sdlctools* (EN + HE) is stale: its product list uses old sections and lacks cl10n, and
   its Lab paragraph says the products page shows sayit (that section is hidden). User: leave for now. When asked,
   draft for review, don't apply.
2. dream-cli's repository is **private**: its page links to it (a 404 for visitors) and it can't use
   `release.github`. Make it public, or drop the link? Not answered.
3. A sync warning when a product links a GitHub repo but names no `release.github` (opt-out per product)? Offered,
   not answered. Recommended, not yet agreed: yes — a forgotten source is silent now (2026-12-15).
4. A product with no release still shows "Released" in its hero (the marketplace). Show something else? Not answered.
5. "Coding assistants skills" was written in sentence case; the user typed "Coding Assistants Skills". Falls under the
   deferred wording (rule above).

## Done this round (sdlctools.dev unless named)

- Home: the hero's replayed session hidden (`SHOW_HERO_SESSION` in `src/views/home/HomeMain.tsx`).
- Sections now: Web platforms (`web`), JS/TS libraries (`javascript`), Python packages (`python`), Claude Code plugins
  (`plugins`), Coding assistants skills (`skills`); `PRODUCT_FAMILIES` in `src/data/types.ts`.
- New products: xstate-online-editor (JS/TS, GitHub release only), cl10n (Python; PyPI distribution
  `markdown-localization`, repo `sdlctools/cl10n`, install line overridden to `pip install markdown-localization[groq]`).
  Removed: sdlctools skills. jira-sdlc web app: in-development Lab card placed in Web platforms, linking the parent
  repo `sdlctools/jira-sdlc`. The Lab's own section (sayit) hidden (`SHOW_LAB` in `src/data/products.ts`).
- New content keys (`products.md` §2): `release.github: owner/name` (latest GitHub release, beside npm/PyPI or alone;
  not with `plugins`), `tags` (e.g. `claude`, `marketplace`), `install` (own install lines), a Lab card's `family`,
  Lab stage `in-development`.
- UI: `GithubReleaseFacts` (`src/views/products/ReleaseFacts.tsx`); `VersionBadge` (`npm | v0.1.6`, `PyPI | v0.3.6`)
  on cards and heroes; no count over sections on `/products`; a Lab card's English text fixed under Hebrew.
- Rules for working (`AGENTS.md`, both members' `CLAUDE.md`).

## To do, in order

1. Wait for the user's next UI fix; per change: its tests, `yarn sync` if content changed (the dev server reads
   `src/generated/products.ts`), a check in Chrome, a local commit.
2. At the round's end, when the user says so: the steps under *Git state* → *To finish*.

## User's own pending steps

- The first release of the jira-sdlc platform (`sdlctools/jira-sdlc`, "we are making first release", 2026-12-15).
  Then ask whether the web app becomes a product with `release.github: sdlctools/jira-sdlc`.
- Archive `sdlctools/markdown-localization` (the user will; nothing on the site links it).
- `sdlctools/jira-sdlc-web` and `sdlctools/jira-sdlc` have no LICENSE (public but not open-source without one).

## Environment and gotchas

- The playground is stack instance 8: sdlctools.dev on http://127.0.0.1:23214, marketplace on http://127.0.0.1:23215,
  started by `./stack clone`, still running. `./stack status --instance 8` (without `--instance` it reports main).
- A new product on npm/PyPI/GitHub needs its answer in `sdlctools.dev/scripts/products/fixtures/` (GitHub:
  `github/<owner>-<name>.release.json` and `.repo.json`, from `gh api … --jq` trimmed) and its id in the product list
  of `scripts/products/sync.test.ts`.
- GitHub's API is read without a token (60 calls an hour, cached a day): a private repo answers 404 and fails the sync.
- `src/generated/*.ts` must be regenerated (`yarn sync`, `yarn sync:fixtures`) after a type change, or `tsc` fails on
  them.
