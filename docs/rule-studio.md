# Rule Studio

`rules-studio.com` is the desktop application: a native Dear ImGui
window (via sokol) over the same engine and store the CLI uses.
State lives in jank; the C++ bridge only draws.

![Rule Studio](rules-studio.png)

## What it loads

On the first frame the studio loads, relative to the **working
directory**:

- `examples/loan-approval.edn` — the rule set shown in the grid;
- `decisions.edn` — the decision log (created on first Evaluate if
  absent; a missing log reads as empty).

Run it from the repository root, or from a directory containing that
layout. There is no file picker yet (phase 1); to work on another
rule set, replace the example file or use the CLI. The sample-input
controls are currently shaped for the loan-approval inputs
(age / income / debt-ratio sliders, employed checkbox) — a
schema-driven input panel is future work, tracked in
[Spec traceability](spec-traceability.md).

## Layout, top to bottom

1. **Header** — rule-set id, version, owner, status, hit policy, and
   a frame counter (the GUI redraws continuously; the counter proves
   liveness).
2. **Decision-table grid** — one row per rule: rule id, conditions
   (`:age :>= 18, :income :>= 80000, ...`; `(always)` for the `{}`
   default), and the `:then` output. Read-only in phase 1: authoring
   happens in the EDN file, the grid is the review surface.
3. **Sample input** — sliders/checkbox for the input facts.
4. **Evaluate** — runs the engine on the sample input, appends the
   decision to `decisions.edn`, and shows the explanation.
   **Replay log** — replays every logged decision against the loaded
   rule set and shows the vector of reproduce-results as the output.
5. **Explanation** — the `explain` lines for the last evaluation:
   which rules fired, per-condition expected vs. actual, the output.
   See [Engine semantics](engine-semantics.md#explanation).
6. **Simulation lab** — **Run simulation** runs saved cases,
   coverage, shadow comparison vs. the v4 example, and an income
   what-if sweep plotted with ImPlot. See
   [Simulation lab](simulation-lab.md).
7. **Decision log** — entry count and the last five entries (id,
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

Linux/X11 is the verified platform. The Windows backend is compiled
into the APE but unrun; macOS is a stub in the underlying cosmo-sokol
shim and the studio will not open a window there. The CLI has no
display requirement. See
[Architecture](architecture.md#platform-support).
