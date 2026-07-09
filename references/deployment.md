# Phase 10 — Ship safely & close the loop

An LLM feature is probabilistic and will surprise you in production. Ship it the
way you'd ship anything with a blast radius: **gradually, reversibly, and with the
brakes wired up.** Then feed what you learn back into the eval set so the system
improves over time.

## Roll out gradually

- **Shadow mode** — run the new system on real traffic *without showing users the
  output*; log and eval it against the current path. Zero user risk, real-world
  signal. The safest first step for a brand-new feature.
- **Canary / percentage rollout** — release to 1% → 10% → 50% → 100%, watching
  the phase-7 dashboards (quality proxies, cost, latency, errors) at each step.
  Halt and roll back on regression.
- **A/B test** — when you want to prove the new version is actually better on real
  users, not just on the offline eval set. Compare on business and quality
  metrics.

## Wire up the brakes

- **Kill switch / feature flag** — you must be able to disable the AI feature (or
  fall back to a non-AI path / cached responses / a human) **instantly**, without
  a deploy. Non-negotiable. The first question in any incident is "can we turn it
  off?"
- **Fallbacks** — define behavior when the model or provider fails: retry, cheaper
  model, cached answer, graceful degradation, or human handoff. Never a hard crash
  or an infinite spinner.
- **Rate limits & spend caps** — enforce per-user and global ceilings (phase 9) so
  an abuse spike or a bug can't run up an unbounded bill.

## Guardrails at the boundary (runtime, in production)

These run on live traffic, complementing the phase-8 tests:

- **Input guardrails** — block/limit abusive, oversized, or obviously malicious
  input before it hits the model.
- **Output guardrails** — validate structure/schema, filter disallowed content,
  check groundedness/citations, and catch PII leakage *before* the response
  reaches the user. On failure, fall back rather than emit a bad answer.
- **Action gates** — consequential tool calls stay behind human confirmation
  (phase 6) in production, not just in testing.

## Version and control changes

- **Pin model versions.** Providers update models; an unpinned model can change
  behavior under you overnight. Pin, and re-run evals before adopting a new
  version.
- **Version prompts** and tie each trace to its prompt version (phase 7) so you can
  attribute quality changes.
- **Gate changes on regression evals** (phase 8) — prompt, model, and retrieval
  changes go through the same eval-gated CI as code.

## Close the loop (this is the whole point)

Production is your richest source of the failures your eval set was missing.
Continuously:

1. **Collect failures** — from user feedback, guardrail rejections, low online-
   eval scores, escalations, and error logs (phase 7).
2. **Triage and label them** — turn real failing interactions into new labeled
   eval cases.
3. **Add them to the eval set** (phase 3) — now the harness reflects reality,
   including the long tail you didn't anticipate.
4. **Re-enter the loop** — fix against the expanded eval set, re-run, re-deploy.

The eval set is a living asset that grows with every production surprise. A system
with this loop running gets steadily better; one without it silently rots as the
world drifts away from its original assumptions.

## Post-launch monitoring

Keep watching (phase 7): quality proxies, cost, latency tails, error/guardrail
rates, and drift (are inputs shifting away from what you evaluated on?). Set alerts
so regressions page a human instead of being discovered by users.

**Exit criterion:** rolled out behind a flag with a working kill switch and
fallbacks; input/output guardrails and action gates live; model/prompt versions
pinned and eval-gated; and a running feedback loop that converts production
failures into new eval cases.
