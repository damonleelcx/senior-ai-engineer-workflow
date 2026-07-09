# LLM-as-judge rubric (reusable template)

Use for open-ended quality where programmatic grading can't capture correctness
(helpfulness, tone, groundedness, coherence). (Phase 3)

**Reliability rules baked into the design below:**
- Explicit, concrete rubric per score level (vague rubrics → noisy scores).
- Ask for reasoning **before** the score.
- Prefer low-cardinality / binary judgments; prefer **pairwise** when comparing.
- Use a **strong** model as judge, even if production uses a cheaper one.
- **Validate** the judge against your own labels on a sample before trusting it.

---

## Absolute scoring prompt

```
You are a strict evaluator. Score the RESPONSE against the CRITERIA. Be
consistent and objective. Judge only what is asked; ignore style unless the
criteria mention it.

[TASK]
{the original task the response was trying to accomplish}

[INPUT]
{the input given to the system}

[CONTEXT]           # include for RAG/groundedness; omit otherwise
{the retrieved context the response was supposed to rely on}

[RESPONSE]
{the model output being judged}

[CRITERIA]
Score from 1 to 5 on {dimension, e.g. "groundedness"}:
- 5: {concrete description of an excellent response}
- 4: {concrete description}
- 3: {concrete description of a borderline response}
- 2: {concrete description}
- 1: {concrete description of a clearly bad response}

First, in 1-3 sentences, reason about how the response meets or misses the
criteria, citing specifics. Then output your verdict.

Respond as JSON only:
{"reasoning": "<your reasoning>", "score": <integer 1-5>}
```

## Binary groundedness prompt (more reliable than a 1–5 scale)

```
Determine whether every factual claim in the RESPONSE is supported by the
CONTEXT. If any claim is not supported by the context, it is NOT grounded.

[CONTEXT]
{retrieved context}

[RESPONSE]
{model output}

Reason briefly, then answer. JSON only:
{"reasoning": "<...>", "grounded": true | false,
 "unsupported_claims": ["<claim>", ...]}
```

## Pairwise comparison prompt (best for A/B'ing two versions)

```
Two responses answer the same input. Decide which better satisfies the CRITERIA.
Avoid position bias: judge on merit, not order. If truly equal, say "tie".

[INPUT]
{input}

[CRITERIA]
{what "better" means for this task}

[RESPONSE A]
{output A}

[RESPONSE B]
{output B}

Reason briefly, then answer. JSON only:
{"reasoning": "<...>", "winner": "A" | "B" | "tie"}
```

---

## Validating the judge (do this before you rely on it)
1. Hand-label ~20 responses yourself (the ground truth).
2. Run the judge on the same 20.
3. Compare: agreement should be high. If not, tighten the rubric, add examples of
   each score level, or switch to binary/pairwise — then re-check.
4. Re-validate whenever you change the judge model or rubric.

An unvalidated judge is just another unmeasured component in your system.
