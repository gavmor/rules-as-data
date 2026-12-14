# User personas across verticals

Seven fictional personas, each with a shipped, verified example rule set.
The pattern is the same everywhere: policy as data, saved cases as
regression tests, shadow comparison before a change ships, replay when
someone appeals. What changes is the vocabulary and who signs off.

| Persona | Vertical | Role | Rule set | Cases |
|---|---|---|---|---|
| June | Public benefits | County energy-assistance policy analyst | `examples/energy-assistance.edn` | `examples/households.edn` (8/8) |
| Daniel | Consumer lending | Credit-policy owner, small lender | `examples/loan-approval.edn` | `examples/cases.edn` (8/8) |
| Priya | Insurance | Claims operations lead | `examples/claims-triage.edn` | `examples/claims-cases.edn` (6/6) |
| Rosa | Healthcare | Utilization-review nurse manager | `examples/prior-auth.edn` | `examples/prior-auth-cases.edn` (6/6) |
| Tom | Logistics | Shipping operations manager | `examples/carrier-selection.edn` | `examples/carrier-cases.edn` (6/6) |
| Aiko | Marketplace / retail | Marketplace policy manager | `examples/marketplace-returns.edn` | `examples/returns-cases.edn` (6/6) |
| Lena | Fintech / compliance | KYC onboarding lead | `examples/kyc-onboarding.edn` | `examples/kyc-cases.edn` (6/6) |

## June — public benefits
Goal: heating grants to the right households before winter, provably
fair. Obstacle: rules in a PDF memo, appeals reconstructed from email.
Killer feature: shadow comparison names who flips when caps change;
the what-if sweep makes the benefit cliff visible.

## Daniel — consumer lending
Goal: consistent credit policy a regulator can re-run. Obstacle:
guidelines in a wiki, exceptions in loan officers' heads. Killer
feature: impact replay over the decision log before a guideline ships.
Honest limit: real credit is scorecards/ML; tables own the policy
envelope around the score.

## Priya — insurance claims
Goal: fast-track small loyal claims, route injury and large loss to
the right adjuster, send fraud signals to SIU. Obstacle: triage rules
buried in the claims platform vendor's config. Killer feature:
coverage report — which rules never fire on real claim mix.

## Rosa — healthcare prior authorization
Goal: approve guideline-met care fast, step therapy where required,
peer-to-peer only for the expensive tail. Obstacle: criteria PDFs
reinterpreted per reviewer. Killer feature: replay for provider
appeals, with the exact rule version that decided.

## Tom — logistics
Goal: cheapest carrier that still meets hazmat, weight, value, and
deadline constraints. Obstacle: rate-card logic in a spreadsheet only
Tom understands. Killer feature: what-if on weight/value to find
where carrier choice flips.

## Aiko — marketplace returns
Goal: generous returns that don't invite abuse; seller-fault always
made whole. Obstacle: policy exceptions negotiated in support macros.
Killer feature: shadow a window change (30→45 days) against saved
return cases before announcing it.

## Lena — KYC onboarding
Goal: approve ordinary customers instantly, escalate sanctions, EDD,
and high-volume accounts. Obstacle: compliance rules split between
vendor settings and a procedures manual. Killer feature:
sign-off separation — compliance proposes, a second officer approves,
rollback if a threshold misfires.

Run any of them:

    rules sim examples/claims-triage.edn examples/claims-cases.edn

## Why these verticals (2026 growth research, 2026-12-14)

- BRMS market ~$2.5-2.7B in 2025/26, ~9-10% CAGR; BFSI is the
  largest end user (~34-38%), healthcare the fastest-growing
  (~10-11% CAGR), then retail/e-commerce, telecom/IT, government.
  Top applications: credit risk, compliance, claims, retention.
- AI automation is the broader wave ($168B in 2026, ~25% CAGR);
  healthcare is its fastest-growing end use, specifically claims,
  prior authorization, and patient access. Vertical AI agents for
  healthcare/banking/insurance are the named pattern.
- Startup-sector growth leaders 2026: vertical AI, cybersecurity,
  robotics, defense tech, govtech (US govtech spend ~$357B in 2026).
- Fastest industry CAGRs 2026-33: blockchain, AI, battery storage,
  EVs, digital health, cybersecurity.

Coverage vs. growth: June (govtech/benefits), Daniel+Lena (BFSI),
Priya (insurance), Rosa (digital health/prior auth), Aiko (retail),
Tom (logistics) map onto the top BRMS end users. Gaps worth a
persona next: energy/utilities (battery/EV incentive eligibility),
cybersecurity (access/zero-trust policy), defense procurement
eligibility, telecom plan eligibility.
