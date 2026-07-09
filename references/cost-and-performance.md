# Phase 9 — Control cost & latency

An AI feature that works but costs too much or responds too slowly gets killed.
These are engineering problems with known levers. Tune them against the phase-1
budgets and the phase-7 measurements — **optimize with numbers, not hunches**, and
always re-check quality on the eval set after a cost/latency change (they often
trade off).

## Cost levers (biggest first)

- **Model tiering** — the single biggest lever. Route easy/high-volume work to a
  small cheap model and reserve the frontier model for the hard cases and the
  final user-facing output. A router (phase 2) or per-step model choice in a
  workflow can cut cost by an order of magnitude with little quality loss. Verify
  the loss is little *on the eval set*.
- **Prompt / context trimming** — you pay per input token. Cut boilerplate,
  redundant few-shot examples, and irrelevant retrieved chunks. Better retrieval
  precision (phase 5) is cheaper than dumping more context. Constrain output
  length where verbosity isn't needed.
- **Caching**
  - *Exact-match cache* — identical request → stored response. Great for repeated
    queries (FAQs, popular prompts).
  - *Semantic cache* — near-duplicate queries map to a cached answer. Tune the
    similarity threshold carefully; too loose returns wrong answers.
  - *Provider prompt caching* — many providers let you cache a long static prefix
    (system prompt, few-shot block, big retrieved doc) so repeated calls with the
    same prefix are much cheaper/faster. High leverage when you reuse a large
    fixed context across calls.
- **Batch APIs** — for non-interactive/offline workloads, batch endpoints are
  substantially cheaper. Use them for evals, bulk processing, and backfills.
- **Cap agent loops and tokens** (phase 6) — unbounded agency is an open cost
  faucet.

## Latency levers

- **Stream the response** — token-by-token streaming slashes *perceived* latency
  for user-facing text even when total time is unchanged. The highest-ROI latency
  win for chat UIs.
- **Smaller/faster models** where quality allows — lower per-token latency, often
  the same tiering decision as cost.
- **Reduce round-trips** — every LLM call and tool call is a network hop. Collapse
  a chain into fewer calls where a single well-structured call suffices; this is
  the main reason to prefer workflows over agents when steps are known.
- **Parallelize independent calls** — fan out concurrent calls (e.g., map over
  chunks, independent sub-tasks) instead of serializing them, then join.
- **Trim output tokens** — generation time scales with output length; don't ask
  for more than you need.
- **Cache** (above) — a cache hit is the fastest possible response.
- **Tune retrieval** — smaller/faster index queries and fewer chunks reduce both
  retrieval time and downstream generation time.

## Set and enforce budgets

- Per-request token/cost ceilings; reject or downgrade when exceeded.
- Per-user / per-tenant rate and spend limits to contain abuse and runaway loops.
- Alerts (phase 7) on cost or latency regressions — a prompt change that quietly
  doubles tokens should page someone.

## The tradeoff discipline

Cost, latency, and quality pull against each other. Never optimize one blindly:
after any change (cheaper model, less context, aggressive cache), **re-run the
eval harness** and confirm quality still clears the phase-1 bar. A 40% cost cut
that drops accuracy below target is not a win — it's a regression you haven't
noticed yet.

**Exit criterion:** the system meets the phase-1 cost and latency budgets at
expected volume, with model tiering / caching / streaming applied where they help,
budgets enforced with alerts, and eval quality re-verified after each
optimization.
