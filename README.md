# code-design-thinker

> Structured design thinking before writing code. For new projects and significant changes — especially LLM/AI systems.

[![skills.sh](https://skills.sh/b/henryle97/code-design-thinker)](https://skills.sh/henryle97/code-design-thinker)

A skill that makes your coding agent stop and think about **goals, constraints, and abstractions** *before* it reaches for patterns or starts scaffolding. Inspired by the observation that strong engineers think top-down (goals → architecture → abstractions → patterns → implementation) while weak engineers start in the middle ("which design pattern should I use?").

## Install

```bash
npx skills add henryle97/code-design-thinker
```

The CLI auto-detects your coding agent (Claude Code, Cursor, Codex, Copilot, Gemini, Windsurf, and 50+ others) and installs to the right path.

To install globally so it's available across all projects:

```bash
npx skills add henryle97/code-design-thinker -g
```

## What this skill does

When you start a new project or a significant change, the skill walks the conversation through six layers of design, top-down:

```
Goals & Constraints      (why are we building this?)
   ↓
Architecture             (what shape does the system take?)
   ↓
Abstractions             (what are the core nouns?)
   ↓
Patterns                 (what local solutions fit?)
   ↓
Principles & Conventions (what discipline guides the code?)
   ↓
Implementation           (write the code — last, not first)
```

The skill operates in one of four modes depending on context:

- **Q&A** — for vague greenfield starts; the agent asks structured questions one layer at a time
- **Checklist** — for proposed plans; the agent surfaces gaps in your design
- **Doc** — for concrete plans; the agent fills in a design doc template
- **Pushback** — when you explicitly ask for critique; the agent argues with specifics, not platitudes

## When it triggers

**ALWAYS** — for new projects, services, libraries, or systems. The design step is non-negotiable; the agent won't write code until goals, constraints, and abstractions are established.

**JUDGMENT** — for features, refactors, or restructuring inside existing projects. Triggers when the change introduces a new abstraction, crosses module boundaries, alters data flow, or has non-obvious failure modes. Skips when the change is small, local, or just follows existing conventions.

**NEVER** — for bug fixes, naming questions, syntax questions, library lookups, or implementation work inside well-defined existing code.

## What's in the box

```
code-design-thinker/
├── SKILL.md                          # the router — modes, triggers, what to push hardest on
├── references/
│   ├── hierarchy.md                  # full six-layer framework
│   ├── llm-examples.md               # worked examples: agent libs, RAG, persona systems, ingest workers
│   ├── pushback-prompts.md           # question banks at three intensity levels
│   └── design-doc-template.md        # fill-in design doc template
└── evals/
    └── evals.json                    # 7 test prompts covering trigger boundaries
```

## Especially for LLM/AI systems

The skill includes detailed worked examples for the design patterns Lucas-style work runs into:

- **LLM agent libraries** — `Agent`, `Message`, `Tool`, `Memory`, `LLMClient`, `RunContext`
- **RAG pipelines** — dual-path text/table, idempotent ingest, provenance
- **Persona/avatar systems** — five-layer context assembly, safety state machines
- **Document ingest workers** — Taskiq/Qdrant patterns, idempotent IDs, dead-letter queues
- **Memory architectures** — profile vs episodic, per-turn retrieval, write/read failure policy

Each walks the full hierarchy with concrete choices and the *reasoning* behind them.

## Why this exists

LLM coding agents have a strong default behavior: see a request, start writing code. That's fine for bug fixes and small features. It's actively harmful at the start of a new project, when **the foundation that takes 10 minutes to lay down saves weeks of regret**.

This skill changes the agent's default: for greenfield work, it stops, asks goals/constraints questions, then walks the design top-down before any code is written. For incremental work inside existing projects, it uses judgment — triggers when design matters, gets out of the way when it doesn't.

## What's *not* in the skill

- **Patterns-first thinking.** SOLID, DRY, KISS, Strategy/Factory/Observer — these are guardrails during implementation, not the foundation. They live at the bottom of the hierarchy, not the top.
- **Framework gravity.** The skill won't recommend LangChain (or anything else) until goals are clear. Library choice is a *consequence* of goals.
- **Validation theater.** Pushback mode is real pushback — acknowledge what's right, identify the strongest problem, propose a concrete alternative, state the tradeoff. Not "have you considered..." vapor.

## License

[MIT](./LICENSE)

## Contributing

Issues and PRs welcome. If you have a worked example for a system type not covered in `references/llm-examples.md` (e.g., eval harness, prompt versioning system, agent orchestration), open a PR.
