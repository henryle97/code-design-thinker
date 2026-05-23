# LLM-System Design — Worked Examples

The hierarchy from `hierarchy.md` applies to LLM systems, but the *nouns* are different. Below are full walkthroughs for the most common LLM-system types.

When designing a new LLM system, find the closest match below and use it as a starting reference. Don't copy it — adapt it. The goals will differ.

---

## Example 1: LLM Agent Library

A library for building persona-based agents (chat avatars, market analysts, document Q&A bots).

### Goals & Constraints
- **Primary:** fast iteration on prompts and personas without redeploying services
- **Secondary:** observable — every LLM call, tool call, memory hit traceable
- **Secondary:** swap LLM backends without rewriting agent code
- **Tradeoff:** more verbosity ↔ more explicitness (kill magic chains)
- **Tradeoff:** less generality than LangChain ↔ fewer foot-guns

### Architecture
Layered, with strict downward-only dependencies:
```
Agents       (personas, run loops, orchestration)
  ↓
Capabilities (tools, memory, RAG)
  ↓
Runtime      (LLM calls, retries, tracing, budgets)
  ↓
Providers    (OpenAI, vLLM, Anthropic, Gemma)
```

### Abstractions (the nouns)
- `Agent` — persona + capabilities + a run loop
- `Message` — typed turn (role, content, tool_calls, metadata)
- `Tool` — callable with a JSON schema and description
- `Memory` — read/write interface over conversation state
- `LLMClient` — `generate(messages, tools, **opts) -> Message`
- `Trace` — tree of spans for one agent run; first-class, not optional
- `RunContext` — per-call state (user_id, budget, trace, cancellation); threaded through every call

**The single most important decision:** `RunContext`. Threading it through every function eliminates the need for globals and makes tracing/budgets/cancellation possible.

**What's deliberately absent:** `Chain`, `Pipeline`, `Runnable`. An Agent already has a run loop — don't introduce a parallel chain concept.

### Patterns
- **Registry** for tools and LLM providers (config-driven YAML references)
- **Strategy** for memory backends (`Mem0Memory`, `RedisMemory`, etc.)
- **Decorator** for cross-cutting concerns on LLMClient (`TracingClient(RetryingClient(OpenAIClient(...)))`)
- **Template Method** for the agent run loop (fixed shape, overridable hooks)

What's *not* used: Observer (tracing covers it), Singleton (anti-pattern with RunContext), Chain of Responsibility (we have explicit layers).

### Principles
- Explicit > implicit: no auto-magic, no module-level state
- Fail loudly: invalid tool schemas raise at agent construction, not first invocation
- One way to do it: one `Agent` base class, not three

