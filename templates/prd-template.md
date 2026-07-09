# AI Feature Spec — <feature name>

> One page. If it doesn't fit, the scope is too big — split it. (Phase 1)

## Problem & user
- **What problem, for whom:**
- **Why an LLM** (vs. a deterministic/cheaper approach; note any hybrid split):

## Task definition
- **One-sentence task:** Given `<input>`, produce `<output>`.
- **Inputs:** type / size limit / language / source / **trust level** (trusted vs.
  untrusted):
- **Outputs:** exact schema / allowed values / format:

## Success criteria (numbers, not adjectives)
| Dimension    | Target (measurable)          | How measured (grader)        |
|--------------|------------------------------|------------------------------|
| Accuracy     |                              |                              |
| Latency      | p95 <                        |                              |
| Cost         | < $ / request                |                              |
| Groundedness |                              |                              |
| <other>      |                              |                              |

## Failure modes
- **Unacceptable** (needs guardrail + test):
- **Costly** (drives eval metrics):
- **Annoying** (log & monitor):

## Constraints & budgets
- **Latency budget:** interactive / batch —
- **Cost budget:** per request / per month at expected volume —
- **Privacy / compliance:** data residency, PII/PHI, can inputs/outputs be logged?
- **Volume:** req/day now / projected —

## Out of scope
-

## Open questions
-
