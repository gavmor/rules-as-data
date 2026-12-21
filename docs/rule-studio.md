# Rule Studio

`rules-studio.com` is the desktop application: a native Dear ImGui
window (via sokol) over the same engine and store the CLI uses.
State lives in jank; the C++ bridge only draws.

![Rule Studio](rules-studio.png)

## What it loads

On the first frame the studio loads, relative to the **working
directory**:

- `examples/energy-assistance.edn` — the rule set shown in the grid;
- `decisions.edn` — the decision log (created on first Evaluate if
  absent; a missing log reads as empty).

Run it from the repository root, or from a directory containing that
layout. There is no file picker yet; to load another rule set, set
`RULES_STUDIO_RULESET` (and `RULES_STUDIO_CASES` /
`RULES_STUDIO_PROPOSED` for the simulation panel), replace the
example file, or use the CLI. The sample-input controls are
generated from the loaded rule set's schema (see Layout, item 5),
so they follow whichever rule set is loaded.
Light mode is the default; `RULES_STUDIO_DARK=1` opts out.
`RULES_STUDIO_DEMO=1` pre-runs the simulation and dashboard panels
on the first frame.

## Layout, top to bottom

1. **Header** — rule-set id, version, owner, status, hit policy, and
   a frame counter (the GUI redraws continuously; the counter proves
   liveness).
2. **Decision-table grid** — one row per rule: rule id, conditions
   (`:monthly-income :<= 1800, ...`; `(always)` for the `{}`
   default), and the `:then` output. The grid is the review surface;
   authoring is the panel below it.
3. **Author a rule** — rule id and value are text fields; field,
   operator, and decision are searchable autocomplete combos fed by
   the loaded rule set's inputs, the operator set, and its existing
   decisions. **Add rule** inserts it before the catch-all, and
   **Save ruleset** writes the rule set to `ruleset.edn`.
4. **Flow canvas** — the rules as linked imnodes nodes in order
   (e.g. `:crisis → :full → :partial → :vulnerable-review →
   :default`), draggable; each node is labelled with its decision.
5. **Sample input** — generated from the rule set's declared
   inputs: numbers get knobs ranged from the rule thresholds
   (0 to 1.5× the largest threshold for that field), booleans get
   toggles, keywords get searchable autocomplete populated from the
   values the rules actually use, and strings get text fields.
   Each control is tooltipped with its schema type.
6. **Evaluate** — runs the engine on the sample input, appends the
   decision to `decisions.edn`, and shows the explanation.
   **Replay log** — replays every logged decision against the loaded
   rule set and shows the vector of reproduce-results as the output.
7. **Explanation** — the `explain` lines for the last evaluation:
   which rules fired, per-condition expected vs. actual, the output.
   See [Engine semantics](engine-semantics.md#explanation).
8. **Simulation lab** — **Run simulation** runs saved cases,
   coverage, shadow comparison vs. the proposed example, and an
   income what-if sweep plotted with ImPlot. See
   [Simulation lab](simulation-lab.md).
9. **Monitoring dashboard** — **Refresh dashboard** summarises the
   decision log (totals, errors, counts by decision/rule/version)
   with an ImPlot count chart. See
   [Review, release, dashboard](review-release-dashboard.md).
10. **Decision log** — entry count and the last five entries (id,
    output, fired rules). The full log is the `decisions.edn` file;
    see [Audit and replay](audit-and-replay.md).

## Headless smoke mode

`JANK_GUI_FRAMES=N` makes the studio quit after N frames and print
`gui: N frames, X s elapsed`. CI uses this under Xvfb to verify the
binary end-to-end:

```sh
JANK_GUI_FRAMES=60 xvfb-run -a ./target/rules-studio.com
# gui: 60 frames, 0.63 s elapsed
```

## Platform notes

Linux/X11, macOS (Cocoa/OpenGL via our cosmo-sokol fork) and Windows
are CI-verified on runners. BSDs dispatch to the X11 backend, unrun.
The CLI has no display requirement. See
[Architecture](architecture.md#platform-support).
