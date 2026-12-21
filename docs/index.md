# rules-as-data documentation

A rules-as-data decision platform as a desktop application: decision
tables stored as versioned EDN, a deterministic evaluation engine, an
append-only decision log with replay, and a native Rule Studio GUI —
shipped as two single-file Cosmopolitan APE binaries.

| Document | Contents |
|---|---|
| [Getting started](getting-started.md) | Download or build, first evaluation, first studio session |
| [Rule authoring](rule-authoring.md) | The rule-set format: fields, inputs, conditions, operators, hit policies |
| [Engine semantics](engine-semantics.md) | Validation, evaluation, trace, explanation, errors, determinism |
| [Rule Studio](rule-studio.md) | The desktop GUI: table grid, sample input, evaluate, log, replay |
| [CLI reference](cli-reference.md) | `rules.com validate / eval / replay` |
| [Case studies](case-studies.md) | Energy-assistance eligibility and loan approval, worked end to end |
| [Personas](personas.md) | Eleven personas across verticals, each with a verified example rule set |
| [Simulation lab](simulation-lab.md) | Saved cases, coverage, shadow comparison, what-if, impact, step-through |
| [Review, release, dashboard](review-release-dashboard.md) | Sign-off separation, release/rollback registry, monitoring aggregates |
| [Audit and replay](audit-and-replay.md) | Decision log format, replay guarantees, retention notes |
| [Architecture](architecture.md) | Components, data flow, the cljn-cosmo framework, platform support |
| [Development](development.md) | Building from source, tests, CI/CD, framework PR workflow |
| [Spec traceability](spec-traceability.md) | Design-spec requirements vs. what is implemented, by phase |

## Design principles

From the design spec, and visible in the implementation:

1. **Rules are data.** A rule set is an EDN document — versioned,
   diffable, testable, deployable like code. No rule logic lives in
   the engine.
2. **Determinism.** The same inputs and the same rule version always
   give the same output and the same trace. Evaluation has no clock,
   no randomness, and no external calls; time and ids enter only when
   a decision is *logged*, never when it is *computed*.
3. **AI authors, engine executes.** (Later phase.) AI assistance is a
   design-time activity; execution stays deterministic and debuggable.
4. **Humans keep authority.** Rule sets carry owner, status, and
   effective dates; nothing in the engine publishes or approves a
   rule set by itself.

## What ships

- `rules-studio.com` — the desktop Rule Studio (Dear ImGui via sokol).
- `rules.com` — the command-line engine (`validate`, `eval`, `replay`).

Both are fat APE binaries (x86_64 + aarch64) built by CI on every
green `main` and published as `main-<sha7>` GitHub releases. Linux,
macOS and Windows are CI-verified on runners (CLI + 60 GUI frames);
BSDs dispatch to the X11 backend, unrun. See
[Architecture](architecture.md#platform-support).
