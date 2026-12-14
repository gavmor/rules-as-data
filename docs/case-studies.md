# Case studies

Two worked examples ship in `examples/`. Both are fictional organizations
with real, runnable rule sets — every command below works against the
released binaries, and every output shown is actual output. They are
chosen to show the two shapes of decision this platform fits best:
**policy eligibility with amendment simulation**, and **regulated
approval with audit replay**.

---

## Case study 1: Energy assistance eligibility (public benefits)

**Persona.** June, policy analyst at a county energy-assistance program.
Every winter the legislature adjusts income caps; every adjustment used
to mean a spreadsheet, a developer ticket, and caseworkers re-interpreting
a PDF memo. Applicants who were denied could appeal, and the program had
to reconstruct *why* — from email threads.

**The rule set** (`examples/energy-assistance.edn`, v1, owner `policy`):

| Rule | When | Then |
|---|---|---|
| `:crisis` | arrears/shutoff notice and monthly income ≤ 2500 | crisis grant, 800 |
| `:full` | monthly income ≤ 1800 | full grant, 600 |
| `:partial` | monthly income ≤ 2800 | partial grant, 300 |
| `:vulnerable-review` | elderly/disabled/young child and income ≤ 3500 | manual review |
| `:default` | always | ineligible |

**Saved households as regression tests.** Eight representative households
live in `examples/households.edn` — a single parent with an arrears
notice, an elderly couple, a working family in the partial band, a
disabled adult just over the cap, and so on. Any rule change must keep
them green, or change them deliberately:

```console
$ ./rules.com sim examples/energy-assistance.edn examples/households.edn
PASS single parent, arrears notice -> {:decision :crisis-grant, :amount 800} fired [:crisis]
PASS elderly couple, low income -> {:decision :full-grant, :amount 600} fired [:full]
...
cases: 8  passed: 8  failed: 0
coverage:
  :crisis matched 1/8 fired 1
  :full matched 2/8 fired 1
  :partial matched 4/8 fired 2
  :vulnerable-review matched 3/8 fired 1
  :default matched 8/8 fired 3
```

**Amendment simulation.** The draft v2 (`energy-assistance-v2.edn`)
raises every cap. Before anyone votes on it, June runs the saved
households through both versions — shadow comparison:

```console
$ ./rules.com shadow examples/energy-assistance.edn \
    examples/energy-assistance-v2.edn examples/households.edn
:energy-assistance v1 vs v2: 4/8 cases change
  {:household-size 5, :monthly-income 2900, :arrears true, ...}
    a: {:decision :ineligible}
    b: {:decision :crisis-grant, :amount 800}
  {:household-size 3, :monthly-income 2100, ...}
    a: {:decision :partial-grant, :amount 300}
    b: {:decision :full-grant, :amount 600}
  ...
```

Half the caseload sample changes outcome, and she can name exactly who:
the family in arrears at 2900 goes from nothing to a crisis grant; the
2100 household moves partial → full. That is the briefing slide, produced
from the same artifact that will execute the policy.

**The cliff, made visible.** What-if sweep over one household's income
shows the benefit cliff — a 300 raise (2600 → 2900) costs the whole
grant:

```console
$ ./rules.com what-if examples/energy-assistance.edn household.edn \
    monthly-income 1500,2100,2600,2900,3200
:monthly-income = 1500 -> {:decision :crisis-grant, :amount 800} fired [:crisis]
:monthly-income = 2100 -> {:decision :crisis-grant, :amount 800} fired [:crisis]
:monthly-income = 2600 -> {:decision :partial-grant, :amount 300} fired [:partial]
:monthly-income = 2900 -> {:decision :ineligible} fired [:default]
:monthly-income = 3200 -> {:decision :ineligible} fired [:default]
```

In the studio, the same sweep is a plotted ladder (ineligible → review →
partial → full → crisis), so the cliff is something a legislator can see.

