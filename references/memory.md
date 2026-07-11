# Memory engineering

Context engineering governs what's in the window *right now*. **Memory is the
persistent state that lives *outside* the window and survives across turns,
sessions, and tasks** — so an agent can remember a user's preferences next week, a
decision it made 200 steps ago, or a lesson learned on a previous run. Without
memory an agent is amnesiac: every session starts from zero. With bad memory it's
worse than amnesiac — it confidently acts on stale or wrong "facts" it stored. This
is a distinct discipline that sits between context engineering (which reads *from*
memory into the window) and loop engineering (which decides *when* to write and
consolidate it).

## Memory vs. context (don't conflate them)

- **Context / working memory** — the tokens in the window this step. Fast,
  finite, ephemeral, expensive per token. Owned by context-engineering.md.
- **Memory (long-term)** — durable store outside the window: files, a database, a
  vector index. Effectively unbounded, cheap to hold, but only useful if the right
  piece is *retrieved back into context* at the right moment.

Memory is the disk; context is the RAM. Loading everything from disk into RAM
defeats the purpose — the craft is storing durable state cheaply and pulling only
the relevant slice into the window when it's needed (which makes retrieval a
first-class concern → shares everything with phase 5, RAG).

## The types of memory (store them differently)

- **Episodic** — records of past interactions and events: "on 2026-07-02 the user
  rejected the Postgres option," a prior run's trajectory, a support history.
  Time-stamped; retrieved by recency + relevance.
- **Semantic** — durable facts and knowledge: the user's name, role, tech stack,
  preferences; entity relationships; domain facts learned once. Retrieved by
  relevance; deduplicated and updated in place.
- **Procedural** — learned how-to: reusable skills, workflows, or heuristics the
  agent (or you) distilled from experience — "for this repo, run tests with X."
  Often promoted into tools, prompts, or the harness once proven.

Most systems need episodic + semantic. Procedural memory is the frontier that lets
an agent actually *improve with experience* rather than repeat mistakes.

## The four memory operations

Treat memory as a system with an explicit lifecycle, not a growing dump:

1. **Write** — decide *what* is worth persisting and *when*. The discipline mirrors
   the memory rule this very skill runs under: **don't store what's already
   recoverable** (it's in the code, the logs, the git history, the docs). Store the
   *non-obvious* durable signal — a decision and its rationale, a stated
   preference, a learned constraint, task progress — not transient chatter. Every
   stored item is future retrieval noise, so write selectively.
2. **Read / retrieve** — pull the relevant items back into context when needed.
   This is a retrieval-quality problem (recall the right memory, don't flood the
   window). Rank by **relevance + recency + importance**, not relevance alone.
3. **Update** — when a fact changes, *update or supersede* the old entry rather
   than appending a contradiction. Two conflicting memories cause context clash
   (context-engineering.md) and erratic behavior.
4. **Forget / decay** — prune stale, superseded, low-value, or expired memories.
   Unbounded memory rots: it grows, slows retrieval, and surfaces outdated facts.
   Deliberate forgetting is a feature, not a bug.

A memory system with only "write" is a landfill.

## Where memory lives (match the store to the type)

- **Scratchpad / notes files** — a `progress.md`, a decisions log, a to-do list the
  agent appends to and re-reads. Simplest, robust, human-inspectable, survives
  context resets. Start here; it covers a surprising amount.
- **Key-value / structured store** — user profiles, preferences, settings.
  Deterministic lookup by key; ideal for semantic facts with known shape.
- **Vector store** — episodic logs and unstructured notes retrieved by semantic
  similarity. Same machinery and same caveats as RAG (phase 5): chunking, hybrid
  search, freshness.
- **Managed memory frameworks** — off-the-shelf memory layers exist; useful, but
  the engineering concerns below don't go away just because you adopted one.

Don't over-build. A markdown file per user beats a vector DB you don't need yet.

## Scoping and privacy (get this right or it's a breach)

- **Scope explicitly** — per-user, per-session, per-agent, or shared/team. Memory
  written in one user's session must never surface in another's. Cross-user memory
  leakage is the RAG permission bug (rag.md) in a new outfit — and just as serious.
- **Consent & sensitivity** — memory often holds personal data. Honor the phase-1
  privacy constraints: what may be stored, for how long (retention/expiry), and how
  a user deletes it ("forget me"). Redact secrets/PII you don't need.
- **Access control** on the store, same as logs (phase 7).

## Consolidation / reflection (the reason memory improves a system)

Periodically, a **reflection** pass reviews raw memories and distills them: merge
duplicates, resolve contradictions (keep the newer/authoritative fact), summarize a
long episode into its key takeaways, promote a repeated pattern into a procedural
memory, and prune the dead weight. This is exactly the `consolidate-memory` move —
raw episodic logs are noisy; consolidated memory is what stays useful at scale. The
loop (loop-engineering.md) decides when to fire it: at session end, at milestones,
or when the store crosses a size threshold.

## Failure modes (name them)

- **Memory bloat** — unbounded growth slows retrieval and buries signal → decay +
  consolidation.
- **Stale / contradictory memory** — old facts never updated, two entries disagree
  → update-in-place, resolve on write, prefer recency.
- **Memory poisoning** — a hallucinated or wrong "fact" gets persisted and then
  retrieved and trusted repeatedly, compounding across sessions (the durable, scary
  cousin of context poisoning) → validate before writing; make memories
  correctable; prefer storing observed events over inferred conclusions.
- **Cross-user leakage** — scoping bug surfaces one user's data to another → treat
  as a security incident (phase 8).
- **Over-retrieval** — dumping too many memories into the window causes distraction
  and cost → rank and cap, same as retrieval (phase 5).
- **Silent staleness** — the world changed but memory didn't → expiry + freshness
  checks on time-sensitive facts.

## Evaluate memory (don't trust it by feel)

Fold memory into the phase-3 harness:

- **Does retrieved memory improve task success?** Ablate it — run with and without
  memory on tasks that should benefit. If it doesn't move the number, it's noise.
- **Retrieval quality** — for a query, is the right memory recalled (recall@k) and
  ranked above the noise (precision)? Same metrics as RAG.
- **Staleness / correctness** — sample stored memories: are they still true?
  Contradictions present?
- **Leakage tests** — assert that user A's memory never appears for user B (phase
  8 adversarial).

## When you *don't* need memory

- Single-turn, stateless tasks (classification, extraction) — no memory, just
  input → output.
- State that fits in the window for the task's duration — that's context, not
  memory.
- Facts better fetched live from a source of truth (current price, inventory) —
  query the system/tool each time; don't cache them as "memory" and serve stale.

**Bottom line:** memory is what lets an agent be coherent across time and improve
with experience — but only if you engineer the full lifecycle (write selectively,
retrieve relevantly, update, forget), scope it safely, consolidate it, and measure
that it actually helps. An append-only memory dump makes an agent slower, more
expensive, and more confidently wrong.
