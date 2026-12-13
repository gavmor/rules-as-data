# Engine semantics

The engine is `src/rules/engine.jank`: three pure functions —
`validate`, `evaluate`, `explain`. This page states exactly what
they guarantee. Persistence and logging live in
[Audit and replay](audit-and-replay.md).

## Determinism

`evaluate` is a pure function of `(ruleset, input)`:

- no clock, no randomness, no I/O, no external calls;
- rules are examined in table order, conditions in map order;
- the same inputs and rule version always produce the same output,
  the same `:fired` list, and the same trace.

Time and decision ids are attached only when a decision is logged
(`rules.store/decide`), never during evaluation. This is what makes
replay exact.

## Validation

`validate` returns `{:valid? bool :errors [string]}` and checks
structure only:

- `:id` is a keyword; `:version` is an integer;
- `:hit-policy` is one of `:first`, `:collect`, `:unique`;
- `:rules` is non-empty and rule `:id`s are unique;
- every declared input `:type` is one of `:number`, `:boolean`,
  `:string`, `:keyword`;
- every condition names a declared input and a known operator
  (`:= :!= :< :<= :> :>= :in :between`, or a bare value).

Validation does **not** check: overlapping rules, unreachable rules,
gaps in coverage, `:then` shape, effective dates, or status. Those
are authoring/review concerns (simulation lab and review workflow
are later phases); `:unique` surfaces overlaps/gaps at evaluation
time instead.

`evaluate` validates first. An invalid rule set evaluates to an
error result (below) rather than throwing.

## Evaluation

`evaluate` returns:

```clojure
{:output  <value>          ; per hit policy
 :fired   [<rule-id> ...]  ; rules that contributed to the output
 :trace   [{:rule <id> :matched? <bool>
            :checks [{:input <name> :op <op> :expected <v>
                      :actual <v> :matched? <bool>} ...]
            :then <value>} ...]
 :error   nil | {:type ...}}
```

Every rule is checked, in order, even under `:first` — the trace is
complete, so an explanation can show not only what fired but what
else matched and what nearly matched (each check records expected
vs. actual). A rule matches when **all** its conditions match; a
rule with `:when {}` always matches.

### Hit policies

- **`:first`** — `:output` is the first matching rule's `:then`;
  `:fired` contains just that rule. If nothing matches, `:output` is
  `nil` and `:fired` is `[]` (no error — add a `{}` default rule if
  you want totality).
- **`:collect`** — `:output` is a vector of every matching rule's
  `:then`, in table order; `:fired` lists them all. No matches →
  `[]`.
- **`:unique`** — exactly one match → its `:then`. Zero or multiple
  matches → error result:
  `{:type :hit-policy-violation :policy :unique :matched [<ids>]}`,
  with `:output nil` and `:fired` listing the matches found.

### Errors

Evaluation errors are values, not exceptions:

| `:error :type` | Cause | `:output` |
|---|---|---|
| `:invalid-ruleset` | `validate` failed; `:errors` carries the messages | `nil`, empty trace |
| `:hit-policy-violation` | `:unique` with ≠ 1 matches | `nil`, full trace |

Callers (CLI, studio) render the error through `explain`; the
decision log records it in the entry's `:error` field, so failed
decisions are auditable too.

### Missing and mistyped facts

Input maps are open: extra facts are ignored. A declared input that
is absent from the input map has actual value `nil`:

- equality conditions against non-`nil` expected values don't match;
- `[:!= v]` **does** match when the fact is missing (nil ≠ v) —
  author accordingly;
- numeric operators (`:<` etc., `:between`) never match a non-number
  actual, including `nil` and strings. They do not throw.

There is no coercion: `"40"` is not `40`, `:gold` is not `"gold"`.

## Explanation

`explain` renders a result as lines, one per rule plus a summary:

```
FIRED :prime  [:age :>= 18 (actual 40), :income :>= 80000 (actual 90000), ...]
  -   :review  [:age :>= 18 (actual 40), :income :>= 20000 (actual 90000) x]
output: {:decision :approve, :rate 4.9}  fired: [:prime]
```

- `FIRED` marks every rule whose conditions all matched (under
  `:first`, matches after the winner still show `FIRED`; the summary
  line's `fired:` list is what the policy selected).
- A trailing `x` on a check marks the condition that failed.
- The last line is `output: ... fired: [...]`, or `error: {...}`.

This is the operator-facing explanation surface: a single outcome
can be explained from the trace alone, without re-running anything.
