# Phase 5 — Retrieval-augmented generation (RAG)

Add this phase only when the model needs knowledge it doesn't have: private docs,
policies, up-to-date facts, or user-specific data. The senior discipline here is
to **measure retrieval separately from generation** — otherwise you can't tell
which half is failing.

## The two-stage mental model

```
query → [RETRIEVAL: find relevant chunks] → [GENERATION: answer grounded in them]
```

A wrong answer can come from either stage:
- **Retrieval miss** — the right information was never fetched. No prompt tweak
  can fix this.
- **Generation miss** — the right information was present but the model ignored,
  misread, or overrode it.

Grade each stage on its own (see "Evaluating retrieval" below). This is the single
most important RAG practice.

## Indexing pipeline

### Chunking
Split source documents into retrievable units. This choice quietly determines
quality.
- **Too large** → chunks contain irrelevant text, dilute embeddings, waste tokens.
- **Too small** → chunks lose the context needed to be meaningful.
- Prefer **semantic/structural boundaries** (headings, paragraphs, sections) over
  blind fixed-size splits.
- **Overlap** adjacent chunks slightly so answers spanning a boundary aren't lost.
- Attach **metadata** (source, title, section, date, permissions) for filtering
  and citation.

### Embeddings & store
- Pick an embedding model appropriate to your domain and language; embed all
  chunks and store vectors in a vector DB (or a simpler index if volume is small —
  don't over-engineer).
- Keep the index **fresh**: define how updates/deletes propagate when source docs
  change. A stale index silently serves wrong answers.

## Retrieval

- **Top-k** — retrieve the k most similar chunks. Tune k against evals: too small
  misses context, too large adds noise and cost.
- **Hybrid search** — combine semantic (vector) with keyword/BM25. Keyword catches
  exact terms, names, and IDs that embeddings blur; hybrid usually beats either
  alone.
- **Metadata filtering** — restrict by source, date, or, critically, **user
  permissions**. Never retrieve a chunk the requesting user isn't allowed to see
  (a common and serious RAG security bug).
- **Re-ranking** — a cross-encoder re-ranks the top candidates for higher
  precision before they hit the prompt. Add it when top-k precision is your
  bottleneck.
- **Query transformation** — rewrite/expand the user's query, or generate
  sub-queries, when raw queries retrieve poorly.

## Generation

- Inject retrieved chunks as clearly delimited context (phase 4), each tagged with
  its source for citation.
- Instruct the model to answer **only** from the provided context and to say "I
  don't know" when it's insufficient.
- Require **citations** so answers are traceable and groundedness is gradable.
- Order/format chunks so the most relevant are most prominent.

## Evaluating retrieval (do this separately)

Build a small set of `query → known-relevant-chunk(s)` pairs and measure:
- **Recall@k / hit rate** — did the gold chunk appear in the top-k? If recall is
  low, fix chunking/embeddings/k *before* touching the prompt.
- **Precision / MRR** — how high did the relevant chunk rank?

Then evaluate generation given *correct* context (phase 3): groundedness (no
unsupported claims), citation accuracy, and answer correctness. Splitting these
tells you exactly where to invest.

## Common RAG failure modes

- **Retrieval looks fine, answers are wrong** → generation/prompt issue, or chunks
  are topically similar but don't actually contain the answer.
- **Answers hallucinate despite retrieval** → weak grounding instructions, or too
  much irrelevant context drowning the relevant chunk. Improve precision.
- **Right doc exists but isn't retrieved** → chunking split the answer, embedding
  mismatch, or missing keyword signal → try hybrid search / better chunking.
- **Permission leakage** → missing metadata filter; a user sees another user's
  data. Treat as a security bug (phase 8).
- **Stale answers** → index not refreshed when sources changed.

## When NOT to use RAG

- The knowledge fits comfortably in the context window and rarely changes → just
  put it in the prompt.
- The task is reasoning/format, not knowledge → retrieval adds cost for no gain.
- You need exact, structured lookups → query a database/API (possibly via a tool,
  phase 6), not a fuzzy vector search.

**Exit criterion:** retrieval recall@k and generation groundedness are each
measured and meet targets; permission filtering is enforced; index-freshness is
handled. Fold these metrics into the phase-3 harness.
