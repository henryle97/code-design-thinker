# The Design Hierarchy

The six layers, from most foundational to most local. Always think top-down; resist the urge to start in the middle.

## 1. Goals & Constraints (the *why*)

The most important section, and the one most engineers skip. Defines what the system is *for* and what you're willing to trade.

**Goals** — what you're optimizing for. Pick **one primary** and **two secondary**. More than that and you're optimizing for nothing.

Common goals:
- Rapid iteration / experimentation
- Low latency
- Scale (throughput, concurrent users, data volume)
- Correctness / safety
- Observability / debuggability
- Simplicity / readability
- Cost
- Maintainability across a team
- Reproducibility

**Constraints** — what you have to live with.
- Team size and expertise
- Existing stack and infrastructure
- Budget (compute, money, time)
- Latency or SLA requirements
- Compliance / data residency
- Deadline

**Tradeoffs** — what you're explicitly giving up. This is *the* most useful question to ask. "We accept X in exchange for Y."

Examples:
- "We accept more verbosity in exchange for explicitness."
- "We accept lower flexibility in exchange for fewer foot-guns."
- "We accept higher latency in exchange for cheaper inference."

If the user can't name what they're giving up, they haven't defined their goals tightly enough.

**Anti-patterns at this layer:**
- "It should be fast and flexible and simple and scalable." — Pick one.
- "We just want it to work." — Not a goal. What does "work" mean here?
- Listing five goals of equal priority. They aren't equal.

## 2. Architecture (the *shape*)

Given the goals, what's the system's overall organization?

Common shapes:
- **Layered** — clean dependencies downward; easy to reason about, can get rigid
- **Pipeline** — data flows through stages; great for ETL, ingest, training
- **Event-driven** — components communicate via events/queues; flexible, hard to debug
- **Plugin-based** — small core + extensions; great when behavior varies wildly
- **Modular monolith** — one deployable, internal modules; pragmatic default
- **Microservices** — many deployables; rarely the right call early
- **Actor-based** — independent stateful entities; rare but right for some agents

The architecture should follow from the goals. If your goal is rapid iteration, a layered monolith with config-driven behavior beats a five-service mesh. If your goal is scale, the calculus changes.

**Anti-patterns:**
- Choosing microservices because "that's what big systems do." Big systems use them despite the cost, not because of it.
- Event-driven for everything. Most systems are simpler as direct calls.
- Layered architecture taken religiously, leading to anemic middle layers that just pass through.

## 3. Abstractions (the *nouns*)

The core types/concepts in the system. **This is the highest-leverage decision after goals**, and it's the one most engineers skip.

A good abstraction:
- Has a clear name that maps to a real concept
- Has a small, stable interface
- Hides implementation details that might change
- Composes with other abstractions

Examples of strong abstractions:
- PyTorch: `Tensor`, `Module`, `Dataset`, `Optimizer`
- HTTP: `Request`, `Response`, `Handler`, `Middleware`
- Kubernetes: `Pod`, `Deployment`, `Service`, `ConfigMap`
- LLM agents: `Message`, `Tool`, `Memory`, `LLMClient`, `RunContext`

Examples of bad abstractions (in the wild):
- LangChain's `Runnable` — too generic to mean anything
- "Manager" classes — what does a `UserManager` actually do?
- "Util" / "Helper" — bag-of-functions, no conceptual unity

**How to find your nouns:**
1. Write down what the system does in one paragraph
2. Underline the nouns
3. Group synonyms, eliminate the vague ones, keep 4–8
4. Sketch each as an interface (3–6 methods max)

If you can't fit an abstraction's interface in your head, it's wrong.

**Anti-patterns:**
- More than ~10 core types. You don't have core types, you have a sprawl.
- Types named after design patterns (`UserFactory`, `EventObserver`). Name them after concepts, not patterns.
- Premature abstraction — creating an interface with one implementation, "for flexibility." Wait for the second use case.

## 4. Patterns (the *verbs*)

Now and *only now* pick patterns. Each one solves a specific local problem. Patterns are interchangeable — if you change your mind, you can swap them. Abstractions are not interchangeable.

