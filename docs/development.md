# Development

## Prerequisites

- [mise](https://mise.jdx.dev/) — pins cosmocc 4.0.2 and cmake
  declaratively in `mise.toml`, and provides the task runner.
- A C++ host toolchain for host jank's PCH (gcc-14 headers on
  Ubuntu 24.04), plus X11/GL libraries and Xvfb to run/smoke the
  studio: `libstdc++-14-dev gcc-14 g++-14 xvfb libx11-6 libxi6
  libxcursor1 libgl1 libxml2`.
- `git`, and `gh` for releases/PRs.

## Build

```sh
mise install        # cosmocc + cmake from mise.toml pins
mise run fetch      # host jank (.deb extract) + vendor/clojurenative
mise run fetch-gui  # pinned cosmo-sokol / sokol / imgui / implot
mise run sysroot    # cross-compile runtime into .cosmo-sysroot (slow once, cached)
mise run test       # engine tests on host jank
mise run cli        # -> target/rules.com
mise run studio     # -> target/rules-studio.com
```

Notes:

- The sysroot build is the expensive step (~15–20 min at `JOBS=1`);
  it is incremental and cached in CI. Memory-capped builders need
  `SEQUENTIAL=1` (compile the x86_64/aarch64 pair one arch at a time)
  — CI sets it, along with `JANK_COSMO_OPT=-O0`.
- `emit-cpp.sh` AOT-compiles a namespace and its dependencies to C++
  under `target/gen-*`; `build-app.sh` / `build-gui.sh` link the APE.
  Entry namespaces are env-parameterized (`ENTRY_NS`,
  `GUI_ENTRY_NS`, …) — see jank-cosmo#1.
- Everything generated (`target/`, `vendor/`, `.cosmo-sysroot/`,
  `.toolchain/`, `*.com`, `decisions.edn`) is gitignored.

## Tests

```sh
mise run test
```

`test/rules/engine_test.jank` runs on host jank against the real
example rule set: validation, each hit policy, `:unique` violation,
invalid operator, and decide→replay reproduction. It prints
`ALL PASS` or throws. Add cases there for engine changes; the CLI
and studio are covered by CI smoke tests (below).

## CI/CD

`.github/workflows/release.yml`, on every push to `main`:

1. fetch host jank / vendor / GUI deps (cached);
2. build sysroot (cached);
3. engine tests on host jank;
4. build `rules.com` and `rules-studio.com`;
5. smoke test: CLI `validate` + `eval` (asserting the exact output)
   + `replay` (asserting `reproduces`); studio 60 frames under Xvfb;
   `MZqFpD` APE magic on both binaries;
6. publish a `main-<sha7>` GitHub release with both binaries and
   `SHA256SUMS`. **Red build, no release.**

## Framework workflow

This repo forked from
[gavmor/jank-cosmo](https://github.com/gavmor/jank-cosmo)
(`framework` remote) and uses it as the framework. When building on
it hits friction — hardcoded entry points, missing bridge widgets,
build-script assumptions — the fix goes **upstream as a PR** on a
`framework/*` branch, gets verified against the framework's own
samples, and is merged back here so this repo builds today. Merging
the upstream PR is the maintainer's call; this repo does not wait
for it.

App-level workarounds (jank stdlib gaps, EDN reading, exception
types) stay in this repo and are documented in
[Architecture](architecture.md#known-implementation-notes).

## Repository layout

```
src/rules/engine.jank    pure engine: validate / evaluate / explain
src/rules/store.jank     EDN persistence, decision log, replay
src/studio/core.jank     Rule Studio GUI
src/cli/core.jank        CLI commands
examples/                sample rule sets
test/rules/              engine tests (host jank)
docs/                    this documentation
cpp/ scripts/            framework: bridge, entry points, build scripts
.github/workflows/       CI release pipeline
mise.toml                toolchain pins + tasks
```
