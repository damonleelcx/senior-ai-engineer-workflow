# AI System Design — <feature name>

> Fill after the PRD, before writing code. (Phase 2)

## Chosen pattern
- **Pattern:** single prompt / workflow / router / RAG / agent
- **Why this and not the simpler one:** (justify each step of added complexity;
  especially: if agent, why a fixed workflow can't do it)

## Model tiers
| Step / call            | Model tier      | Why                              |
|------------------------|-----------------|----------------------------------|
|                        | small / large   |                                  |

## Data flow
```
user input → [validate/sanitize] → [retrieve? ] → [prompt assembly]
  → LLM call(s) → [parse/validate output] → [guardrail] → response
                                                 ↓
                                            [trace/log]
```
(Replace with the actual flow for this feature.)

## Output contract
- **Structured or free text:**
- **Schema:**
- **What happens on invalid/unparseable output:**

## Boundaries & guardrails
- **Input validation / sanitization:**
- **Untrusted-text entry points (injection surface):**
- **Human-in-the-loop gates** (which actions need confirmation):
- **Input guardrails:**
- **Output guardrails:**
- **State / memory** (where it lives, growth bound):

## Retrieval (if RAG)
- **Sources / chunking / embedding model / store:**
- **Retrieval strategy** (top-k, hybrid, rerank, filters, **permissions**):

## Tools (if agent)
| Tool | What it does | Params (validated) | Read/write | Gated? |
|------|--------------|--------------------|------------|--------|
|      |              |                    |            |        |
- **Iteration cap / token budget:**

## Evaluability
- How is each stage independently captured and scored? (retrieval vs. generation
  vs. parsing)

## Risks & mitigations
-
