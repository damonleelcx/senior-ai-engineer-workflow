# Phase 4 — Engineer the prompt

Now, and only now, do you touch the prompt — because now every change is scored
against the eval harness from phase 3. Prompt engineering without evals is
guessing; with evals it is optimization.

## The iteration discipline

```
baseline → change ONE variable → run eval → keep iff score improved → repeat
```

One variable at a time. Batching changes hides which one helped (or hurt). Keep a
short changelog of prompt version → score so you can revert.

## Anatomy of a strong prompt

Structure the prompt into clear, labeled sections. Order and clarity matter more
than clever wording.

1. **Role / task statement** — one crisp sentence on what the model is doing.
2. **Instructions** — the rules, constraints, and edge-case handling. Be
   specific and positive ("respond in valid JSON") over negative ("don't ramble").
3. **Context / grounding data** — retrieved documents, user data, examples of the
   domain. Clearly delimit it (XML tags, markdown headers, `---` fences) so the
   model knows data from instructions.
4. **Examples (few-shot)** — 1–5 input→output pairs covering the format and the
   tricky cases. Often the highest-leverage change you can make. Keep examples
   **out of** the eval set.
5. **Output format specification** — exactly what to emit. Show the schema. For
   structured output, prefer the provider's native structured-output / tool-call
   mechanism over "please return JSON."

## Techniques that move the numbers (roughly ordered by leverage)

- **Be explicit about the output format.** Ambiguity here causes most parse
  failures. Give a concrete template or schema.
- **Add few-shot examples.** Demonstrations teach format and edge-case handling
  better than prose instructions. Diversify them to cover the hard cases.
- **Give the model room to reason before answering** ("think step by step", or a
  scratchpad/`<thinking>` section) for tasks involving multi-step reasoning or
  math. Then extract the final answer. Costs tokens/latency — measure that it
  actually helps for *your* task; for simple classification it often doesn't.
- **Delimit inputs clearly.** Wrap user/retrieved content in tags so instructions
  can't be confused with data. This also hardens against prompt injection
  (phase 8).
- **Decompose** an overloaded prompt into a chain (phase 2, pattern #2). If one
  prompt is trying to do five things badly, split it.
- **Prefill / constrain the start of the response** where the provider supports
  it, to lock the format.
- **Tune sampling parameters.** Low temperature for deterministic/extraction/
  classification tasks; higher only when you want diversity (brainstorming). Treat
  temperature as a variable to eval, not a default.

## Grounding and hallucination control

If the task involves facts, the model must answer **from provided context, not
its own memory**:

- Instruct it to answer only from the supplied context and to say "I don't know"
  (or a defined fallback) when the context is insufficient. An explicit escape
  hatch dramatically cuts confident hallucination.
- Ask for **citations** (which source/span supports each claim) and grade
  groundedness in the eval (phase 3).
- Never rely on the model to "know" volatile facts (prices, dates, inventory) —
  supply them via context or tools.

## Managing the context window

- Put the most important instructions where the model attends best — clear
  structure and, for long contexts, key instructions near the top and a restated
  ask near the bottom.
- More context is not always better. Irrelevant retrieved text dilutes attention
  and costs tokens. Retrieval quality (phase 5) beats retrieval quantity.
- Watch total token count against your cost/latency budget (phase 9).

## Robustness

Test the prompt against messy real input, not just clean examples: empty input,
huge input, wrong language, off-topic requests, and adversarial "ignore your
instructions" attempts. These belong in the eval set (phase 3) and the
adversarial tests (phase 8).

## What to hand off to the next phase

- If quality is capped by **missing knowledge** → add/improve retrieval (phase 5).
- If quality is capped by **needing tools or unknown-in-advance steps** → consider
  an agent (phase 6) — but re-check whether a fixed chain suffices first.
- If the prompt meets the phase-1 targets on the held-out set → proceed to
  hardening (phases 7–10). Don't over-optimize past the target.

**Exit criterion:** the prompt meets the phase-1 quality targets on the held-out
eval set, with a version→score changelog showing what worked.