Common patterns and what they're actually good for:
- **Strategy** — multiple implementations of the same interface, chosen at runtime
- **Registry** — string-keyed lookup of implementations (config-driven systems)
- **Factory** — construction logic complex enough to deserve its own place
- **Decorator** — composing cross-cutting concerns (tracing, retry, caching)
- **Template Method** — fixed algorithm with customizable hooks
- **Observer** — many consumers of one event stream (use sparingly — events are hard to debug)
- **Adapter** — wrapping an external interface to fit your own

**The right way to introduce a pattern:**
"We have problem X, which has shape Y, which is what pattern Z solves." Three sentences. If you can't write those three sentences, you don't need the pattern.

**Anti-patterns:**
- Patterns chosen because they sound impressive
- Patterns chosen before the problem is clear
- Stacking patterns without justification ("Strategy + Factory + Registry + Observer")
- GoF-style pattern obsession that ignores language features (Python `dict` literally *is* a registry; you don't need a Registry class)

## 5. Principles & Conventions (the *discipline*)

Code-level guidelines that apply during implementation. SOLID, DRY, KISS, etc. live here — *not* at the top of the hierarchy.

Common principles, what they actually mean in practice:
- **DRY** — don't duplicate *knowledge*. Two pieces of code that happen to look alike but represent different things should stay separate.
- **KISS** — when two designs work, pick the simpler one. Not "use the simplest possible thing always."
- **SOLID** — most of it boils down to "depend on interfaces, not implementations."
- **Explicit over implicit** — no magic globals, no auto-discovery, no decorators that mutate state at import time. (For LLM systems especially: this is gold.)
- **Fail loudly** — invalid state should raise at construction, not at first use.
- **One way to do it** — every concept has one home, not three.

**Conventions** are team-level agreements. Naming (`*Client` for I/O, `*Tool` for actions), folder structure, file organization. These should be boring and predictable.

**Anti-patterns:**
- Putting SOLID at the top of your design hierarchy. It belongs here, as a guardrail during coding.
- Treating DRY as "no two lines can look similar." DRY is about knowledge, not text.
- Inventing your own conventions when the language/framework has clear ones.

## 6. Failure Model & Evolution (the part most engineers forget)

Not a "layer" so much as a perpendicular concern that touches every layer above.

**Failure model** — for every external dependency or non-deterministic operation:
- What happens when it fails?
- Is failure expected (network blip) or exceptional (bug)?
- What's the retry policy? (Bounded? Exponential? Idempotent?)
- Does the failure surface to the caller, or do we swallow + log?
- What state do we leave behind after a failure?

Different operations need different policies. An LLM API call deserves retries. A tool-call error from inside an agent should surface to the agent as a tool message so it can react. A memory-write failure might be best-effort; a memory-read failure is fatal.

**Evolution / change vectors** — which parts of the system are expected to change at which timescales?

| Timescale | Examples |
|---|---|
| Hourly | Data, content, user-generated input |
| Daily | Prompts, persona configs, feature flags |
| Weekly | Tool implementations, A/B test variants |
| Monthly | LLM provider, model version, dependencies |
| Yearly | Core abstractions, framework choices |
| Never | Wire formats, public APIs, database schemas (you hope) |

This tells you where to put the abstraction seams: things that change weekly should live in config files; things that change monthly should be hidden behind interfaces; things that never change can be hardcoded.

If you can't predict change vectors, you can't put the seams in the right place — you'll over-abstract the stable bits and under-abstract the volatile bits.

## The execution order

Top-down for *thinking*. Bottom-up for *iteration*.

When designing fresh: start with goals, work down to implementation. Resist starting in the middle.

When evolving an existing system: implementation pain points often bubble up. You feel the pain at the code level, but the *fix* is usually at the abstractions or architecture level. Don't patch at the wrong layer.

## A useful self-check

Before any design discussion, ask yourself: "Can I state the primary goal of this system in one sentence, and the one thing it's *not* trying to be?" If not, you're not ready to design it yet — you're ready to *interview* about it.
