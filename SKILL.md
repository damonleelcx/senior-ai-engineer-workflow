---
name: senior-ai-engineer-workflow
description: >-
  A disciplined, end-to-end workflow for shipping production LLM/AI features the
  way a senior AI engineer would — scoping requirements, designing the system,
  building an evaluation harness BEFORE the implementation, iterating on prompts,
  RAG, and agents against evals, then instrumenting observability, testing, cost
  controls, and a safe rollout. Use this whenever the task is to design, build,
  debug, review, or improve an AI feature powered by an LLM (chatbots, agents,
  RAG pipelines, extraction/classification, summarization, tool-use systems, or
  LLM-as-judge). Triggers include "build an AI feature", "add an LLM to",
  "improve prompt/agent/RAG quality", "why is my model output wrong", "evaluate
  my LLM app", or "productionize this AI prototype".
---

# Senior AI Engineer Workflow

## What this skill is

A senior AI engineer does not open a prompt file and start tweaking. They treat
an LLM feature as a **probabilistic system that must be measured**, and they work
in a fixed order that front-loads the decisions that are expensive to change
later. This skill encodes that order and links to detailed playbooks for each
phase.

The single most important idea: **you cannot improve what you cannot measure.**
Build the eval harness before you optimize the prompt. Everything else follows.

## The core principle: evals before optimization

Amateur loop: change prompt → eyeball one output → "looks better" → ship.
Senior loop: build eval set → measure baseline → change one thing → re-run eval →
keep it only if the number went up → repeat.

If the user asks you to "make the prompt better" and there is no way to score
outputs, your **first** job is to create that scoring mechanism, not to touch the
prompt. See [references/evaluation.md](references/evaluation.md).

## The workflow (follow in order)

Work top-to-bottom. Skipping a phase is a deliberate decision, not a default.
Each phase links to a detailed playbook — read it before doing that phase's work.

1. **Frame the problem** — Is an LLM even the right tool? Define the task,
   success criteria, latency/cost/accuracy budget, and failure modes you cannot
   tolerate. → [references/requirements.md](references/requirements.md)

2. **Design the system** — Choose the pattern (single prompt · workflow · agent ·
   RAG), the model tier, the data flow, and the human/guardrail boundaries before
   writing code. → [references/system-design.md](references/system-design.md)

3. **Build the eval harness FIRST** — Assemble a representative dataset, define
   graders (exact-match, rubric, LLM-as-judge), and measure a baseline. Nothing
   downstream is trustworthy without this. → [references/evaluation.md](references/evaluation.md)

4. **Engineer the prompt** — Structure, examples, output format, and grounding —
   iterated against the eval harness, one variable at a time.
   → [references/prompt-engineering.md](references/prompt-engineering.md)

5. **Add retrieval (if the task needs external knowledge)** — Chunking,
   embeddings, retrieval quality, and grounding. Measure retrieval separately
   from generation. → [references/rag.md](references/rag.md)

6. **Add agency (only if the task needs tools/multi-step)** — Tool design, the
   agent loop, control vs. autonomy, and stopping conditions.
   → [references/agents.md](references/agents.md)

7. **Instrument observability** — Trace every LLM call: inputs, outputs, tokens,
   latency, cost, tool calls, and errors. You cannot debug production blind.
   → [references/observability.md](references/observability.md)

8. **Test & harden** — Deterministic tests around the non-deterministic core,
   regression evals in CI, and adversarial / jailbreak / prompt-injection checks.
   → [references/testing.md](references/testing.md)

9. **Control cost & latency** — Model tiering, caching, batching, streaming, and
   token budgets. → [references/cost-and-performance.md](references/cost-and-performance.md)

10. **Ship safely** — Canary/shadow rollout, guardrails, kill switch, and a
    feedback loop that feeds new failures back into the eval set (phase 3).
    → [references/deployment.md](references/deployment.md)

The loop never truly ends: production failures become new eval cases, and you
re-enter at phase 3. The eval set is the living memory of the system.

## How to apply this skill in practice

- **Greenfield "build an AI feature"** → walk phases 1→10 in order. Do not write
  the prompt (phase 4) before the eval harness (phase 3) exists.
- **"Improve quality / fix wrong outputs"** → jump to phase 3. If evals exist,
  run them to localize the failure (retrieval? prompt? model?). If they don't,
  build a minimal eval set from the failing examples first, then optimize.
- **"Productionize this prototype"** → phases 7→10 are usually the gap. Audit
  observability, testing, cost, and rollout safety.
- **"Review this AI code"** → use the checklist in
  [references/review-checklist.md](references/review-checklist.md).

## Anti-patterns to catch and call out

These are the mistakes that separate a demo from a product. If you see the user
(or existing code) doing one, name it and steer to the right phase.

- Tuning prompts with no eval set → "How will we know this is better? Let's build
  a scoring harness first." (phase 3)
- Reaching for an autonomous agent when a fixed workflow would do → agents add
  latency, cost, and failure surface. Prefer the simplest pattern that passes
  evals. (phase 2)
- Trusting a single hand-picked example ("it worked when I tried it") → a sample
  of one is not a measurement. (phase 3)
- Retrieval and generation graded together → you can't tell whether the model or
  the retriever failed. Measure them separately. (phase 5)
- No cost/latency budget → "unbounded agent, GPT-tier model on every call" is how
  a feature dies in finance review. (phase 9)
- Shipping without a kill switch or output guardrails → an LLM in production
  needs a way to be turned off and a boundary on what it can emit. (phase 10)
- Prompt injection / tool-use security treated as an afterthought → any system
  that puts untrusted text near tools is an injection target. (phase 8)

## Templates

Ready-to-copy starting points live in `templates/`:

- [templates/prd-template.md](templates/prd-template.md) — one-page AI feature spec (phase 1)
- [templates/design-doc-template.md](templates/design-doc-template.md) — system design doc (phase 2)
- [templates/eval_harness.py](templates/eval_harness.py) — minimal, dependency-light eval runner (phase 3)
- [templates/llm_judge_prompt.md](templates/llm_judge_prompt.md) — reusable LLM-as-judge rubric (phase 3)

## Model & provider note

When the implementation uses Claude / the Anthropic API, load the `claude-api`
skill for current model IDs, pricing, and parameters rather than answering from
memory. Default to the latest capable models. If another provider is specified
(OpenAI, Gemini, etc.), the workflow is identical — only the SDK calls differ.
