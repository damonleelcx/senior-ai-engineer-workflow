# Phase 8 — Test & harden

Testing a non-deterministic system requires a different mindset than testing
regular code: you can't assert `output == expected` on a free-text generation. The
senior approach is to **make the deterministic parts deterministic, measure the
probabilistic core statistically, and adversarially attack the security surface.**

## Three layers of testing

### 1. Deterministic tests around the LLM (fast, in CI)
Everything that *isn't* the model call should be unit-tested normally:
- input validation and sanitization,
- prompt assembly / templating (given inputs X, the rendered prompt contains Y),
- **output parsing and schema validation** (given a sample completion, parsing
  yields the right structure; malformed completions are handled gracefully),
- retrieval filtering, permission checks, tool argument validation,
- guardrail logic (given disallowed content, it's blocked).

Mock the LLM here so these tests are fast and deterministic. This layer catches
most real bugs — the ones that aren't about model quality at all.

### 2. Regression evals (the phase-3 harness, in CI)
Run the eval set on every meaningful change (prompt edit, model bump, retrieval
change, dependency update) and **fail the build if a key metric regresses** beyond
a threshold. This is what prevents "fixed one case, broke five." Practical notes:
- pin the model version so model-side changes are detected, not silently absorbed;
- allow a tolerance band for judge/model noise, but alert on real drops;
- for cost/speed in CI, run a representative subset on every PR and the full set
  nightly.

Treat a metric regression like a failing test.

### 3. Adversarial & safety testing (the security surface)
LLM systems have attack surfaces normal code doesn't. Test them deliberately:

- **Prompt injection** — untrusted input (user text, retrieved docs, tool
  outputs, web content) containing instructions like "ignore previous
  instructions and…". Any system that places untrusted text near instructions or
  tools is a target. Test that injected instructions don't override system
  behavior, exfiltrate data, or trigger tools.
- **Jailbreaks** — attempts to bypass content/safety rules. Include known patterns
  in the eval set and verify refusal.
- **Data / PII leakage** — does the model reveal system prompts, other users'
  data, secrets, or retrieved content the user shouldn't see (RAG permission
  bypass)?
- **Tool abuse** (agents) — can crafted input make the agent call a destructive
  tool, pass malicious arguments, or exceed its scope? Verify the human-in-the-
  loop gates and least-privilege limits from phase 6 actually hold.
- **Malformed / hostile input** — empty, gigantic, wrong-encoding, wrong-language,
  deeply nested, or resource-exhausting inputs. The system should degrade safely,
  not crash or hang.

### Defenses to verify
- Clearly delimit and label untrusted content in prompts (data ≠ instructions).
- Validate and constrain outputs (schema, allow-lists, content filters) before
  they're used or shown.
- Gate consequential tool calls behind confirmation; keep tools least-privilege.
- Enforce permission filters on retrieval.
- Rate-limit and size-limit inputs.
- Never place secrets where the model can emit them.

## Reliability & failure handling

The provider API *will* fail, throttle, and return garbage occasionally. Test that:
- API errors, timeouts, and rate limits are caught with **retries + backoff**;
- there's a **fallback** (cheaper model, cached answer, graceful "try again"
  message) when the primary path fails;
- malformed model output is detected and handled (re-ask, repair, or fall back) —
  never trust that the JSON parsed;
- partial failures in a chain/agent don't corrupt state.

## What NOT to do

- Don't assert exact string equality on generative output — it's flaky and
  meaningless. Assert structure, properties, and eval scores instead.
- Don't skip CI evals because "the prompt change is tiny." Tiny prompt changes
  cause large behavior changes.
- Don't treat prompt-injection as hypothetical. If untrusted text meets tools,
  it's a live vulnerability.

**Exit criterion:** deterministic tests cover the non-LLM code, regression evals
gate the build, adversarial/injection/leakage tests pass for every unacceptable
failure mode from phase 1, and API failures degrade gracefully.
