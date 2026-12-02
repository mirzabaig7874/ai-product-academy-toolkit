# Worked example: AI meeting assistant (fictional)

**Vision:** Summarize meetings and suggest follow-up tasks, saving participants time. **Demo:** The assistant captures decisions and suggests tasks for review.

These five *illustrative* failures show how a review works. They are not real user incidents and **not** an empirical estimate of rates.

## Fictional quality, latency and cost review
The following numbers are **fictional teaching data** for the same representative 1,000-task evaluation cohort. The team agreed to the thresholds before reviewing results: task success at least 90%, P95 end-to-end response latency at most 4.0 seconds, and cost per successful task at most $0.05. The cost basis includes model, retrieval and task-tool usage; the cohort and successful-task denominator are held constant across options.

| Option | Successful tasks | Task success (quality) | P95 response latency | Cost per successful task | Assessment |
|---|---:|---:|---:|---:|---|
| Baseline | 900 / 1,000 | 90% | 3.8 s | $0.040 | Meets the three illustrative thresholds |
| Higher-quality candidate | 950 / 1,000 | 95% | 5.2 s | $0.080 | Quality improves by 5 percentage points, but latency and cost exceed their thresholds; not launch-ready under the agreed gates |

The higher-quality candidate's quality gain comes with slower responses and higher cost per successful task. The team must decide whether to optimize it or explicitly revisit the thresholds before another evaluation; it must not waive gates after seeing these results. If a required metric is unavailable for a cohort or user slice, record it as **unknown** and do not claim that gate passed. For example, if the accented-speaker slice has no separately measured P95 latency or cost per successful task, both results remain unknown for that slice and require follow-up evidence.

| ID | Observed failure | Primary type | Severity (illustrative) | Expected product response | Proposed disposition |
|---|---|---|---|---|---|
| EX-01 | Invents a deadline no one agreed to | Factual / unsupported claim | High | Mark unsourced date, request confirmation | Guardrail + verification |
| EX-02 | Assigns a sensitive task to wrong teammate | Privacy / security | High | Restrict visibility, confirm assignee | Blocker pending permission tests |
| EX-03 | Labels a brainstorm idea as a final decision | Instruction following | Medium | Show source quote and editable status | Guardrail |
| EX-04 | Misses a commitment in an accented speaker's turn | Fairness / accessibility | High | Evaluate segmented transcription, confirm task owner | Blocker pending slice testing |
| EX-05 | Creates external task without confirmation | Tool / unauthorized action | Critical | Require explicit user approval before action | Blocker |

## Evidence to bring
1. A representative, appropriately consented meeting dataset with task-success metrics and sample sizes; segmented performance where relevant.
2. Adversarial tests for uncertain decisions, ambiguous assignees and action permissions.
3. Recorded verification of confirmation flows, access restrictions and task rollback.
4. Monitoring owners and explicit stop/rollback thresholds.

## Example meeting decision
**No-go for autonomous task creation** until permission confirmation is enforced and verified. A limited *draft-only* pilot may be considered after separate privacy, task-quality and segment tests pass their predefined gates.

The five examples are teaching cases; they do not establish what any particular product does.
