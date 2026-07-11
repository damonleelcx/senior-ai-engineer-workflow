# Harness engineering

A raw model is just a text predictor. The **harness** is everything you build
around it to turn it into a capable agent: the tools it can call, the environment
those tools run in, how results are fed back, the orchestration across
sub-agents, and the guardrails on all of it. **Model quality sets the ceiling;
harness quality determines how much of that ceiling you actually reach.** Two teams
with the same model and the same prompt get wildly different results because one
built a good harness and the other didn't.

This is the deeper craft under phase 6 (agents). Phase 6 asks *should you build an
agent and how much autonomy*; this file is *how to build the scaffolding well*.

## The harness is the agent's world

Everything the agent can perceive and do passes through the harness:

```
                 ┌───────────────────── HARNESS ─────────────────────┐
   model  ◄────► │  tools  │  environment  │  feedback formatting  │  │ ◄──► real world
                 │  orchestration (sub-agents)  │  guardrails/state  │
                 └───────────────────────────────────────────────────┘
```

If the harness gives bad tools, a hostile environment, or noisy feedback, no
amount of prompt tuning saves you. Invest here.

## Tool design — the agent's API surface

Tools are the primary interface. Design them like an API for a capable but
literal consumer who reads the docs and nothing else. (Phase 6 covers the basics;
the harness-level concerns:)

- **Consolidate.** One `search_and_return_relevant_fields` tool beats
  `list` + `get` + `filter` that the model must chain and reconcile. Build tools
  that return what the model actually needs next, collapsing multi-step drudgery
  into one call. Fewer, higher-level tools reduce error surface and token use.
- **Namespace** related tools (`asana_search`, `github_search`) so the model
  disambiguates cleanly when many tools are loaded.
- **Descriptions are prompts.** The tool's name, description, and parameter docs
  are how the model decides when and how to use it. Write them as carefully as the
  system prompt. Ambiguity here is the #1 cause of wrong tool calls.
- **Token-efficient results.** Tool output lands in the context window and costs
  attention (see context-engineering.md). Return the signal, not a raw dump.
  Support a `response_format` (concise vs. detailed), paginate/limit, and let the
  agent ask for more rather than defaulting to everything.

## Feedback engineering — how results come back matters as much as the call

The tool's *return value* is where most harnesses quietly fail. The model can only
act on what it sees:

- **Format for the model, not for a log file.** Structured, labeled, relevant.
  Convert opaque IDs to meaningful names; surface the fields that inform the next
  decision.
- **Errors are teaching signals, not stack traces.** "Error: order 123 not found;
  IDs look like ORD-xxxx — did you mean a search?" lets the model self-correct. A
  bare exception makes it flail or give up. Make failures actionable.
- **Truncate noise, preserve signal.** Cap huge outputs, but keep what matters and
  tell the model it was truncated and how to get more. Silent truncation causes
  the model to reason on partial data.
- **Make state observable.** If the agent changed something, reflect the new state
  back so it isn't guessing. Return enough to confirm the action landed.

## The execution environment

The environment the tools run in is part of the harness and part of the security
boundary (phase 8):

- **Sandbox** code execution and file access. Assume the model will occasionally
  do something wrong or be manipulated (injection, phase 8).
- **Least privilege.** Read-only by default; grant writes/network narrowly and
  explicitly. A "run SQL" tool should be read-only unless writes are truly needed.
- **File system as workspace.** A scratch directory the agent can write to and read
  from is a powerful, robust extension of its memory (see context-engineering.md,
  "offload to external memory"). Reference artifacts by path instead of inlining.
- **Determinism where you can get it.** Push everything that *can* be code into
  code — validation, routing, formatting, arithmetic, retries — and reserve the
  model for genuine judgment. A harness that leans on the model for things a
  function could do reliably is slower, costlier, and flakier.

## Orchestration — single agent, sub-agents, and multi-agent

The harness decides how work is decomposed across model calls:

- **Sub-agents for context isolation.** Delegate a focused sub-task to an agent
  with its own clean window; it does the deep work and returns a condensed result,
  keeping the orchestrator's context lean (see context-engineering.md). This is
  the main reason to use sub-agents: not just parallelism, but keeping each
  window's signal-to-noise high.
- **Parallelize independent work** — fan out sub-agents over separable subtasks,
  join their results. A real latency win when subtasks don't depend on each other.
- **Verifier / critic agents** — a separate agent (clean context, adversarial
  framing) checks the worker's output. Separation of generation and verification is
  a major quality lever (this is a loop concern too → loop-engineering.md).
- **Cost discipline.** Every sub-agent multiplies token spend. Exhaust single-agent
  and workflow designs first (phase 2); add orchestration only when isolation or
  parallelism genuinely pays.

## Reliability — the harness must survive a flaky world

The model, the tools, and the APIs behind them will all fail intermittently. Build
it in:

- **Retries with backoff** on transient tool/API failures; **idempotency** so a
  retried action doesn't double-execute.
- **Timeouts** on every tool so one hung call can't stall the loop (loop budgets →
  loop-engineering.md).
- **Graceful partial failure** — one tool failing should surface an actionable
  error to the model, not crash the run or corrupt state.
- **Validate arguments before executing** — the model will occasionally emit
  malformed or out-of-range args; the harness is the last line of defense (also a
  phase-8 security boundary).

## Observability is a harness responsibility

The harness is where you instrument (phase 7): it sees every tool call, argument,
result, latency, and error. Emit structured traces from here — the harness is the
only place with the full picture, and agent debugging is impossible without it.

## Evaluate the harness, not just the prompt

A better tool description, a clearer error message, or a consolidated tool often
moves your eval score (phase 3) more than any prompt tweak. Treat harness changes
as first-class, eval-gated changes:

- Ablate tools: does removing/merging a tool change task success?
- Measure tool-call correctness, error-recovery rate, and steps/tokens per task.
- A/B a verbose vs. concise result format against quality and cost.

**Bottom line:** the model is a component; the harness is the product. Great tools,
clean feedback, a safe environment, disciplined orchestration, and built-in
reliability are what convert a capable model into a dependable agent.
