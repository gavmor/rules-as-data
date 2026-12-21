# Spec traceability

Mapping from the *Design Spec: Rules-as-Data Decision Platform* to
this implementation. Status is stated plainly: **done**, **partial**,
or **not yet**, with the spec's phasing (1: repository/engine/log/
editor; 2: simulation/review/dashboards; 3: AI co-author,
experimentation).

## Core components (spec §2)

| Spec component | Status | Where |
|---|---|---|
| Rule repository (version, owner, effective dates, approval state) | partial | Rule sets are versioned EDN files carrying `:version`, `:owner`, `:status`, `:effective`. No repository service or enforced lifecycle yet. |
| Schema registry + validator | partial | `:inputs` declares the contract per rule set; `validate` checks operators, declared inputs, types, unique ids. No cross-version schema registry or compatibility warnings yet. |
| Evaluation engine (field paths, DMN hit policies) | done (flat inputs) | `rules.engine`: `:first`/`:collect`/`:unique`, operator set, full trace. Nested/irregular input paths (`{"var": "a.b"}`-style) not yet — inputs are flat maps. |
| Decision log (time, facts, rule version, approver, change date) | partial | Append-only EDN log with time, facts, rule-set id+version, output, fired, error. Approver/change-date await the review workflow. |
| Simulation service (default/shadow/coverage/counterfactual/chain) | partial | Saved cases, coverage, shadow, counterfactual, impact replay and step-through in CLI + studio panel (phase 2); chain simulation not yet. See [Simulation lab](simulation-lab.md). |
| Decision API (sync/batch, version pinned or active) | not yet | CLI is the current integration surface; no service endpoints. |

## Screens (spec §3)

| Screen | Status |
|---|---|
| 3.1 Rule Studio (table grid, flow canvas, editor, validation panel, code view) | partial — desktop grid + schema-generated sample input (knobs/toggles/keyword autocomplete) + evaluate/explain, an "author a rule" panel (field/operator/decision are searchable autocomplete combos; Add rule inserts before the catch-all, Save ruleset writes EDN), and an imnodes flow canvas (rules as linked nodes in order, draggable). Grid itself is read-only; no inline validation panel or code view yet. |
| 3.2 AI co-author panel | not yet (phase 3) |
| 3.3 Test and simulation lab | done (CLI + studio panel) — sandbox cases, shadow, coverage, counterfactual, step-through; see [Simulation lab](simulation-lab.md) |
| 3.4 Review and release | done (phase 2): registry EDN, sign-off separation, release/rollback; see review-release-dashboard.md |
| 3.5 Monitoring dashboard | done (phase 2): CLI dashboard + studio panel over decision log |
| 3.6 Audit and explain | partial — explanation trace, decision log, deterministic replay, version-difference reporting. No search UI; `grep` over EDN lines. |

## AI co-authoring (spec §4)

Not yet (phase 3). The guardrails are noted for when it lands:
structural grounding against declared inputs, human approval before
anything goes live, provenance labels, and no publish/delete/
permission powers for the AI. The engine side is ready for it:
drafts would be EDN documents passing the same `validate` gate.

## Non-functional (spec §5)

| Requirement | Status |
|---|---|
| Auditability | partial — append-only log by construction; tamper-evidence/retention are deployment work |
| Reproducibility | done — deterministic evaluation, exact replay |
| Security (RBAC, author/approver separation, encryption, SOC 2) | not yet — single-user desktop app today |
| Performance (low-latency + batch) | partial — in-process evaluation is trivially fast; batch is shell-level; no service targets yet |
| Schema agility warnings | not yet |
| Accessibility (keyboard-navigable editors) | partial — ImGui keyboard navigation works; no audit done |

## Personas (spec §1)

- **Business analyst / policy owner** — can read the grid, author a
  rule in the studio (field/operator/decision autocomplete), and
  test outcomes today; richer editing (inline validation, code
  view) is still a gap.
- **Risk / compliance reviewer** — decision log + replay + version
  pinning, plus propose/approve/release/rollback with sign-off
  separation (phase 2).
- **Developer / integrator** — EDN format, CLI, deterministic engine
  today; API/schema contracts are not yet built.
- **Operations / support** — explanation trace and replay explain a
  single outcome today.
- **Executive / product owner** — monitoring dashboard in CLI + studio
  (phase 2).

Target applications from the spec (loan approval, underwriting,
fraud, claims, eligibility, pricing, …) all fit the decision-table
model; `examples/loan-approval.edn` is the worked example.
