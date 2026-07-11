# Context engineering

Prompt engineering is writing a good *instruction*. **Context engineering is
curating the entire set of tokens the model sees at each step of a trajectory** —
system prompt, tools, examples, message history, retrieved data, tool outputs, and
memory — and managing that state as it evolves over a long task. For anything
beyond a single call (workflows, RAG, and especially agents), this is the highest-
leverage discipline you have. It supersedes prompt engineering (phase 4) as the
unit of work: you're no longer crafting one string, you're engineering the state
of the window over time.

## The core idea: the context window is a scarce resource

A model has a finite **attention budget**. Every token you add competes for it,
and quality degrades as the window fills — not gracefully, but with distinct
failure modes (below). The senior instinct is therefore **not** "stuff in
everything that might help." It is: **find the smallest set of high-signal tokens
that maximizes the odds of the desired outcome.** Treat tokens like a budget you
are spending, and make each one earn its place.

This runs against the intuition that more context = better. Past a point, more
context = worse *and* more expensive *and* slower.

## What lives in the context (and who owns each part)

| Component        | Owned by            | Engineering concern                          |
|------------------|---------------------|----------------------------------------------|
| System prompt    | you (static)        | right "altitude" — see below                 |
| Tool definitions | harness (phase 6)   | few, sharp, token-efficient → harness-engineering.md |
| Examples         | you (static/dynamic)| canonical, diverse, minimal                  |
| Message history  | accumulates         | compaction, pruning                          |
| Retrieved data   | retrieval (phase 5) | precision > volume; just-in-time             |
| Tool results     | harness             | format for signal, truncate noise            |
| Memory / notes   | you (persistent)    | offload durable state out of the window      |

Context engineering is the discipline of governing all of these together as they
change turn to turn.

## Principle 1 — Set the system prompt at the right altitude

The system prompt has a Goldilocks zone:

- **Too low** — brittle if/else logic hardcoding responses to every case. You
  end up maintaining a combinatorial mess and the model can't generalize.
- **Too high** — vague principles ("be helpful, be accurate") that give no real
  guidance.
- **Right** — specific enough to steer behavior, general enough to let the model
  use judgment. Concrete heuristics and clear boundaries, not a script.

Structure it into clear sections (role, guidelines, tool-use policy, output
format). Use the minimal set of fully-specified instructions. Resist the urge to
paper over every failure by appending another rule — that's the low-altitude trap.

## Principle 2 — Minimal high-signal tokens

- Cut boilerplate, hedging, and redundant instruction. Curate examples down to a
  few canonical, diverse ones rather than stuffing in a laundry list — models
  learn the pattern from a handful.
- Retrieval precision beats retrieval volume (phase 5): three on-target chunks
  outperform twenty loosely-related ones, and cost less.
- Every token in the window dilutes attention on every other token. Removing
  noise is as valuable as adding signal.

## Principle 3 — Just-in-time context, not pre-loaded everything

Two strategies, usually combined:

- **Pre-computed retrieval** — pull relevant data into the window up front.
- **Just-in-time** — keep lightweight *references* (file paths, IDs, queries,
  links) and let the agent load the actual content only when it needs it, via
  tools. This mirrors how humans work — we don't memorize a whole filesystem, we
  keep an index and open files on demand.

Just-in-time keeps the window lean and lets the agent discover context
progressively (metadata like a filename or timestamp is itself signal about
relevance). The trade-off is runtime cost (extra tool calls) and it requires a
harness that exposes the right navigation tools (phase 6). Prefer it for large or
open-ended state; pre-load only the small, always-needed core.

## Principle 4 — Offload state to external memory

The window is working memory, not long-term storage. For anything durable or
large, write it **outside** the context and keep only a pointer inside:

- A scratchpad / notes file the agent appends to and re-reads.
- Structured memory (a `progress.md`, a to-do list, a decisions log) that survives
  compaction and context resets.
- The file system as an extension of memory — write intermediate artifacts to
  disk, reference them by path, load on demand.

This is what lets an agent work coherently across a task far longer than any
single window could hold. When that offloaded state needs to persist *across* turns,
sessions, or tasks — and to be written, updated, retrieved, and forgotten as a
managed lifecycle — it becomes its own discipline: → [memory.md](memory.md).
Context engineering decides what to pull *from* memory *into* the window; memory
engineering owns the store itself.

## Long-horizon techniques (when the task outgrows one window)

- **Compaction** — when history approaches the limit, summarize it and reinitialize
  a fresh window with the summary plus the few most recent/critical items. The art
  is choosing what to keep (decisions, open threads, key facts) vs. drop
  (redundant tool chatter, superseded steps). Tune it: dropping too much loses
  thread; keeping too much defeats the purpose. Loop engineering owns *when* this
  fires → loop-engineering.md.
- **Structured note-taking** — the agent persists notes to memory outside the
  window and pulls them back when relevant. Cheap, robust, survives resets.
- **Sub-agent context isolation** — spin off a sub-agent with its own clean window
  for a focused sub-task; it does deep work in isolation and returns only a
  condensed result to the main thread. This keeps the orchestrator's context clean
  and parallelizes work. (Harness concern → harness-engineering.md; loop concern →
  loop-engineering.md.)

Pick by horizon: compaction for long single-threaded conversations, note-taking
for iterative tasks with clear milestones, sub-agents for parallelizable work with
separable concerns.

## The failure modes (name them when you see them)

Context degradation is not one thing. Diagnose which:

- **Context rot** — quality quietly declines as the window grows longer, even with
  "relevant" content. The cumulative cost of a large window.
- **Context poisoning** — a hallucination or error enters the context (often a
  tool result or an earlier model claim) and gets repeatedly referenced as if
  true, compounding.
- **Context distraction** — so much accumulated content that the model over-focuses
  on history and stops reasoning freshly / following the system prompt.
- **Context confusion** — irrelevant content (extra tools, stale data) influences
  the response in the wrong direction.
- **Context clash** — different parts of the window contradict each other (a stale
  retrieved fact vs. a fresh tool result), and the model can't resolve it.

Each has a fix: rot → compaction/shorter horizons; poisoning → validate tool
outputs before they re-enter (phase 8), quarantine untrusted text; distraction →
compaction, isolate sub-tasks; confusion → fewer tools, tighter retrieval; clash →
freshness/ordering discipline, drop superseded content.

## Ordering and delimiting

- Models attend most reliably to the start and end of a long window. Put durable
  instructions where they'll be seen; for very long contexts, restate the
  immediate ask near the bottom.
- Clearly delimit and **label** each block (system vs. data vs. history vs. tool
  output vs. untrusted content) with tags/headers. This both helps the model and
  hardens against prompt injection (phase 8) — untrusted text must be
  unmistakably marked as data, never instructions.

## How to evaluate context engineering

You can't tune this by feel — measure it against the eval harness (phase 3):

- Ablate: does removing a context block change the score? If not, it was noise —
  cut it (cheaper, faster, cleaner).
- Track tokens-per-task alongside quality; a change that holds quality while
  cutting tokens is a real win (and a phase-9 cost win).
- For long-horizon agents, measure whether quality holds as the trajectory grows,
  and whether compaction/memory preserve the thread (task success after a
  compaction event).

**Bottom line:** engineer *what the model sees at each step*, not just the opening
instruction. The smallest high-signal window that gets the job done — maintained
as state over the whole trajectory — is the target.
