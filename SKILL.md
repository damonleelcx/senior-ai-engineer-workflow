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

4. **Engineer the prompt _and the context_** — Structure, examples, output format,
   and grounding, iterated against the eval harness one variable at a time. For
   anything multi-step, this widens into **context engineering** — curating the
   whole window as state over the trajectory.
   → [references/prompt-engineering.md](references/prompt-engineering.md) ·
   [references/context-engineering.md](references/context-engineering.md)

5. **Add retrieval (if the task needs external knowledge)** — Chunking,
   embeddings, retrieval quality, and grounding. Measure retrieval separately
   from generation. → [references/rag.md](references/rag.md)

6. **Add agency (only if the task needs tools/multi-step)** — Whether to build an
   agent and how much autonomy to grant. The *craft* of building one well lives in
   the four agentic disciplines below: **harness engineering** (the tools and
   scaffolding), **loop engineering** (the control cycle and stopping conditions),
   and **memory engineering** (durable state across turns/sessions), on top of the
   context engineering from phase 4.
   → [references/agents.md](references/agents.md) ·
   [references/harness-engineering.md](references/harness-engineering.md) ·
   [references/loop-engineering.md](references/loop-engineering.md) ·
   [references/memory.md](references/memory.md)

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

## The four agentic disciplines (the modern core)

The numbered phases give the *order of work*. But for any system beyond a single
prompt — and above all for agents — the depth is in four cross-cutting crafts.
This is where a 2026 senior AI engineer actually spends their time; prompt
wording is a small part of it. They apply mostly during phases 4–6, but they
govern quality, cost, and reliability across the whole system.

- **Context engineering** — curate *everything the model sees at each step*
  (system prompt, tools, history, retrieved data, tool results, memory), and
  manage that window as evolving state over a long trajectory. The context window
  is a scarce attention budget; the goal is the smallest high-signal set of tokens
  that gets the job done, plus techniques (compaction, external memory, just-in-
  time retrieval, sub-agent isolation) for tasks that outgrow one window. This is
  the successor to prompt engineering as the unit of work.
  → [references/context-engineering.md](references/context-engineering.md)

- **Harness engineering** — the scaffolding that turns a raw model into an agent:
  tool design, the execution environment, how tool results are formatted back
  (feedback engineering), orchestration across sub-agents, and built-in
  reliability. The model sets the ceiling; the harness determines how much of it
  you reach. A better tool or a clearer error message often beats any prompt tweak.
  → [references/harness-engineering.md](references/harness-engineering.md)

- **Loop engineering** — the control cycle the agent runs (gather → decide → act →
  observe → **verify** → check), and especially **how it stops**: stopping
  conditions, verification-in-the-loop (generation separated from checking),
  stall/no-progress detection, budget bounds, and recovery/backtracking. This is
  what separates an agent that reliably converges from one that burns money
  wandering toward a plausible-but-wrong answer.
  → [references/loop-engineering.md](references/loop-engineering.md)

- **Memory engineering** — the persistent state that lives *outside* the window and
  survives across turns, sessions, and tasks (a user's preferences, a decision made
  200 steps ago, a lesson from a prior run). Engineer the full lifecycle — write
  selectively, retrieve relevantly, update, forget — scope it safely (no cross-user
  leakage), consolidate it periodically, and measure that it actually helps. This
  is what lets an agent be coherent over time and improve with experience, rather
  than start amnesiac every session.
  → [references/memory.md](references/memory.md)

They interlock: the **loop** decides *when* to act, verify, compact, and write to
memory; the **harness** provides the tools and environment each step runs in;
**memory** is the durable store outside the window; and **context engineering**
governs *what the model sees* on every pass — including which memories get pulled
back in. Weak in any one and the others can't save the system — and none of them
can be tuned by feel, so they are all measured against the phase-3 eval harness.

## How to apply this skill in practice

- **Greenfield "build an AI feature"** → walk phases 1→10 in order. Do not write
  the prompt (phase 4) before the eval harness (phase 3) exists.
- **"Improve quality / fix wrong outputs"** → jump to phase 3. If evals exist,
  run them to localize the failure (retrieval? prompt? model?). If they don't,
  build a minimal eval set from the failing examples first, then optimize.
- **"My agent is slow / expensive / wanders / gets stuck"** → this is loop and
  context engineering, not prompt wording. Check stopping conditions and
  verification (loop-engineering.md), tool/feedback quality (harness-
  engineering.md), and window bloat/rot (context-engineering.md).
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
- Stuffing the context window with everything that might help → more tokens dilute
  attention, invite context rot, and cost more. Curate the smallest high-signal
  set. (context engineering)
- Blaming the prompt for a bad tool or a noisy tool result → fix the harness. A
  clearer tool description or an actionable error message often beats any prompt
  edit. (harness engineering)
- An agent loop with no verification step and no stall/stop conditions → it
  produces plausible-but-wrong output and burns budget wandering. Add a verifier
  that can reject, and real stopping conditions. (loop engineering)
- Append-only memory that never updates or forgets → it bloats, surfaces stale or
  contradictory "facts," and can leak across users. Engineer write/retrieve/update/
  forget and scope it. (memory engineering)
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