### Failure Model
- LLM call fails → retry inside `RetryingClient`, raise `LLMError` after N attempts
- Tool call fails → surface as a tool message to the agent (ReAct convention) — don't crash the loop
- Memory write fails → log + continue (best-effort)
- Memory read fails → fatal (can't operate on wrong state)

### Evolution
- Changes weekly: prompts, persona YAML, tool implementations
- Changes monthly: LLM provider, memory backend
- Changes rarely: `Message`, `Tool`, `Agent`, `RunContext` shapes
- Should never change: layered dependency rule (enforced in CI)

---

## Example 2: RAG Pipeline (dual-path, text + tables)

A pipeline for ingesting and querying complex financial documents containing both prose and structured tables.

### Goals & Constraints
- **Primary:** correctness — financial data must retrieve exactly, no hallucinated numbers
- **Secondary:** dual-path quality — table queries shouldn't get lossy text retrieval
- **Secondary:** observable retrieval (which chunks, which scores, which path)
- **Tradeoff:** ingest cost ↔ retrieval quality (favor quality)
- **Tradeoff:** complexity of routing ↔ accuracy on table queries

### Architecture
Pipeline with branching paths:
```
Document → Parser → [Text Chunker]  → Text Embedder  → Qdrant (text collection)
                  → [Table Extractor] → Table Embedder → Qdrant (table collection)
                                       → Structured form → Postgres

Query → Router → {text-path, table-path, both} → Synthesizer → Answer
```

### Abstractions
- `Document` — raw input + metadata
- `Chunk` — text span with provenance (doc_id, page, offset)
- `Table` — structured form + serialized text form + provenance
- `Embedder` — `embed(items) -> vectors`
- `Retriever` — `retrieve(query, ctx) -> list[Chunk | Table]`
- `Router` — classifies query intent (text / table / hybrid)
- `Synthesizer` — composes retrieved context + query into the final LLM prompt
- `Provenance` — first-class: every retrieved item knows where it came from

### Patterns
- **Strategy** for embedders (different models for text vs. tables)
- **Router pattern** for query classification
- **Pipeline / chain of responsibility** for ingest stages
- **Idempotent writes** via deterministic Qdrant point IDs (hash of doc_id + chunk index)

### Failure Model
- Parser fails on a doc → skip + log + alert (don't poison the index)
- Embedder fails → retry with backoff; after N, dead-letter the chunk
- Router uncertain → run both paths, let synthesizer choose
- Synthesizer LLM call fails → return retrieved context with an error note (the user can still see sources)

### Evolution
- Changes weekly: chunking strategy, prompts
- Changes monthly: embedding model, retrieval top-k
- Changes rarely: `Chunk` / `Table` schema (because Qdrant point IDs depend on it)
- Should never change: provenance shape (auditability)

---

## Example 3: Persona/Avatar System

A system for character-driven conversational agents (e.g., Souliza/Soulira-style).

### Goals & Constraints
- **Primary:** persona fidelity — the agent stays in character across long conversations
- **Secondary:** memory continuity — remembers user across sessions
- **Secondary:** safety — handles user crisis signals
- **Tradeoff:** persona richness ↔ prompt token cost
- **Tradeoff:** memory recency ↔ memory completeness

### Architecture
Layered with explicit memory and safety layers:
```
User Turn
  → Safety Classifier (crisis? abuse? out-of-scope?)
    → if triggered: branch to crisis protocol
  → Memory Retrieval (per-turn: profile + episodic + recent)
  → Context Assembly (5-layer: persona / memory / scenario / user / turn)
  → LLM Call
  → Response Post-Processor (persona compliance, length, language)
  → Memory Write
```

### Abstractions
- `Persona` — name, voice, traits, constraints, language(s)
- `UserProfile` — long-term facts about the user
- `EpisodicMemory` — past interaction summaries
- `ConversationState` — current session
- `SafetyVerdict` — output of the classifier (R0/R1/G state + slot requirements)
- `ContextBundle` — the assembled 5-layer context, ready for LLM

### Patterns
- **State machine** for safety states (R0 / R1 / Green)
- **Template Method** for the turn pipeline (fixed shape, persona-specific overrides)
- **Decorator** for safety wrappers around LLMClient
- **Strategy** for memory backends (mem0 vs. plain Redis)

### Principles
- Persona traits never leak into projected statements about the user (a real bug seen in re-engagement templates)
- Crisis classifier runs *before* persona logic — safety is not a persona concern
- Language is enforced post-hoc, not trusted from the LLM

### Failure Model
- Classifier fails → default to most restrictive policy (false positives OK)
- Memory retrieval fails → degrade gracefully to no-memory mode (don't crash the turn)
- Persona LLM call fails → canned safe response + retry async
- Post-processor catches violations → regenerate once, then return a fallback

### Evolution
- Changes hourly: live conversation state
- Changes daily: user memory
- Changes weekly: persona YAML, prompt templates
- Changes monthly: classifier model, safety rules
- Should never change: SafetyVerdict shape (audit trail)

---

## Example 4: Document Ingest Worker (Taskiq + Qdrant)

A worker that consumes upload events and produces embeddings.

### Goals & Constraints
- **Primary:** correctness — no duplicate writes, no silent drops
- **Secondary:** throughput — batch embeddings efficiently
- **Secondary:** observable per-document progress
- **Tradeoff:** per-doc latency ↔ batch efficiency (favor batches)
- **Tradeoff:** memory in worker ↔ batch size

### Architecture
Event-driven with idempotent stages:
```
Upload Event → Taskiq Queue → Worker
   → Parse → Chunk → Batch → Embed → Upsert (Qdrant) → Mark done
```

### Abstractions
- `IngestJob` — doc_id + version + source URI
- `Chunk` — content + deterministic ID = hash(doc_id, chunk_index, version)
- `Batch` — list of Chunks ready for one Embed call
- `Progress` — per-job state (queued / parsing / embedding / done / failed)

### Patterns
- **Idempotency via deterministic IDs** — re-runs are safe; Qdrant upsert is a no-op for unchanged chunks
- **Batching** — collect chunks until batch size or timeout, then embed
- **Dead-letter queue** — failed jobs go to a separate queue, not silently dropped
- **Dependency injection (Taskiq FastAPI integration)** — workers receive dependencies cleanly, no globals

### Failure Model
- Parse fails → job to DLQ, no Qdrant writes
- Embed API fails → exponential backoff, after N attempts → DLQ
- Qdrant upsert fails → retry; after N → DLQ (partial state OK because IDs are deterministic — replay is safe)
- Worker crashes mid-batch → batch is lost from memory but job is still in queue; replay regenerates same chunk IDs

### Evolution
- Changes weekly: chunking logic (but ID scheme must stay stable, or all re-ingests duplicate)
- Changes monthly: embedding model (ID scheme should include model version)
- Should never change: deterministic ID formula without versioning it

**The critical decision:** include `version` in the deterministic ID. Otherwise, when chunking changes, you can't tell if the old vector should be replaced or kept.

---

## Common LLM-system anti-patterns

Watch for these in any LLM system design:

1. **Treating the LLM as deterministic.** It isn't. Build retry and validation around every call.
2. **Letting prompts become the architecture.** If your "design" is a giant prompt, you don't have a design — you have a brittle string.
3. **No eval harness.** If you can't measure changes, you're not engineering, you're vibing.
4. **Memory as a dumping ground.** Memory needs structure (profile vs. episodic, hot vs. cold) or it becomes garbage.
5. **No budget enforcement.** Token budgets, time budgets, retry budgets — all should be in `RunContext`.
6. **Trusting the LLM to enforce constraints.** Language, length, format — enforce in code post-hoc.
7. **Skipping the "what if the LLM is wrong?" question.** It will be. What's the fallback?

## When in doubt, ask these LLM-specific questions

- What's the token budget per call? Per turn? Per user per day?
- What happens when the model refuses or returns garbage?
- How do you eval changes? (If the answer is "vibes," push back.)
- Where does prompt logic live — in code, in YAML, in a database? (Pick one.)
- What's logged on every call? (Should be: input, output, latency, tokens, trace ID.)
- Can you replay a past failure exactly? (If no, your observability is incomplete.)
