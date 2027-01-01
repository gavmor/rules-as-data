# Getting started

## Option A: download a release

Each green build of `main` publishes a release with both binaries:

<https://github.com/gavmor/rules-as-data/releases>

Download `rules.com` and `rules-studio.com`, make them executable,
and run them directly — they are single-file APE executables with no
installer and no runtime dependencies beyond the OS (the studio needs
a display; on Linux, X11).

```sh
chmod +x rules.com rules-studio.com
./rules.com validate examples/loan-approval.edn
```

You will also want the `examples/` directory from the repository,
since the studio loads `examples/energy-assistance.edn` relative to the
working directory (see [Rule Studio](rule-studio.md#what-it-loads)).

## Option B: build from source

See [Development](development.md). Short version:

Built with the [cljn-cosmo](https://github.com/gavmor/cljn-cosmo)
kit **0.6.0** (pinned as `:kit/version` in `app.edn`; the kit's
jank CLI at `bin/cosmo` replaces the old Leiningen plugin — no Java
anywhere in the build). With a kit checkout beside this repo:

```sh
../cljn-cosmo/bin/cosmo doctor          # host prerequisites
../cljn-cosmo/bin/cosmo build .         # -> target/rules.com + target/rules-studio.com
```

## First evaluation (CLI)

A rule set is an EDN file; an input is an EDN map. Using the bundled
loan-approval example:

```sh
echo '{:age 40 :income 90000 :employed true :debt-ratio 0.2}' > input.edn
./target/rules.com eval examples/loan-approval.edn input.edn decisions.edn
```

```
FIRED :prime  [:age :>= 18 (actual 40), :income :>= 80000 (actual 90000), :employed := true (actual true), :debt-ratio :< 0.3 (actual 0.2)]
FIRED :standard  [:age :>= 18 (actual 40), :income :>= 30000 (actual 90000), :employed := true (actual true), :debt-ratio :< 0.45 (actual 0.2)]
FIRED :review  [:age :>= 18 (actual 40), :income :>= 20000 (actual 90000)]
FIRED :default
output: {:decision :approve, :rate 4.9}  fired: [:prime]
logged d-1797098671-1 -> decisions.edn
```

Every rule whose conditions all match is marked `FIRED`; the hit
policy (`:first` here) decides which match becomes the output. The
decision was appended to `decisions.edn`. Replay it:

```sh
./target/rules.com replay examples/loan-approval.edn decisions.edn
# d-1797098671-1 reproduces
```

## First studio session

Run from the repository root so the example rule set resolves:

```sh
./target/rules-studio.com
```

The window shows the decision table, sample-input controls
generated from the rule set's schema (knobs for numbers, toggles
for booleans), an **Evaluate** button, and the decision log. Set
the inputs, click Evaluate, and read the explanation under the
buttons; each evaluation appends to `decisions.edn` in the working
directory. Details in
[Rule Studio](rule-studio.md).

## Next steps

- Author your own rule set: [Rule authoring](rule-authoring.md).
- Understand exactly what evaluation guarantees:
  [Engine semantics](engine-semantics.md).
- Keep decisions defensible: [Audit and replay](audit-and-replay.md).
