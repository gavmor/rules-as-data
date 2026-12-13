# Rule authoring

A rule set is a single EDN map. This page is the format reference;
[Engine semantics](engine-semantics.md) describes how it evaluates.

## Example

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
         {:id :standard
          :when {:age [:>= 18] :income [:>= 30000] :employed true
                 :debt-ratio [:< 0.45]}
          :then {:decision :approve :rate 7.5}}
         {:id :review
          :when {:age [:>= 18] :income [:>= 20000]}
          :then {:decision :manual-review}}
         {:id :default
          :when {}
          :then {:decision :decline}}]}
```

## Rule-set fields

| Field | Type | Required | Meaning |
|---|---|---|---|
| `:id` | keyword | yes | Stable identity of the rule set. Recorded in every decision-log entry. |
| `:version` | integer | yes | Rule-set version. Recorded in the log; replay reports when the replayed version differs from the logged one. Bump it on every change you deploy. |
| `:owner` | string | no | Owning team/person (policy owner). Shown in the studio header. |
| `:status` | keyword | no | Lifecycle state, e.g. `:draft`, `:approved`. Carried as data; the engine does not enforce transitions (review workflow is a later phase). |
| `:effective` | `{:from "YYYY-MM-DD" :to "YYYY-MM-DD"\|nil}` | no | Effective window. Carried as data; not yet enforced at evaluation time. |
| `:inputs` | vector of input declarations | yes | The input contract (below). |
| `:hit-policy` | `:first` \| `:collect` \| `:unique` | yes | How multiple matching rules resolve (below). |
| `:rules` | vector of rules | yes, non-empty | Evaluated in order. |

Unknown extra fields are ignored by the engine and preserved in the
file, so teams can attach their own metadata.

## Input declarations

```clojure
:inputs [{:name :age :type :number} ...]
```

- `:name` — keyword naming the fact. Conditions and input maps use
  this name.
- `:type` — one of `:number`, `:boolean`, `:string`, `:keyword`.
  Validation rejects unknown types. (The declaration is the schema
  contract; runtime values are checked by the operators themselves —
  see [missing and mistyped facts](engine-semantics.md#missing-and-mistyped-facts).)

Every input a rule conditions on must be declared; validation rejects
conditions on undeclared inputs. Declared inputs that no rule uses
are allowed.

## Rules

```clojure
{:id :prime :when {...} :then {...}}
```

- `:id` — keyword, unique within the rule set. Appears in traces,
  explanations, and the decision log's `:fired` list.
- `:when` — map of input name → condition. All conditions must match
  for the rule to fire (logical AND). An empty map `{}` always
  matches — the idiom for a default/fallback rule, conventionally
  last.
- `:then` — the output value, conventionally a map. Returned as-is;
  the engine does not interpret it.

## Conditions and operators

A condition is either a bare value (equality) or a two-element vector
`[operator value]`:

| Form | Meaning |
|---|---|
| `true`, `42`, `:gold`, `"US"` | equal (`:=`) |
| `[:= v]` | equal |
| `[:!= v]` | not equal |
| `[:< v]`, `[:<= v]`, `[:> v]`, `[:>= v]` | numeric comparison |
| `[:in [v1 v2 ...]]` | actual is one of the listed values |
| `[:between [lo hi]]` | `lo <= actual <= hi` (inclusive) |

Notes:

- Numeric operators only match when the actual fact is a number;
  otherwise the condition does not match (it does not throw).
- Equality is value equality across EDN types: `1` does not equal
  `"1"`, `:gold` does not equal `"gold"`.
- There is deliberately no arbitrary-expression escape hatch.
  Algorithmic logic stays in code (per the spec's scope); rules stay
  inspectable data. Compose with multiple rules and hit policies
  instead of nesting logic inside a condition.

## Hit policies

Borrowed from DMN; they make conflict handling explicit.

| Policy | Output | Use when |
|---|---|---|
| `:first` | `:then` of the first matching rule, in table order | Ordered decision tables with a default rule last. The common case. |
| `:collect` | Vector of `:then` for **all** matching rules, in table order | Accumulating outcomes: flags, fees, required documents. |
| `:unique` | `:then` of the single matching rule; an error if zero or more than one match | Tables that must partition the input space; overlaps/gaps are defects to surface, not silently resolve. |

With `:first`, later rules still appear in the trace as matched —
the trace shows every match, the policy picks the output. See
[Engine semantics](engine-semantics.md#hit-policies).

## Authoring guidance

- **Order is meaning under `:first`.** Put specific rules before
  general ones, and the `{}` default last.
- **Version every deployed change.** The decision log pins
  `:version`; replay against a different version is reported, which
  is how you prove which rules produced a past decision.
- **Name rules for the explanation.** Rule ids are what an operator
  reads when explaining an outcome: `:prime`, `:manual-review`, not
  `:r7`.
- **Validate before you ship:** `rules.com validate your-rules.edn`
  (see [CLI reference](cli-reference.md)).
- Keep rule sets in version control. EDN diffs are the review
  surface until the review workflow (phase 2) lands.
