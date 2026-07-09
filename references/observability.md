# Phase 7 — Observability

You cannot debug, cost-manage, or improve a production LLM system you can't see
into. An LLM call is a black box; tracing is how you make it legible. This is not
optional polish — it is the instrument panel for everything that follows.

## Trace every LLM call

For each call, capture:

- **Inputs** — the fully-rendered prompt (all messages), the model/params, and,
  for RAG, the retrieved chunks and their scores; for agents, the tool
  definitions available.
- **Outputs** — the raw completion (including tool calls / structured output),
  finish reason, and any parse/validation result.
- **Tokens** — input and output token counts (→ cost).
- **Latency** — wall-clock, and time-to-first-token if streaming.
- **Cost** — computed per call from tokens × model price; roll up per request and
  per user/feature.
- **Metadata** — request/trace ID, user/session ID (privacy-permitting),
  timestamp, prompt version, model version, feature flag state.
- **Errors** — API errors, timeouts, rate limits, retries, parse failures,
  guardrail rejections.

## Trace multi-step flows end to end

For chains, RAG, and agents, a single user request spans many calls. Use a
**trace ID** to stitch them into one timeline so you can see the whole path:
retrieval → generation → tool call → tool result → next call. For agents this
step-by-step trajectory is the primary debugging artifact — without it you're
guessing why the agent did what it did.

Tools like LangSmith, Langfuse, Phoenix/Arize, Helicone, or OpenTelemetry-based
tracing exist for this; a structured JSON log with trace IDs is a fine start.
Don't let "we don't have a platform yet" become "we log nothing."

## Metrics and dashboards

Aggregate the per-call data into monitored signals:

- **Quality proxies** — user feedback (thumbs up/down), guardrail rejection rate,
  "I don't know" / fallback rate, and (where affordable) sampled online evals via
  LLM-as-judge on real traffic.
- **Cost** — spend per day, per feature, per user; token usage trends. Alert on
  spikes (runaway agent, prompt bloat, traffic surge).
- **Latency** — p50/p95/p99 end-to-end and per stage. Watch the tail; averages
  hide the pain.
- **Reliability** — error rate, timeout rate, rate-limit hits, retry rate.
- **Volume** — requests over time, for capacity and cost forecasting.

## Feedback capture (closes the loop)

Instrument a way for the outcome of each interaction to flow back:
- explicit user signals (ratings, corrections, regenerations, abandonment),
- implicit signals (did they copy the answer? retry? escalate to a human?).

These signals surface the failures that become **new eval cases** (phase 3). An
observability system that only shows you problems, without a path to fix them, is
half a system.

## Privacy and safety of logs

- Prompts and outputs may contain PII/PHI/secrets. Decide what you're allowed to
  store (phase 1 compliance constraints), and **redact or hash** sensitive fields.
- Control access to raw logs; they're often the most sensitive data you hold.
- Set retention policies. Don't keep raw user content forever by default.

**Exit criterion:** every LLM call is traced with inputs/outputs/tokens/latency/
cost/errors, multi-step flows are stitched by trace ID, dashboards cover cost/
latency/quality/reliability, feedback is captured and routed back to the eval
set, and logging respects the phase-1 privacy constraints.
