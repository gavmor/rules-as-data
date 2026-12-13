# Audit and replay

Every decision the studio or CLI records goes to an append-only EDN
log — one entry per line — carrying enough to reproduce and defend
the outcome later. Implementation: `src/rules/store.jank`.

## Log entry format

```clojure
{:id "d-1797098671-1"
 :at 1797098671
 :ruleset :loan-approval
 :version 3
 :input {:age 40 :income 90000 :employed true :debt-ratio 0.2}
 :output {:decision :approve :rate 4.9}
 :fired [:prime]
 :error nil}
```

| Field | Meaning |
|---|---|
| `:id` | `d-<epoch-seconds>-<counter>`; unique within a process run, sortable by time. |
| `:at` | Evaluation time, epoch seconds. The only nondeterministic field, and it never feeds evaluation. |
| `:ruleset` / `:version` | Which rules decided, pinned to the exact version. |
| `:input` | The input facts as evaluated. |
| `:output` / `:fired` / `:error` | The result, including failures (`:error` non-nil, `:output nil`). |

## Properties

- **Append-only by construction.** `append-decision` opens the log
  in append mode and writes one line; nothing in the codebase
  rewrites or truncates a log. (Immutability against tampering —
  signing, WORM storage, retention policy — is deployment concern,
  phase 2+; the format is ready for it.)
- **Self-contained.** An entry plus the rule set at the recorded
  version fully determines the decision. No database, no hidden
  state.
- **Human-readable.** EDN lines grep, diff, and stream like any log.
  A missing log file reads as empty, so first-run needs no setup.

## Replay

`replay` re-evaluates an entry's stored `:input` against a rule set
and compares output **and** fired rules:

```clojure
{:result <fresh evaluate result>
 :reproduces? <bool>
 :version-match? <bool>}
```

Because evaluation is deterministic
([Engine semantics](engine-semantics.md#determinism)), replaying
against the same rule version must reproduce exactly; a mismatch
means the rules changed or the log was altered. Replaying against a
*newer* version is the supported what-if: `DIFFERS (logged v3,
replayed v4)` enumerates precisely which past decisions a rule
change would have flipped — the core of impact analysis before
deployment.

Counterfactual replay (same decision, changed facts) is available by
editing an entry's `:input` in a copy of the log and replaying that;
a dedicated UI is part of the simulation lab (phase 2).

## Operational guidance

- Keep the rule-set files at every deployed `:version` (version
  control does this naturally). A log entry without its rule version
  is evidence without the law it was decided under.
- One log per environment/purpose (`decisions.edn` by default in the
  studio working directory; CLI takes the path explicitly).
- Back up logs like records, not like caches: they are the audit
  trail the spec's compliance persona defends decisions from.
- Search is currently `grep` over EDN lines (by id, rule set,
  version, output). Indexed decision lookup is phase 2.
