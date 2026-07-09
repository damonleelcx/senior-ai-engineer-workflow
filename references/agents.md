# Phase 6 — Agents (model-controlled tool loops)

An agent is an LLM in a loop that **decides which tools to call and when to stop**,
reacting to the results of its own actions. This is the most powerful and the most
dangerous pattern. The senior discipline: **prove you actually need it, then
constrain it hard.**

## Do you actually need an agent?

Ask one question: **do I know the sequence of steps in advance?**

- **Yes** → build a fixed workflow/chain (phase 2, pattern #2). It's cheaper,
  faster, deterministic, and far easier to eval and debug. Most "agent" tasks are
  really workflows.
- **No — the next step genuinely depends on the results of previous steps, and the
  branching is too open to hardcode** → an agent is justified.

Examples that justify an agent: open-ended research/debugging where the path
depends on what's found; a coding assistant that must read, edit, run, and react
to errors iteratively. Examples that do **not**: "summarize then translate then
email" (that's a chain).

The cost of choosing an agent when a workflow would do: multiplied latency (N
round-trips), unbounded token spend, and a large new failure surface (wrong tool,
bad arguments, infinite loops, compounding errors across steps).

## The agent loop

```
while not done and within budget:
    model decides: call a tool  OR  finish
    if tool call:
        validate args → execute tool → feed result back to model
    else:
        return final answer
```

## Designing tools (the highest-leverage part)

The model is only as good as its tools. Treat tool design like API design for a
capable but literal-minded consumer.

- **Clear names and descriptions.** The description is a prompt — it's how the
  model decides when to use the tool. Be explicit about what it does, when to use
  it, and what it returns.
- **Well-typed, validated parameters.** Use schemas. Validate every argument
  before executing — the model *will* occasionally produce malformed or
  out-of-range args.
- **Few, well-chosen tools** beat many overlapping ones. Overlap causes the model
  to pick wrong. Consolidate.
- **Informative return values,** including errors. A tool that returns "Error:
  order 123 not found; valid IDs look like ORD-xxxx" lets the model self-correct;
  a bare stack trace doesn't.
- **Make results easy to act on** — return the data the model needs next, not raw
  dumps it must re-parse.

## Constrain autonomy (non-negotiable in production)

- **Iteration cap.** Hard limit on loop steps; stop and surface a partial result
  rather than spin forever.
- **Token/cost budget per run.** Abort when exceeded. Unbounded agents are how you
  get a surprise five-figure bill.
- **Human-in-the-loop for consequential actions.** Anything destructive,
  irreversible, spending money, or externally visible (delete, send, deploy, pay,
  post) requires explicit confirmation before execution. Read-only tools can run
  freely; write tools should be gated by default until eval performance earns
  trust.
- **Least-privilege tools.** Give the agent the narrowest capability that does the
  job. A "run SQL" tool should be read-only unless writes are truly required.
- **Guardrails on tool inputs and outputs** — validate before executing, sanitize
  what comes back (especially if tool output re-enters the prompt — injection
  vector, phase 8).

## Multi-agent systems

Splitting work across specialized agents (e.g., an orchestrator delegating to
sub-agents) can help for large, parallelizable tasks with separable concerns. But
it multiplies cost, latency, and coordination failure modes. **Exhaust single-
agent and workflow designs first.** Add multi-agent structure only when a single
context genuinely can't hold the task or parallelism is a real win.

## Evaluating agents

Harder than single calls, because the trajectory matters, not just the final
answer. Measure:
- **Task success rate** — did it achieve the goal? (end-to-end, on your eval set)
- **Trajectory quality** — did it take a sensible path, or flail? Inspect traces.
- **Tool-call correctness** — right tool, right arguments, recovered from errors.
- **Efficiency** — steps, tokens, and cost per task. An agent that succeeds in 30
  steps when 5 would do is a cost/latency problem.
- **Termination** — does it stop appropriately, or hit the cap / loop?

Phase 7's tracing is mandatory here: you cannot debug an agent without seeing its
full step-by-step trace.

**Exit criterion:** the agent meets task-success targets on evals within capped
steps/cost, consequential actions are gated, tools are least-privilege and
validated, and full traces are captured. If a workflow could hit the same
targets, use the workflow instead.
