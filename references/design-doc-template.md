# Design Doc — [Project Name]

> Status: Draft / In Review / Approved
> Author: [name]
> Last updated: [date]

## 1. Summary

One paragraph. What is this system, and what is its primary purpose? A reader should be able to stop here and know what we're building.

## 2. Goals & Constraints

### Primary goal
One sentence. What this system optimizes for above all else.

### Secondary goals
2–3 items, ranked.

### Explicit non-goals
What this system is *not* trying to be. This is the most useful part of this section.

### Constraints
- Team / expertise
- Budget / cost ceiling
- Latency / SLA
- Existing stack we must integrate with
- Deadline

### Tradeoffs
2–3 statements of the form: "We accept X in exchange for Y."

## 3. Architecture

### Shape
Layered / pipeline / event-driven / plugin-based / monolith / etc. One sentence justifying the choice.

### Diagram or text sketch
```
[Component A]
   ↓
[Component B] → [Component C]
   ↓
[Component D]
```

### Dependency rules
What's allowed to depend on what. (E.g., "Agents never import Providers directly.")

### Deployment unit
What gets deployed. One service? Many? Library?

## 4. Abstractions (the core nouns)

For each core type, fill in:

### `TypeName`
- **What it is:** one sentence
- **Interface:** 3–6 methods or fields
- **What it hides:** what can change behind this interface
- **Lifetime / scope:** request-scoped? singleton? per-user?

Repeat for 4–8 types. If you have more than 8 "core" types, you don't have core types yet — you have a sprawl.

## 5. Patterns

For each non-trivial pattern in use:

- **Pattern:** name
- **Where:** which component/layer
- **Why:** the local problem this solves (one sentence)
- **Considered alternative:** what you didn't pick, and why

## 6. Principles & Conventions

- Explicit over implicit: [how this manifests]
- Failure surface: [where errors raise, what's swallowed]
- Naming: [conventions for each layer]
- Configuration: [where config lives — code / YAML / env / DB]
- One canonical way for each concept

## 7. Failure Model

### External dependencies
For each external call:

| Dependency | Failure type | Policy |
|---|---|---|
| LLM API | timeout / rate limit | retry w/ backoff, raise after N |
| Database | connection error | retry once, then surface |
| Tool call | tool error | surface to caller as message, don't crash |

### Partial-state recovery
What happens if the system crashes mid-operation? Is state recoverable? Are operations idempotent?

### Observability
- What's logged on every operation
- What's traced
- What's alerted on

## 8. Evolution

### Change vectors
| Timescale | Components |
|---|---|
| Hourly | [data, user input] |
| Daily | [prompts, configs] |
| Weekly | [tools, A/B variants] |
| Monthly | [LLM provider, model] |
| Yearly | [core abstractions] |
| Never | [wire formats, public APIs] |

### Where the seams go
Given the above, list where you've put extension points (config files, interfaces, plugin hooks) and why.

## 9. Open Questions / TBDs

A flat list of things you don't know yet. Be explicit. Better to write "TBD: how do we handle X" than to gloss over it.

- [ ] [TBD: question 1]
- [ ] [TBD: question 2]

## 10. Risks

The 2–3 things most likely to go wrong, and how you'd know they were going wrong.

| Risk | Likelihood | Impact | Mitigation / detection |
|---|---|---|---|
| | | | |

## 11. Out of scope (for now)

What you've explicitly decided to defer. Helps future-you remember what was a conscious choice vs. an oversight.

---

## Self-review checklist

Before sharing this doc, can you answer "yes" to all of these?

- [ ] I can state the primary goal in one sentence
- [ ] I can name at least one explicit non-goal
- [ ] I've defined 4–8 core types, no more
- [ ] Each core type has an interface of 3–6 methods
- [ ] I've named the failure policy for every external dependency
- [ ] I've listed what changes weekly vs. yearly
- [ ] I've named the single biggest risk
- [ ] I've named at least one observation that would prove this design wrong
