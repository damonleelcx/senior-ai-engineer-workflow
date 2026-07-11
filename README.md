# senior-ai-engineer-workflow

A comprehensive [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills)
that encodes how a **senior AI engineer** ships production LLM/AI features:
scope → design → **evals before optimization** → prompt/RAG/agents → observability
→ testing → cost control → safe rollout → feedback loop.

The guiding principle: **you cannot improve what you cannot measure.** Build the
evaluation harness *before* you optimize the prompt.

For agentic systems it goes deeper than prompts, into the four modern crafts a
senior AI engineer actually spends their time on: **context engineering** (curate
the whole window as state), **harness engineering** (the tools/environment/feedback
around the model), **loop engineering** (the control cycle — verification and
stopping conditions), and **memory engineering** (durable state across
turns/sessions). All four are measured against the same eval harness.

## What's in here

```
SKILL.md                         # entry point: the 10-phase workflow + anti-patterns
references/
  requirements.md                # phase 1 — frame the problem, set measurable targets
  system-design.md               # phase 2 — pick the simplest adequate pattern
  evaluation.md                  # phase 3 — build the eval harness FIRST
  prompt-engineering.md          # phase 4 — optimize the prompt against evals
  context-engineering.md         # curate the whole window as state (agentic core)
  harness-engineering.md         # tools/environment/feedback around the model
  loop-engineering.md            # the control cycle: verify + stop conditions
  memory.md                      # persistent state across turns/sessions
  rag.md                         # phase 5 — retrieval, measured separately
  agents.md                      # phase 6 — when to build an agent, and autonomy
  observability.md               # phase 7 — trace every call
  testing.md                     # phase 8 — deterministic + regression + adversarial
  cost-and-performance.md        # phase 9 — model tiering, caching, streaming
  deployment.md                  # phase 10 — canary, kill switch, close the loop
  review-checklist.md            # reviewing an existing AI feature/PR
templates/
  prd-template.md                # one-page AI feature spec
  design-doc-template.md         # system design doc
  eval_harness.py                # minimal, stdlib-only eval runner
  llm_judge_prompt.md            # reusable LLM-as-judge rubrics
```

## How to use

Drop this directory into your skills folder (e.g. `~/.claude/skills/` or a
project's `.claude/skills/`). Claude invokes it automatically when a task involves
designing, building, debugging, reviewing, or improving an LLM-powered feature —
or invoke it directly. `SKILL.md` stays concise and links to the phase playbooks
via progressive disclosure, so only the detail you need gets loaded.

## The workflow at a glance

1. **Frame** — is an LLM even right? Set measurable success/failure/budget targets.
2. **Design** — simplest adequate pattern (prompt < workflow < RAG < agent).
3. **Eval harness FIRST** — dataset + graders + baseline. The core discipline.
4. **Prompt & context** — iterate one variable at a time, scored against evals;
   for multi-step work this becomes **context engineering** (curate the window).
5. **RAG** — add retrieval when knowledge is external; measure it separately.
6. **Agents** — only when steps are unknowable in advance; constrain hard. Built
   well via **harness engineering** (tools/environment), **loop engineering**
   (verify + stop conditions), and **memory engineering** (durable state across
   turns/sessions).
7. **Observability** — trace inputs/outputs/tokens/latency/cost/errors.
8. **Test** — deterministic + regression evals in CI + adversarial/injection.
9. **Cost & latency** — tiering, caching, streaming, budgets.
10. **Ship** — canary, kill switch, guardrails; feed failures back to phase 3.
