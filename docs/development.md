# Development

## Prerequisites

- A checkout of the [cljn-cosmo](https://github.com/gavmor/cljn-cosmo)
  kit beside this repo (`../cljn-cosmo`), at the version pinned as
  `:kit/version` in `app.edn` (currently **0.6.0**). The kit's jank
  CLI (`bin/cosmo`) bootstraps the pinned host jank itself; there is
  no Java or Leiningen prerequisite. `mise install` in the kit
  checkout provides the pinned cosmocc/cmake/ninja.
- A C++ host toolchain for host jank's PCH (gcc-14 headers on
  Ubuntu 24.04), plus X11/GL libraries and Xvfb to run/smoke the
  studio: `libstdc++-14-dev gcc-14 g++-14 xvfb libx11-6 libxi6
  libxcursor1 libgl1 libxml2`.
- `git`, and `gh` for releases/PRs.

## Build

```sh
../cljn-cosmo/bin/cosmo doctor   # host prerequisites, with install hints
../cljn-cosmo/bin/cosmo build .  # -> target/rules.com + target/rules-studio.com
```

Notes:

- `bin/cosmo build` reads `:kit/version` from `app.edn`, resolves
  the matching prebuilt kit archive (SHA-256 verified, cached under
  `~/.cache/cljn-cosmo`), and builds every binary declared there.
  `--source-build` builds the kit from source instead (the sysroot
  cross-compile is the expensive step, ~15–20 min at `JOBS=1`,
  incremental and cached).
- Upgrading the kit is bumping `:kit/version` in `app.edn` and the
  reusable-workflow pin in `.github/workflows/release.yml` together.
- Everything generated (`target/`, `vendor/`, `.cosmo-sysroot/`,
  `.toolchain/`, `*.com`, `decisions.edn`) is gitignored.

## Tests

The CI test suites run on host jank with the kit sources on the
module path (the same `test-command` the reusable workflow runs):

```sh
JANK_BIN=../cljn-cosmo/.toolchain/host-jank/usr/local/bin/jank
KIT_DIR=../cljn-cosmo
"$JANK_BIN" --module-path src:test:$KIT_DIR/src run-main rules.engine-test
"$JANK_BIN" --module-path src:test:$KIT_DIR/src run-main rules.simulate-test
"$JANK_BIN" --module-path src:test:$KIT_DIR/src run-main rules.release-test
"$JANK_BIN" --module-path src:test:$KIT_DIR/src run-main studio.views-test
```

`test/rules/engine_test.jank` runs against the real example rule
set: validation, each hit policy, `:unique` violation, invalid
operator, and decide→replay reproduction. `studio.views-test`
exercises the pure view-model helpers headlessly. Add cases there for engine/view changes; the CLI and
studio binaries are covered by CI smoke tests (below).

## CI/CD

`.github/workflows/release.yml`, on every push to `main`: a thin
caller of the kit's reusable `build-app.yml@v0.6.0` workflow (which
reads `:kit/version` from `app.edn`, checks out that kit tag, runs
`bin/cosmo doctor`, the host-jank test suites above, and
`bin/cosmo build`), then:

1. smoke test on Linux, macOS, and Windows: CLI `validate` + `eval`
   (asserting the exact output) + `replay` (asserting `reproduces`)
   and the wider CLI surface; studio 60 frames (Xvfb on Linux, Mesa
   llvmpipe on Windows); `MZqFpD` APE magic on both binaries;
2. publish a `main-<sha7>` GitHub release with both binaries and
   `SHA256SUMS`. **Red build, no release.**

## Framework workflow

This repo consumes
[gavmor/cljn-cosmo](https://github.com/gavmor/cljn-cosmo) as a
versioned build kit: `app.edn` pins `:kit/version` (0.6.0) and the
workflow pins the matching reusable-workflow tag; no build
machinery lives here. When building on it hits friction — hardcoded
entry points, missing bridge widgets, build assumptions — the fix
goes **upstream in the kit**, and this repo picks it up by bumping
the two pins together.

App-level workarounds (jank stdlib gaps, EDN reading, exception
types) stay in this repo and are documented in
[Architecture](architecture.md#known-implementation-notes).

## Repository layout

```
src/rules/engine.jank    pure engine: validate / evaluate / explain
src/rules/store.jank     EDN persistence, decision log, replay
src/studio/core.jank     Rule Studio GUI shell (command dispatch)
src/studio/views.jank    pure view-model helpers for the studio
src/cli/core.jank        CLI commands
examples/                sample rule sets
test/                    host-jank test suites (rules + studio views)
docs/                    this documentation
app.edn                  kit manifest: :kit/version + declared binaries
.github/workflows/       thin caller of the kit reusable workflow
```
