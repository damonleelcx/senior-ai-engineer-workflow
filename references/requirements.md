# Phase 1 — Frame the problem

Before any code, answer these. Push back if the user cannot; a fuzzy spec is the
root cause of most failed AI projects.

## 1. Is an LLM the right tool?

An LLM is the right tool when the task involves **unstructured language,
open-ended reasoning, or the long tail of natural-language variation**. It is the
wrong tool when a deterministic solution exists.

Reach for something simpler first when:

- A regex, parser, or lookup table would be exact and cheap.
- The output must be 100% correct every time (billing math, auth, legal amounts).
- A traditional ML classifier on structured features would be cheaper and more
  reliable at scale.

If a deterministic component can handle 80% of cases, do that and route only the
hard 20% to the LLM. Hybrid systems beat pure-LLM systems on cost and reliability.

## 2. Define the task precisely

Write one or two sentences a stranger could act on:

> "Given a customer support email (free text, English, ≤2000 words), classify it
> into one of {billing, technical, account, other} and extract the order ID if
> present."

Name the **inputs** (type, size, language, source, trust level) and the
**outputs** (exact schema, allowed values, format).

## 3. Success criteria — make it measurable

For each dimension, state a target number, not an adjective:

| Dimension    | Bad ("good enough")      | Good (measurable)                          |
|--------------|--------------------------|--------------------------------------------|
| Accuracy     | "usually right"          | ≥95% exact-match on the labeled eval set    |
| Latency      | "fast"                   | p95 < 2s end-to-end                         |
| Cost         | "cheap"                  | < $0.01 per request at expected volume      |
| Groundedness | "no hallucinations"      | 0 unsupported claims on the citation rubric |

These numbers become the eval targets in phase 3. If the user won't commit to
numbers, propose defaults and let them veto — a stated target you can measure
beats a vibe you can't.

## 4. Failure modes — what you cannot tolerate

Enumerate the ways this can go wrong and rank them:

- **Unacceptable** (must be engineered out or guardrailed): leaking PII,
  emitting a wrong dollar amount, executing a destructive tool call, producing
  disallowed content.
- **Costly** (drive the eval metrics): wrong classification, hallucinated fact,
  missed extraction.
- **Annoying** (log and monitor): verbose output, wrong tone, minor format drift.

For every "unacceptable" failure, phase 10 needs a guardrail and phase 8 needs a
test. Note them now.

## 5. Budgets and constraints

- **Latency budget** — interactive (<1s ideal, streaming helps) vs. batch
  (seconds-to-minutes acceptable). Drives model tier and whether you can afford
  a multi-step agent.
- **Cost budget** — per-request and per-month at expected volume. Drives model
  tiering and caching (phase 9).
- **Privacy / compliance** — can data leave your infrastructure? Any PII, PHI, or
  regulated data? Determines provider choice and whether you can log raw
  inputs/outputs (affects phase 7).
- **Volume** — requests/day now and projected. Determines whether batch APIs,
  caching, and rate limits matter.

## Deliverable

Fill in [templates/prd-template.md](../templates/prd-template.md). It should fit
on one page. If it doesn't, the scope is too big — split it.

**Exit criterion:** you can state the task, the numeric success targets, the
unacceptable failure modes, and the budgets. Only then proceed to phase 2.
