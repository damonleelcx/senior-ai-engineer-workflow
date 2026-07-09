# Phase 3 — Build the eval harness FIRST

This is the phase that separates senior engineers from prompt tinkerers. **Do it
before you write or optimize the prompt.** The eval harness is what converts "I
think this is better" into "this is 6 points better," and it is the only thing
that lets you improve a probabilistic system without going in circles.

## Why before the prompt?

Because without it you will:
- optimize by vibes and overfit to the one example you keep re-testing,
- fix one case while silently breaking three others (no regression signal),
- have no way to compare model A vs. model B or prompt v1 vs. v2 objectively,
- be unable to tell whether a production failure is the model, the prompt, or the
  retriever.

The eval set is the system's ground truth and its living memory. Every production
failure (phase 10) comes back here as a new case.

## Step 1 — Assemble a dataset

You need examples: `input → expected output` (or `input → rubric`). Sources, in
order of preference:

1. **Real data** — logs, historical tickets, actual user queries. Most
   representative; use it if you have it.
2. **Hand-written cases** — you author inputs and label the correct outputs.
   Start here for greenfield. 20 good cases beat 0.
3. **Synthetic data** — have an LLM generate diverse inputs, then **you** verify
   the labels. Useful for coverage and edge cases; never trust unverified labels.

**Coverage matters more than volume.** Deliberately include:
- the common "happy path" cases (most of your traffic),
- known hard cases and edge cases,
- adversarial / malformed / out-of-scope inputs,
- one case per "unacceptable failure mode" from phase 1.

Start with 20–50 cases. Grow toward a few hundred as the system matures. Split
into a **dev set** (you iterate against this) and a **held-out set** (you touch
rarely, to detect overfitting).

## Step 2 — Choose graders

How you score depends on the output type. Prefer the cheapest grader that
actually captures quality.

### Programmatic (deterministic) — use whenever possible
- **Exact match / normalized match** — classification labels, extracted IDs,
  enum outputs.
- **Schema/format validation** — does it parse as the required JSON? Are required
  fields present and typed correctly? (This alone catches a huge class of bugs.)
- **Assertions / checks** — contains required substring, number within range,
  passes a regex, code compiles/runs, unit test passes.
- **Reference metrics** — for translation/summarization, string-overlap metrics
  are weak but cheap sanity checks.

Programmatic graders are fast, free, deterministic, and CI-friendly. Push as much
of your grading here as you can.

### LLM-as-judge — for open-ended quality
When correctness is subjective (helpfulness, tone, groundedness, coherence), use
a strong model to score against an explicit rubric. → template at
[templates/llm_judge_prompt.md](../templates/llm_judge_prompt.md).

Make it reliable:
- **Explicit rubric with a scale** — define what a 1 vs. 3 vs. 5 means concretely.
  Vague rubrics produce noisy scores.
- **Binary or low-cardinality when possible** — "grounded: yes/no" is more
  reliable than "score 1–10".
- **Ask for reasoning before the score** — improves judge accuracy.
- **Pairwise beats absolute** — "is A or B better?" is more reliable than "rate A
  from 1–10" when comparing two candidates.
- **Validate the judge** — spot-check its scores against your own on a handful of
  cases. An unvalidated judge is just another unmeasured component.
- **Use a strong model as judge**, even if a cheaper model serves production.

### Human review — the gold standard, used sparingly
For the final quality bar and for validating your judge. Expensive; reserve for
periodic audits and ambiguous cases, not every iteration.

## Step 3 — Measure a baseline

Run the current system (even a naive first-draft prompt) over the dev set and
record every metric from phase 1. **This number is the thing you are trying to
beat.** Without a baseline, "better" is meaningless.

Report per-metric and, critically, **look at the failures** — read the cases the
system got wrong. The failure patterns tell you what to fix and often reveal that
your dataset or graders need work too.

## Step 4 — Wire it into the loop

The harness must be **one command** that prints a scorecard. See
[templates/eval_harness.py](../templates/eval_harness.py) for a minimal,
dependency-light runner you can adapt. The iteration loop for the rest of the
project is:

```
change ONE thing → run eval → compare to baseline → keep iff it improved → repeat
```

Change one variable at a time. If you change the prompt and the model together
and the score moves, you've learned nothing about which one did it.

## Diagnosing WHERE a failure lives

When a case fails, localize it before fixing (this is why phase 2 made each stage
independently evaluable):

- **Retrieval failure** — did the right context get retrieved at all? Grade
  retrieval separately (did the gold document appear in the top-k?). If the
  context isn't there, no prompt change will help. → [rag.md](rag.md)
- **Generation failure** — context was correct but the model still got it wrong →
  prompt or model issue. → [prompt-engineering.md](prompt-engineering.md)
- **Parsing/format failure** — the answer was right but didn't match the schema →
  tighten the output contract / add a validator.
- **Grader failure** — the output was actually fine and the grader is wrong → fix
  the eval, not the system. (Happens more than you'd think.)

## Common eval mistakes

- **Testing on your training examples** — if the few-shot examples in the prompt
  are also in the eval set, the score is inflated. Keep them disjoint.
- **Too few cases** — n=5 is anecdote, not measurement. Small changes are noise.
- **Only happy-path cases** — you'll ship something that shatters on real input.
- **Grading retrieval and generation together** — you lose the ability to
  localize failures.
- **Unvalidated LLM judge** — trusting a judge you never checked against ground
  truth.
- **Never updating the eval set** — a stale eval set stops reflecting production.
  Feed real failures back in (phase 10).

**Exit criterion:** one command runs the eval and prints a baseline scorecard for
every phase-1 metric, graders are validated, and you can localize a failure to a
stage. Now — and only now — start optimizing (phase 4).
