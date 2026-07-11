# Loop engineering

An agent is a model running in a **loop**: gather context → decide → act → observe
→ verify → repeat, until done. Loop engineering is the design of that control
cycle — what fires each iteration, how the loop knows it's making progress, how it
verifies its own work, and, above all, **how and when it stops.** A model with
great prompts, great context, and a great harness will still fail if the loop that
drives it is naive. This is the third agentic discipline, sitting under phase 6
alongside context and harness engineering.

## The canonical loop

```
initialize (goal, budget, context)
while not done:
    1. GATHER   — assemble the right context for this step   (context-engineering.md)
    2. DECIDE   — model chooses: act (call tool) or finish
    3. ACT      — harness executes, validates, returns result (harness-engineering.md)
    4. OBSERVE  — feed the result back into context
    5. VERIFY   — is the result correct / is progress real?
    6. CHECK    — stop? continue? compact? escalate? backtrack?
return result (or best partial + why it stopped)
```

Amateur loops collapse this to "call model, run tool, repeat until the model says
done." The engineering is in steps 5 and 6 — verification and control — which is
where quality and safety actually come from.

## Stopping conditions (design these first, not last)

An agent without deliberate stopping conditions either quits too early or spins
forever. Define **all** of these up front:

- **Goal satisfied** — an explicit, checkable definition of done, not "the model
  feels finished." Where possible, verify it (below) rather than trust it.
- **Iteration cap** — hard ceiling on steps. On hit, stop and return the best
  partial result with an explanation, never silently.
- **Budget exhausted** — token / cost / wall-clock ceiling (ties to phase 9).
  Unbounded loops are the classic surprise-five-figure-bill failure.
- **No-progress detection** — stop when the agent is stuck: repeating the same
  action, oscillating between two states, or making tool calls that don't change
  anything. Detecting stall is subtle and essential — a loop that "runs" without
  progressing is worse than one that stops.
- **Escalate to human** — some stop conditions should hand off, not abort (needs a
  decision only a human can make, hit a gated action → phase 6). Human-in-the-loop
  is a loop *state*, not an afterthought.

## Verification-in-the-loop — where quality comes from

The single biggest quality lever in loop design is **separating generation from
verification**. A model checking its own fresh output, or a separate critic
checking it, catches errors before they compound:

- **Deterministic verifiers** are best when available: run the tests, compile the
  code, validate against the schema, check the number is in range. Cheap, reliable,
  no model needed. Design the task so success is machine-checkable if you possibly
  can.
- **Model verifiers / critics** for open-ended work: a separate call (clean
  context, adversarial "find what's wrong" framing) reviews the output. Use the
  generate → critique → revise pattern. A critic with fresh context beats the
  generator re-reading its own reasoning (which is prone to context poisoning →
  context-engineering.md).
- **Verify before you build on it.** In a multi-step loop, an unverified wrong
  result at step 2 poisons steps 3–10. Catch it at step 2.

The loops that produce reliable output almost always have a verify stage that can
*reject* and trigger a retry. Loops that just generate-and-accept produce
plausible-but-wrong results.

## Progress, recovery, and backtracking

- **Checkpoint** durable progress (to memory / files → context-engineering.md) so
  a failure or context reset doesn't lose everything and the run is resumable.
- **Backtrack** on a dead end — recognize a bad path and return to a prior good
  state rather than pushing forward on a broken premise.
- **Recover from errors** — a failed tool call should feed an actionable error back
  (harness-engineering.md) and let the loop adapt, not crash. Retry transient
  failures with backoff; change approach on persistent ones.

## Context management is a loop event

The loop owns *when* to manage context (context-engineering.md owns *how*):

- Trigger **compaction** when history nears the window limit — summarize, reinit,
  continue.
- Trigger **note-taking / checkpointing** at natural milestones.
- Trigger **sub-agent spawn** when a subtask deserves an isolated window, and
  **join** its condensed result back into the main loop.

Wire these as conditions in step 6, not as things you hope happen.

## Loop patterns (pick by task shape)

- **ReAct (reason → act → observe)** — the default single-agent loop; interleave a
  thought, a tool call, and an observation each turn.
- **Plan-then-execute** — plan the whole approach first, then execute steps,
  re-planning only when reality diverges. Fewer wasted steps on structured tasks;
  can be brittle if the plan is wrong.
- **Propose → critique → revise** — generation/verification separation baked into
  the loop for quality-critical output.
- **Generate → test → repair** — for anything machine-checkable (code, structured
  data): produce, run the check, feed failures back, repeat until it passes or
  budget runs out.
- **Loop-until-dry** — for open-ended discovery (find all bugs / edge cases): keep
  going until N consecutive iterations surface nothing new, instead of a fixed
  count that misses the tail.
- **Orchestrator–worker** — a controller loop delegates subtasks to worker
  sub-agents and integrates results (harness-engineering.md).

Match the pattern to the task; don't default to open-ended ReAct for a problem with
a knowable structure (and remember phase 2: if the steps are fully knowable, it's a
*workflow*, not a loop at all).

## Evaluate the loop, not just the final answer

The trajectory is the product for agents (phase 6). Measure:

- **Task success** end-to-end on the eval set (phase 3).
- **Termination behavior** — does it stop for the right reason? Rate of cap-hits,
  budget-blows, and stalls.
- **Efficiency** — steps / tokens / cost per successful task. A loop that succeeds
  in 30 steps where 5 would do is a real defect.
- **Recovery rate** — how often it self-corrects after a wrong step or tool error
  vs. spiraling.
- **Verification effectiveness** — does the verify stage actually catch the errors
  it should? (Seed known-bad outputs and check they're rejected.)

**Bottom line:** the loop is the agent's control system. Deliberate stopping
conditions, real verification with the power to reject, stall detection, and
budget bounds are what separate an agent that reliably converges from one that
burns money wandering toward a plausible-looking wrong answer.
