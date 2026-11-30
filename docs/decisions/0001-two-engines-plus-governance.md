# 0001: Two engines plus a governance layer

- Status: Accepted
- Date: 2026-11-18

## Context

Lending rule sets accumulate decline rules, each added for a reason, often in a stressed period. Nobody measures what each rule costs today: how many good customers it turns away per bad one it stops.

## Decision

1. **Relaxation engine.** Audits existing rules. Prices each one (volume declined, risk of those declined, lost good customers), proposes relaxations (loosen a threshold, carve out a segment, turn a hard decline into a lower limit or a secured product), and tests them out of time.
2. **Discovery engine.** Alpha-mining style search for new rules: single conditions, then combinations, then formula-style expressions.
3. **Governance layer.** A risk appetite boundary the engines never cross, an evidence pack per proposal, a human approval step, challenger deployment, monitoring and an audit trail. Aligned to OSFI E-23.

Both engines share one scoring core: capture, false positives, lift, precision, minimum support, stability, holdout validation.

## Consequences

- Home Credit ships no bank decline rules, so the relaxation engine needs a transparent baseline policy to audit (roadmap 1.5).
- Declined applicants have no outcomes; reject inference (roadmap 1.4) is required before relaxation results can be trusted.
