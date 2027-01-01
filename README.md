# rules-as-data

A rules-as-data decision platform: decision tables as versioned EDN,
a deterministic evaluation engine, an append-only decision log with
replay, and a native Rule Studio — shipped as single
[Cosmopolitan](https://cosmo.zip/) APE binaries built on the
[cljn-cosmo](https://github.com/gavmor/cljn-cosmo) framework
(jank/ClojureNative AOT + Dear ImGui/ImPlot + sokol).

![Rule Studio running under Xvfb](docs/rules-studio.png)

Full documentation: [docs/index.md](docs/index.md) — getting started, rule authoring, engine semantics, Rule Studio, CLI reference, audit/replay, architecture, development, spec traceability.

## Status

Phase 1 of the design spec (repository, engine, decision log,
decision-table editor) and the phase-2 simulation lab are working:

- **Engine** (`src/rules/engine.jank`): structural validation (known
  operators, declared inputs, unique rule ids), deterministic
  evaluation, DMN-style hit policies (`:first`, `:collect`, `:unique`),
  per-condition trace and human-readable explanation.
- **Store** (`src/rules/store.jank`): rule sets as EDN files; decision
  log as append-only EDN lines (`id`, time, rule-set id + version,
  input facts, output, fired rules); replay reproduces a logged
  decision from its stored facts.
- **Rule Studio** (`src/studio/core.jank`, `rules-studio.com`):
  decision-table grid, flow canvas, GUI rule authoring with
  autocomplete, schema-generated sample inputs (knobs, toggles,
  keyword autocomplete), Evaluate with explanation, decision-log
  view, replay check.
- **CLI** (`src/cli/core.jank`, `rules.com`): `validate`, `eval`
  (with optional log append), `replay`.
- **Simulation lab** (`src/rules/simulate.jank`): saved test cases,
  rule coverage, shadow comparison of two rule versions,
  counterfactual what-if sweeps, impact analysis over the decision
  log, step-through debugger — in the CLI (`sim`, `shadow`,
  `what-if`, `impact`, `step`) and as a studio panel with an ImPlot
  sweep. See [docs/simulation-lab.md](docs/simulation-lab.md).

Later phases per spec: review/release workflow,
dashboards, AI co-author (design-time only; execution stays
deterministic), A/B and shadow testing.

## Rules are data

```clojure
{:id :loan-approval
 :version 3
 :owner "risk"
 :status :approved
 :effective {:from "2026-01-01" :to nil}
 :inputs [{:name :age :type :number}
          {:name :income :type :number}
          {:name :employed :type :boolean}
          {:name :debt-ratio :type :number}]
 :hit-policy :first
 :rules [{:id :prime
          :when {:age [:>= 18] :income [:>= 80000] :employed true
                 :debt-ratio [:< 0.3]}
          :then {:decision :approve :rate 4.9}}
         ;; ...
         {:id :default :when {} :then {:decision :decline}}]}
```

A condition is `[op value]` with op in
`#{:= :!= :< :<= :> :>= :in :between}`, or a bare value for equality.

```
$ ./target/rules.com eval examples/loan-approval.edn input.edn decisions.edn
FIRED :prime  [:age :>= 18 (actual 40), :income :>= 80000 (actual 90000), ...]
output: {:decision :approve, :rate 4.9}  fired: [:prime]
logged d-1797098671-1 -> decisions.edn
$ ./target/rules.com replay examples/loan-approval.edn decisions.edn
d-1797098671-1 reproduces
```

## Build

Built with the [cljn-cosmo](https://github.com/gavmor/cljn-cosmo)
kit **0.6.0** (pinned as `:kit/version` in `app.edn`; the kit's
jank CLI at `bin/cosmo` replaces the old Leiningen plugin — no Java
anywhere in the build). With a kit checkout beside this repo:

```sh
../cljn-cosmo/bin/cosmo doctor          # host prerequisites
../cljn-cosmo/bin/cosmo build .         # -> target/rules.com + target/rules-studio.com
```

CI builds both binaries on every push to `main` (the kit's reusable
`build-app.yml@v0.6.0` workflow, which reads `:kit/version` from
`app.edn`), runs the host-jank test suites, smoke-tests the APEs on
Linux/macOS/Windows, and publishes them as a `main-<sha7>` GitHub
release. Red build, no release.

## Framework relationship

This repo forked from cljn-cosmo and uses it as the framework.
Friction found while building on it is fixed upstream as PRs, then
merged back here (first one merged upstream 2026-12-13):

- [cljn-cosmo#1](https://github.com/gavmor/cljn-cosmo/pull/1)
  (merged): `gui_main` entry namespace via defines (was hardcoded
  `app.core`), `build-gui`/`build-app` entry env vars, generic
  bridge widgets (checkbox, separator, same-line, tables).
- [cljn-cosmo#2](https://github.com/gavmor/cljn-cosmo/pull/2):
  `build-gui` incremental cache now keys `gui_main.o` on
  `modules.inc`, so adding a namespace cannot serve stale module
  registration.

App-level notes: jank has no `clojure.edn` yet, so EDN reading is
`read-string` with `*read-eval*` bound false; a missing log file
throws a C++ filesystem exception, caught as `cpp/std.exception`
alongside jank objects.
