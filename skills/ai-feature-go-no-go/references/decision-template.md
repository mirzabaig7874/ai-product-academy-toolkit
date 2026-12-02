# AI launch review

Feature/version | Scope | Date | Decision owner

## Recommendation
GO / CONDITIONAL GO / LIMITED PILOT / NO-GO / INSUFFICIENT EVIDENCE
Rationale, confidence and limitations. Human approval required.

## Evidence inventory
| Evidence ID | Source/version | Sample/slice | Limitations |
|---|---|---|---|

## Gates
Set and approve thresholds before reviewing results. Record the metric definition, cohort/window and owner; label a missing or unapproved threshold or result **unknown/unapproved**, not pass. For P95 latency, define the end-to-end response boundary, traffic conditions and measurement window. For cost per successful task, define successful task, included cost components (for example model, retrieval and tool costs), cohort and denominator; use the same scope when comparing options.

| Gate | Agreed threshold / approval | Observed result, cohort and uncertainty | Pass/fail/unknown | Owner |
|---|---|---|---|---|
| User value / baseline | [ ] | [ ] | [ ] | [ ] |
| Primary task success / quality | [ ] | [ ] | [ ] | [ ] |
| Severe or critical failures | [ ] | [ ] | [ ] | [ ] |
| Important user segments | [ ] | [ ] | [ ] | [ ] |
| Tool/action permissions | [ ] | [ ] | [ ] | [ ] |
| Failure fallback / handoff | [ ] | [ ] | [ ] | [ ] |
| Privacy and security checks | [ ] | [ ] | [ ] | [ ] |
| P95 end-to-end response latency | [ ] | [ ] | [ ] | [ ] |
| Cost per successful task | [ ] | [ ] | [ ] | [ ] |
| Production monitoring + rollback | [ ] | [ ] | [ ] | [ ] |

## Quality versus cost trade-off
Compare options on the same representative cohort and task-success definition. Include quality, P95 latency and cost per successful task, with sample size/uncertainty and relevant slices. Explain which option best meets the agreed quality and operational gates; do not treat lower cost as a win if quality, safety or slice gates fail.

| Option / version | Quality result and uncertainty | P95 latency and threshold | Cost per successful task and threshold | Trade-off / gate impact |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

## Worst-output review
| ID | Expected vs observed | Failure category | Severity | Slice | Detectability/recovery | Mitigation/test | Disposition |
|---|---|---|---|---|---|---|---|
Disposition: acceptable / verified guardrail / blocker / unknown.

## Next actions
| Priority | Action/test | Acceptance evidence | Owner | Due date |
|---|---|---|---|---|

## Rollout and accountability
Scope, oversight, monitoring metrics, stop/rollback triggers, rollback owner, residual risk, approvals and next review. Mark unknowns explicitly.
