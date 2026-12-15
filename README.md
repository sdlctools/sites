# sdlctools sites

The sdlctools brand's websites, as one workspace: each site is its own repository, included here as a git submodule.

| Site | Repository | Where |
| -- | -- | -- |
| sdlctools.dev, the brand's main site | [sdlctools/sdlctools.dev](https://github.com/sdlctools/sdlctools.dev) | local for now; then https://sdlctools.dev |
| The plugin marketplace's site | [sdlctools/marketplace](https://github.com/sdlctools/marketplace) | https://sdlctools.github.io/marketplace/ |

```bash
git clone git@github.com:sdlctools/sites.git && cd sites
git submodule update --init
git config push.recurseSubmodules check
```

`AGENTS.md` has the rules that span the sites; each site's own `CLAUDE.md` has its own.
