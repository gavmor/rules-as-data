# Review, release, and monitoring dashboard

Phase 2 remainder: the governance loop around a rule change, and the
monitoring view over what the rules actually did.

## Review and release workflow

A registry EDN file tracks every rule-set version through its lifecycle:

```
propose ──> in-review ──approve──> approved ──release──> active
                │                                            │
                └── author cannot approve own change         └── rollback
                                                                 to previous
```

- **Sign-off separation is enforced by the engine**, not by convention:
  `approve` rejects the author approving their own proposal.
- **Release requires approval.** An in-review version cannot go active.
- **Rollback** re-activates the previously released version and records
  who did it. Every transition appends to the version's `:history`.

```console
$ ./rules.com propose registry.edn examples/energy-assistance.edn june
:energy-assistance v1 in-review (author june)
$ ./rules.com approve registry.edn energy-assistance 1 june
sign-off separation: author june cannot approve their own change
$ ./rules.com approve registry.edn energy-assistance 1 dan
:energy-assistance v1 approved by dan
$ ./rules.com release registry.edn energy-assistance 1 dan
:energy-assistance v1 released by dan
$ ./rules.com propose registry.edn examples/energy-assistance-v2.edn june
$ ./rules.com approve registry.edn energy-assistance 2 dan
$ ./rules.com release registry.edn energy-assistance 2 dan
:energy-assistance v2 released by dan (was v1)
$ ./rules.com status registry.edn
active: :energy-assistance v2 (previous v1)
:energy-assistance v1 released author june approver dan
:energy-assistance v2 released author june approver dan
$ ./rules.com rollback registry.edn energy-assistance dan
:energy-assistance rolled back v2 -> v1 by dan
```

The intended flow pairs this with the simulation lab: propose v2, run
`shadow`/`impact` against saved cases and the decision log, attach that
output to the review, approve, release. The registry is plain EDN —
diffable, committable, auditable in git alongside the rule sets.

Honest limits: actor names are asserted, not authenticated (this is a
desktop tool; identity belongs to whatever system wraps it), and staged
rollout is version-level (active/previous), not percentage traffic
splitting.

## Monitoring dashboard

Aggregates over the append-only decision log — volume by decision, by
fired rule, by rule-set version, and error rate:

```console
$ ./rules.com dashboard decisions.edn
decisions: 8  errors: 0  error-rate: 0.0
by decision:
  :partial-grant 3
  :ineligible 2
  :full-grant 1
  :crisis-grant 1
  :manual-review 1
by fired rule:
  :partial 3
  :default 2
  ...
by version:
  :energy-assistance v1 8
```

The studio has the same view: **Refresh dashboard** under "monitoring
dashboard" summarizes the loaded decision log in place.

Use it to spot the things tables hide: a rule that never fires
(coverage drift), a decision mix shifting after a release, error rate
creeping up from malformed inputs. Pair with `impact` before a release
and `dashboard` after it — predicted vs. actual.
