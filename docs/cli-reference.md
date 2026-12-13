# CLI reference

`rules.com` is the command-line face of the engine: validate rule
sets, evaluate inputs, replay decision logs. It is the integration
surface for scripts and batch jobs until a service API exists
(later phase).

```
rules validate <ruleset.edn>
rules eval     <ruleset.edn> <input.edn> [log.edn]
rules replay   <ruleset.edn> <log.edn>
rules sim      <ruleset.edn> <cases.edn>
rules shadow   <a.edn> <b.edn> <cases.edn>
rules what-if  <ruleset.edn> <input.edn> <field> <v1,v2,...>
rules impact   <proposed.edn> <log.edn>
rules step     <ruleset.edn> <input.edn>
```

The last five are the simulation lab; see
[Simulation lab](simulation-lab.md).

With no (or an unknown) command it prints usage. All files are EDN.

## validate

Checks a rule set structurally (see
[Engine semantics](engine-semantics.md#validation)):

```sh
$ ./rules.com validate examples/loan-approval.edn
:loan-approval v 3 valid
```

An invalid set prints `INVALID:` followed by the error list, e.g.
unknown operators or conditions on undeclared inputs.

## eval

Evaluates an input map against a rule set and prints the full
explanation. With the optional third argument, the decision is
appended to that log file (created if absent) and its id printed:

```sh
$ echo '{:age 40 :income 90000 :employed true :debt-ratio 0.2}' > input.edn
$ ./rules.com eval examples/loan-approval.edn input.edn decisions.edn
FIRED :prime  [:age :>= 18 (actual 40), :income :>= 80000 (actual 90000), :employed := true (actual true), :debt-ratio :< 0.3 (actual 0.2)]
FIRED :standard  [:age :>= 18 (actual 40), :income :>= 30000 (actual 90000), :employed := true (actual true), :debt-ratio :< 0.45 (actual 0.2)]
FIRED :review  [:age :>= 18 (actual 40), :income :>= 20000 (actual 90000)]
FIRED :default
output: {:decision :approve, :rate 4.9}  fired: [:prime]
logged d-1797098671-1 -> decisions.edn
```

Without the log argument, nothing is recorded — evaluation is pure.
Evaluation errors (invalid rule set, `:unique` violation) print as
an `error:` line and are recorded in the log entry if logging.

Batch use is shell-level: loop `eval` over input files, or append
many decisions to one log and audit with `replay`.

## replay

Re-runs every logged decision against the given rule set and reports
whether each reproduces its logged output and fired rules:

```sh
$ ./rules.com replay examples/loan-approval.edn decisions.edn
d-1797098671-1 reproduces
```

If the rule set's `:version` differs from the version recorded in an
entry, that is reported inline — replaying old decisions against new
rules is exactly how you measure a rule change's blast radius:

```
d-1797098671-1 DIFFERS (logged v3, replayed v4)
```

`DIFFERS` means output or fired rules changed. See
[Audit and replay](audit-and-replay.md) for the log format and
guarantees.

## Exit behavior and errors

- Usage errors print usage text.
- Missing/unreadable rule-set or input files surface as runtime
  errors (the CLI does not yet wrap them in friendly messages).
- A missing log file in `replay` reads as an empty log (no output).
- Decision-level problems (invalid rules, hit-policy violations) are
  data in the output, not process failures — see
  [Engine semantics](engine-semantics.md#errors).
