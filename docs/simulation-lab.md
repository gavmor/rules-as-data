# Simulation lab

Phase 2 of the spec (§3.3): test rule sets before they decide
anything real. Everything here is pure functions over the
deterministic engine (`src/rules/simulate.jank`) — simulation never
writes to the decision log.

## Saved test cases

A corpus is an EDN vector of cases; `:expect` is optional and, when
present, is compared to the actual output:

```clojure
[{:name "prime borrower"
  :input {:age 40 :income 90000 :employed true :debt-ratio 0.2}
  :expect {:decision :approve :rate 4.9}}
 ...]
```

```sh
$ ./rules.com sim examples/loan-approval.edn examples/cases.edn
PASS prime borrower -> {:decision :approve, :rate 4.9} fired [:prime]
...
cases: 8  passed: 8  failed: 0
coverage:
  :prime matched 1/8 fired 1
  :standard matched 4/8 fired 3
  :review matched 7/8 fired 3
  :default matched 8/8 fired 1
```

## Coverage

For each rule: how often its conditions all matched, and how often
it contributed to the output (hit-policy selected). Rules that never
match over the corpus are listed separately — dead rules, or a
corpus that doesn't exercise them. Note `:default` matching 8/8 is
expected: `:when {}` always matches; it *fires* only when nothing
earlier wins under `:first`.

## Shadow comparison

Same corpus through two rule sets — current vs. proposed — reporting
exactly which cases change:

```sh
$ ./rules.com shadow examples/loan-approval.edn examples/loan-approval-v4.edn examples/cases.edn
:loan-approval v3 vs v4: 2/8 cases change
  {:age 40, :income 75000, :employed true, :debt-ratio 0.32}
    a: {:decision :approve, :rate 7.5}
    b: {:decision :approve, :rate 4.9}
  {:age 35, :income 32000, :employed true :debt-ratio 0.1}
    a: {:decision :approve, :rate 7.5}
    b: {:decision :manual-review}
```

## Counterfactual what-if

Vary one input field over a list of values, holding the rest fixed:

```sh
$ ./rules.com what-if examples/loan-approval.edn input.edn income 10000,25000,40000,90000
:income = 10000 -> {:decision :decline} fired [:default]
:income = 25000 -> {:decision :manual-review} fired [:review]
:income = 40000 -> {:decision :approve, :rate 7.5} fired [:standard]
:income = 90000 -> {:decision :approve, :rate 4.9} fired [:prime]
```

In the studio, **Run simulation** sweeps income over the current
sample input and plots decision vs. income (0 decline, 1 review,
2 approve) with ImPlot.

## Impact analysis

Replay the real decision log against a proposed rule set — which
past decisions would have changed:

```sh
$ ./rules.com impact examples/loan-approval-v4.edn decisions.edn
impact of :loan-approval v4: 1/12 past decisions change
  d-1797142257-1 logged {:decision :approve, :rate 7.5} -> proposed {:decision :approve, :rate 4.9}
```

This is the pre-deployment blast-radius check: shadow tells you
about your test corpus, impact tells you about your actual history.

## Step-through debugger

The logic path for one input, rule by rule, condition by condition:

```sh
$ ./rules.com step examples/loan-approval.edn input.edn
rule :prime MATCH
  :age :>= 18 (actual 40) ok
  :income :>= 80000 (actual 90000) ok
  :employed := true (actual true) ok
  :debt-ratio :< 0.3 (actual 0.2) ok
  => {:decision :approve, :rate 4.9}
rule :standard MATCH
...
output: {:decision :approve, :rate 4.9} fired: [:prime]
```

## In the studio

The **simulation lab** panel's **Run simulation** button runs the
saved cases (`examples/cases.edn`), coverage, shadow comparison
against `examples/loan-approval-v4.edn`, and the income what-if
sweep/plot in one pass. Paths are working-directory relative, like
the rest of the studio's phase-1/2 file handling.
