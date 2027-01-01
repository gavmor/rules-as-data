# Architecture

## Components

```
examples/*.edn ──load──▶ ┌──────────────┐  evaluate   ┌──────────────┐
input facts ───────────▶ │ rules.engine │ ──────────▶ │ output+trace │
                         │  validate    │             └──────────────┘
                         │  evaluate    │                    │
                         │  explain     │                    ▼
                         └──────────────┘             ┌──────────────┐
┌──────────────┐  decide  ┌──────────────┐  append    │ decisions.edn│
│ studio.core  │ ───────▶ │ rules.store  │ ─────────▶ │ (audit log)  │
│ cli.core     │          │  load/save   │            └──────────────┘
└──────────────┘          │  decide      │  replay           ▲
                          │  append/read │ ──────────────────┘
                          │  replay      │
                          └──────────────┘
```

| Component | File | Responsibility |
|---|---|---|
| Engine | `src/rules/engine.jank` | Pure validation, evaluation, explanation. No I/O, no clock. |
| Store | `src/rules/store.jank` | EDN load/save, decision entries, append-only log, replay. The only place time/ids enter. |
| Studio | `src/studio/core.jank` | ImGui desktop UI; `draw-frame!` called from C++ each frame; state in an atom. |
| CLI | `src/cli/core.jank` | `validate` / `eval` / `replay` commands. |

The engine knows nothing about files or windows; the studio and CLI
are thin shells over engine + store. That split is what lets the
same semantics run in tests (host jank), the CLI, and the GUI
unchanged.

## Data flow

1. A rule set EDN file is loaded (`store/load-ruleset`).
2. Input facts arrive from the studio's schema-generated controls,
   an input EDN file, or a log entry.
3. `engine/evaluate` validates, checks every rule, applies the hit
   policy, and returns output + fired + full trace.
4. `store/decide` wraps the result in a log entry (id, time, rule-set
   id/version, input, output, fired, error).
5. The entry is appended to the log; `explain` renders the trace for
   the operator.
6. `store/replay` re-runs step 3 from a stored entry and compares.

## The framework: cljn-cosmo

This repository forked from
[gavmor/cljn-cosmo](https://github.com/gavmor/cljn-cosmo) and uses it
as its framework, consumed as a versioned build kit (0.6.0, pinned
in `app.edn`; built via the kit's `bin/cosmo` jank CLI — no Java).
cljn-cosmo AOT-compiles jank (ClojureNative)
namespaces to C++, cross-compiles the jank static runtime with
Cosmopolitan's `cosmoc++`, and links a single fat APE `.com` binary
(x86_64 + aarch64). The GUI stack is native Dear ImGui + ImPlot over
sokol (via ludoplex/cosmo-sokol shims), driven from jank through a
small C++ bridge (`cpp/plot_bridge.hpp`) whose surface the studio
destructures with `:refer-global :rename`, so GUI code reads as
`(begin-window ...)`, `(slider ...)`, `(button ...)`.

Standing rule for this project: **framework friction is fixed in the
framework, as a PR, then merged back here.** So far:
[cljn-cosmo#1](https://github.com/gavmor/cljn-cosmo/pull/1) —
parameterized GUI/CLI entry namespaces (were hardcoded) and generic
bridge widgets (checkbox, separator, same-line, tables).

## Platform support

| Platform | CLI | Studio |
|---|---|---|
| Linux x86_64 | verified | verified (X11, incl. headless Xvfb) |
| Linux aarch64 | compiled in (fat APE), unrun | compiled in, unrun |
| Windows | CI-verified (runner) | CI-verified (runner, Mesa llvmpipe GL) |
| macOS | CI-verified (runner) | CI-verified (runner, Cocoa/OpenGL) |
| BSD | APE format supports it, unrun | X11 backend dispatch, unrun |

"CI-verified" means the released binary runs on that platform's GitHub
runner in CI (CLI validate + 60 studio GUI frames). The macOS backend
lives in our [cosmo-sokol fork](https://github.com/gavmor/cosmo-sokol):
NSWindow/NSOpenGLView driven from C via the Objective-C runtime.

## Known implementation notes

- **EDN is inherited from ClojureNative, not reimplemented.** Reading
  is `read-string` with `*read-eval*` bound false, so rule files
  cannot execute code. That means the accepted syntax is the Clojure
  reader's superset of EDN (ratios, regex literals, `::keywords`
  parse), and its gaps are ours too (`#inst` and user tagged
  elements are not yet supported upstream). Policy: inherit cljn's
  capabilities by default rather than building parallel
  implementations; gaps get fixed upstream or via framework PR.
- **Missing files throw C++ exceptions.** `read-log` catches both
  jank objects and `cpp/std.exception`, treating a missing log as
  empty.
- **Binaries are ~55–63 MB** at `-O0` with symbols. A size pass
  (`-Os`, stripping) is possible future work; correctness and the
  single-file property come first.
- **Studio inputs are schema-generated**: the sample-input panel is
  built from the loaded rule set's declared inputs — knobs ranged
  from rule thresholds for numbers, toggles for booleans,
  searchable autocomplete (ImSearch) for keywords, text fields for
  strings — via pinned FOSS ImGui extensions (ImSearch,
  imgui-knobs, imgui_toggle) in the bridge. See
  [Rule Studio](rule-studio.md#layout-top-to-bottom).
