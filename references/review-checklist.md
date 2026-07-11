# AI code review checklist

Use this when the task is to **review** an existing AI feature or PR. It maps each
check back to the phase that owns it. Flag gaps by phase so the fix has a home.

## Framing & design (phases 1–2)
- [ ] Is an LLM actually warranted, or would a deterministic/cheaper approach do
      part of the job? Any hybrid opportunity left on the table?
- [ ] Is the pattern the simplest adequate one? (Is this an agent where a fixed
      workflow would suffice?)
- [ ] Are model tiers chosen deliberately, not "biggest model everywhere"?
- [ ] Is there a defined output contract (schema/structured output) rather than
      free-text parsing by hope?

## Evaluation (phase 3) — the first thing to check
- [ ] **Does an eval set exist at all?** If not, that's the top finding.
- [ ] Does it cover happy path, edge cases, adversarial inputs, and one case per
      unacceptable failure mode?
- [ ] Are graders appropriate (programmatic where possible, validated LLM-judge
      where not)? Is the judge validated against ground truth?
- [ ] Are few-shot examples disjoint from the eval set (no leakage)?
- [ ] Can retrieval and generation be scored separately?
- [ ] Is there a baseline number, and does the eval run as one command / in CI?

## Prompt (phase 4)
- [ ] Clear structure: role, instructions, delimited context, examples, explicit
      output format?
- [ ] System prompt at the right altitude (not brittle if/else, not vague
      platitudes)?
- [ ] Untrusted content clearly delimited from instructions?
- [ ] Grounding + "I don't know" escape hatch for fact-based tasks? Citations
      where relevant?
- [ ] Sampling params sensible for the task (low temp for extraction/classify)?

## Context engineering (multi-step / agentic systems)
- [ ] Is the window curated to high-signal tokens, or stuffed "just in case"?
      (Ablate blocks — do they change the eval score?)
- [ ] Any context-rot / poisoning / distraction / clash showing up in traces?
- [ ] Just-in-time retrieval vs. pre-loading everything — appropriate for the
      state size?
- [ ] Durable/large state offloaded to external memory (files/notes), not held in
      the window?
- [ ] For long horizons: compaction / note-taking / sub-agent isolation in place,
      and does the thread survive a compaction event?

## Harness engineering (agentic systems)
- [ ] Tools consolidated to what the model needs (not raw list/get/filter it must
      chain)? Namespaced, well-described?
- [ ] Tool results formatted for signal (not raw dumps); truncation flagged, not
      silent?
- [ ] Errors returned as actionable, self-correcting messages (not bare stack
      traces)?
- [ ] Environment sandboxed and least-privilege? Deterministic logic pushed into
      code, not the model?
- [ ] Sub-agents used for context isolation/parallelism where they pay — and not
      where they just multiply cost?
- [ ] Reliability built in (retries/backoff, idempotency, timeouts, arg
      validation)?

## Loop engineering (agentic systems)
- [ ] Explicit stopping conditions: goal-check, iteration cap, budget, AND
      no-progress/stall detection?
- [ ] A verification step that can *reject* and retry (deterministic checks where
      possible; critic with fresh context otherwise)?
- [ ] Generation separated from verification (not the generator grading itself)?
- [ ] Checkpointing/backtracking so a wrong step or reset doesn't lose everything?
- [ ] Loop pattern matched to task shape (not open-ended ReAct for a knowable
      structure)?
- [ ] Termination behavior and steps/tokens-per-task measured, not just final
      answer?

## Memory (persistent state across turns/sessions, if present)
- [ ] Full lifecycle engineered — write *selectively*, retrieve *relevantly*,
      update in place, and forget/decay — not append-only?
- [ ] Retrieval ranks by relevance + recency + importance, and caps how much lands
      in the window (no over-retrieval)?
- [ ] Contradictions resolved on write (newer supersedes) — no stale/conflicting
      facts?
- [ ] **Scoped correctly** — per-user/session/agent; no cross-user leakage?
      (Treat a leak as a security bug.)
- [ ] Privacy: retention/expiry, redaction, and a "forget me" path honored?
- [ ] Periodic consolidation/reflection (merge, prune, distill) in place?
- [ ] Validated before write to avoid memory poisoning (persisted hallucinations)?
- [ ] Evaluated — does retrieved memory actually improve task success (ablate it)?

## Retrieval (phase 5, if present)
- [ ] Chunking on semantic boundaries with sensible size/overlap and metadata?
- [ ] Retrieval quality measured (recall@k)? Hybrid search considered?
- [ ] **Permission filtering enforced** — can a user retrieve data they shouldn't?
- [ ] Index-freshness / update path defined?

## Agents (phase 6, if present)
- [ ] Genuinely needs an agent (steps unknowable in advance)?
- [ ] Iteration cap and token/cost budget enforced?
- [ ] Tools least-privilege, well-described, args validated?
- [ ] Consequential/destructive actions gated behind human confirmation?
- [ ] Full traces captured for debugging?

## Observability (phase 7)
- [ ] Every LLM call traced: inputs, outputs, tokens, latency, cost, errors?
- [ ] Multi-step flows stitched by trace ID?
- [ ] Cost/latency/quality/reliability monitored with alerts?
- [ ] Feedback captured and routed back to the eval set?
- [ ] Logs respect privacy constraints (PII redaction, retention, access)?

## Testing & security (phase 8)
- [ ] Deterministic tests around parsing, validation, guardrails, tool args?
- [ ] Regression evals gate the build?
- [ ] **Prompt-injection** tested wherever untrusted text meets instructions/tools?
- [ ] Jailbreak, PII/data-leakage, and tool-abuse tests for each unacceptable
      failure mode?
- [ ] API failures handled with retries/backoff/fallback; malformed output never
      trusted?

## Cost & performance (phase 9)
- [ ] Meets cost and latency budgets at expected volume?
- [ ] Model tiering / caching / streaming / batching applied where they help?
- [ ] Budgets and rate limits enforced with alerts?
- [ ] Quality re-verified on evals after cost/latency optimizations?

## Deployment (phase 10)
- [ ] Behind a feature flag with an instant kill switch?
- [ ] Fallbacks for provider/model failure?
- [ ] Runtime input/output guardrails and action gates live?
- [ ] Model and prompt versions pinned and eval-gated?
- [ ] A feedback loop converts production failures into new eval cases?

## Severity guidance
- **Blocker** — no evals; missing guardrail on an unacceptable failure mode;
  permission leakage; unbounded agent cost; no kill switch; untrusted-text-meets-
  tools with no injection defense.
- **Major** — no regression gate; agent where a workflow fits; no observability;
  quality not re-checked after cost cuts.
- **Minor** — prompt structure/style, missing citations, tunable-but-adequate
  tiering, docs.
