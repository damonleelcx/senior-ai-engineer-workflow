# Phase 2 — Design the system

Choose the architecture before writing code. The central discipline: **pick the
simplest pattern that can meet the phase-1 targets.** Complexity is a cost you
pay in latency, dollars, and failure surface — buy it only when evals prove you
need it.

## Choose the pattern (in order of increasing complexity)

Start at the top and only move down when the simpler pattern demonstrably fails
your evals.

### 1. Single prompt (one LLM call)
One input → one model call → one output. Classification, extraction,
summarization, rewriting, simple Q&A over provided context.
**Default choice.** Cheapest, fastest, easiest to eval and debug.

### 2. Prompt chain / workflow (fixed sequence of calls)
Predefined steps where each call's output feeds the next: extract → transform →
format; or draft → critique → revise. The control flow is **code you write**, not
decisions the model makes. Deterministic, debuggable, each step evaluable in
isolation. Use when one call can't reliably do the whole job but the steps are
knowable in advance.

### 3. Router (classify, then dispatch)
One cheap call classifies the request, then routes to a specialized prompt or
model. Good for mixed workloads (support triage) and for cost tiering (send easy
cases to a small model, hard cases to a big one).

### 4. RAG (retrieval-augmented generation)
The model needs knowledge it wasn't trained on or that changes over time (docs,
policies, user data). Retrieve relevant context, then generate grounded in it.
→ [rag.md](rag.md). RAG is orthogonal to the above — you can add retrieval to a
single prompt or a workflow.

### 5. Agent (model-controlled loop with tools)
The model decides which tools to call and when to stop, in a loop. Use **only**
when the sequence of steps genuinely cannot be predetermined — the model must
react to intermediate results. → [agents.md](agents.md).

**Bias hard against agents.** They add latency (multiple round-trips),
unbounded cost, and a large failure surface (wrong tool, infinite loop,
compounding errors). Most tasks that people reach for an agent to solve are
actually a fixed workflow (#2) in disguise. Ask: "Do I actually know the steps
in advance?" If yes → workflow, not agent.

> Rule of thumb: single prompt → workflow → RAG → agent. Move right only when the
> eval numbers force you to.

## Choose the model tier

Don't default to the biggest model. Pick per call:

- **Small/fast model** — classification, routing, extraction, simple formatting,
  and high-volume steps. Cheaper and lower latency.
- **Large/frontier model** — complex reasoning, nuanced generation, hard agentic
  planning, and the final user-facing output where quality matters most.
- **Mix within one system** — a router or workflow can use a small model for the
  easy 80% and escalate the hard 20%. This is often the single biggest cost lever.

Decide tiers now; phase 9 tunes them against measured cost/quality tradeoffs. When
targeting Claude/Anthropic, load the `claude-api` skill for current model IDs and
prices instead of guessing.

## Design the data flow and boundaries

Sketch (even ASCII) the full path of a request:

```
user input → [validate/sanitize] → [retrieve context?] → [prompt assembly]
  → LLM call → [parse/validate output] → [guardrail] → response
                                              ↓
                                         [trace/log]  (phase 7)
```

Decide explicitly:

- **Input validation** — size limits, type checks, and where untrusted text
  enters. Untrusted text near tools = injection risk (phase 8).
- **Output contract** — structured (JSON schema, tool call) vs. free text.
  Prefer structured outputs; they're parseable, validatable, and testable. Define
  the schema now.
- **Human-in-the-loop boundary** — which actions require confirmation before
  execution (anything destructive, irreversible, or high-stakes). Autonomy is
  earned by eval performance, not assumed.
- **Guardrails** — input filters (block obvious abuse) and output filters
  (schema validation, content check, groundedness check) before the response
  reaches the user.
- **Statefulness** — is there conversation memory / session state? Where does it
  live, and how big can it grow (context-window and cost implications)?

## Design for evaluation from the start

Every boundary you drew above should be independently measurable. If retrieval
and generation are one opaque blob, you won't be able to tell which one failed in
phase 3. Structure the code so each stage's input and output can be captured and
scored separately.

## Deliverable

Fill in [templates/design-doc-template.md](../templates/design-doc-template.md):
the chosen pattern (and why the simpler one was rejected), model tiers, data-flow
diagram, output contract, and guardrail/HITL boundaries.

**Exit criterion:** the architecture is written down, the simplest-adequate
pattern is justified, and each stage is independently evaluable. Proceed to
phase 3 — build the eval harness — *before* implementing.