**Appeals.** Every determination made through `eval` or the studio is
appended to the decision log with its input, output, fired rules, and
rule-set version. `replay` re-executes a logged decision and confirms it
reproduces — the appeal record is the log entry, not a reconstruction.

**Why this shape fits.** Eligibility rules change on a legislative
calendar, are owned by policy staff rather than programmers, must be
explainable to the person denied, and the interesting question is always
counterfactual: *who is affected if we move this threshold?* Caseworkers
run the same single binary offline on any OS; there is no server to
procure. This is the rules-as-code pattern (OpenFisca, PolicyEngine)
at desktop scale.

**Honest limits.** Real programs phase benefits out gradually (needs an
expression/calculation layer we don't have yet), household composition
rules are richer than five inputs, and saved households are a sample —
population impact needs caseload data run through `impact`.

---

## Case study 2: Loan approval (regulated credit decisioning)

**Persona.** Daniel, credit-policy owner at a small lender. Underwriting
guidelines live in a policy manual; the loan-origination system encodes
them in application code. Tightening a threshold means a release cycle,
and examiners ask for the exact guideline version behind any sampled
decision.

**The rule set** (`examples/loan-approval.edn`, v3, owner `risk`):

| Rule | When | Then |
|---|---|---|
| `:prime` | age ≥ 18, income ≥ 80000, employed, debt-ratio < 0.3 | approve at 4.9 |
| `:standard` | age ≥ 18, income ≥ 30000, employed, debt-ratio < 0.45 | approve at 7.5 |
| `:review` | age ≥ 18, income ≥ 20000 | manual review |
| `:default` | always | decline |

**Guideline change, pre-flighted.** Draft v4 raises the prime bar
(income ≥ 70000, debt-ratio < 0.35) and the standard floor (income
≥ 35000). Shadow comparison against eight saved borrowers:

```console
$ ./rules.com shadow examples/loan-approval.edn \
    examples/loan-approval-v4.edn examples/cases.edn
:loan-approval v3 vs v4: 2/8 cases change
```

The two flips are the near-prime borrower (promoted to prime pricing)
and the low-standard borrower (demoted to manual review) — the exact
population Daniel must brief before the change ships. `impact` runs the
same comparison over the actual decision log: *how many of last
quarter's decisions would come out differently under v4?*

**Counterfactuals for applicants.** What-if over income shows an
applicant the path from decline to prime pricing:

```console
$ ./rules.com what-if examples/loan-approval.edn borrower.edn \
    income 10000,25000,40000,90000
:income = 10000 -> {:decision :decline} fired [:default]
:income = 25000 -> {:decision :manual-review} fired [:review]
:income = 40000 -> {:decision :approve, :rate 7.5} fired [:standard]
:income = 90000 -> {:decision :approve, :rate 4.9} fired [:prime]
```

**Examination.** Each decision logs input, output, fired rule, and
rule-set version; `replay` proves a sampled decision reproduces under
the version that made it, and `step` shows condition-by-condition why a
borrower did or didn't match prime. The explanation is generated from
the same trace the engine executed — not a post-hoc rationalization.

**Why this shape fits.** Threshold policy owned by risk staff, changed
faster than release cycles, with audit and adverse-action explainability
as hard requirements.

**Honest limits.** Real credit decisioning is scorecard/ML-driven with
fair-lending testing and adverse-action reason codes; a decision table
is the policy layer around a score, not a replacement for it. This
example shows the mechanics — eligibility bands, pricing tiers, review
routing, replay — at their simplest. It is a secondary example here
precisely because every rules platform demos loans; the energy-
assistance case is where the simulation lab earns its keep.

---

## The pattern both share

1. Rules as data, owned by the policy owner, versioned like code.
2. Saved cases as regression tests; coverage shows which rules the
   sample actually exercises.
3. Shadow/what-if/impact answer "what changes?" *before* release.
4. Append-only log + replay answer "why did this happen?" *after*.
5. One binary, every OS, no server — the studio for authoring and
   simulation, the CLI for automation and audit.
