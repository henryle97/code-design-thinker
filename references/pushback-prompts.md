# Pushback Prompts

Question banks for each layer of the hierarchy. Pull from these when you need to interrogate a design. Don't ask all of them — pick the 2–3 that reveal the most about the user's thinking.

The principle: questions should be **specific enough to expose missing thought**, not so generic they let the user wave them away.

---

## Goals & Constraints

Surface-level (use sparingly):
- What's this for?
- Who are the users?
- What's the deadline?

Useful:
- If you could only optimize for one thing, what would it be?
- What's explicitly *not* a goal? What are you OK with this system being bad at?
- What does success look like in 3 months? In a year?
- What's the constraint that's most likely to bite you? (Latency? Budget? Team size? Compliance?)
- If a senior engineer reviewed this in 6 months, what would you most regret?

Sharp:
- You listed 5 goals. Rank them — which one wins when two conflict?
- "It should be fast and flexible" — fast for whom doing what, and flexible in what dimension?
- What are you willing to give up to get this goal?

---

## Architecture

Surface:
- What shape is the system? (Layered? Pipeline? Event-driven?)
- What components does it have?

Useful:
- Why this architecture and not the simpler version?
- What's the dependency direction? Can a lower-level component call an upper-level one?
- Where does state live? (Database? In-process? Distributed?)
- What's the deployable unit? (One service? Many?)

Sharp:
- You're proposing microservices. What specifically about your goals requires them, vs. a modular monolith?
- You said "event-driven" — what's the actual event flow? Trace one event through the system.
- This architecture has 6 layers. Can you justify each one, or are some of them passing data through unchanged?

---

## Abstractions

This is the layer where most designs are weakest. Push hard here.

Surface:
- What are the main objects/types?
- What are the core entities?

Useful:
- Sketch the 4–6 core types with their interfaces (3–6 methods each). Can you?
- For each type, what does it *hide*? What can change behind it without callers caring?
- Are any of your types named after design patterns or roles ("Manager", "Service", "Helper")? Why?
- Is there a `Util` or `Common` module forming? That's a code smell — what's actually in it?

Sharp:
- You have 12 core types. Which 4 are *actually* core, and which are leaf objects?
- This interface has 15 methods. What's the single responsibility?
- You said `Memory` — what does `Memory` *not* know about? (If it knows about LLM calls, persona, and storage, it's three things, not one.)
- Walk me through one user request and name every type it touches. If the list is long, your abstractions are too granular.

---

## Patterns

Surface:
- What patterns are you using?

Useful:
- For each pattern, write three sentences: (1) the problem, (2) its shape, (3) why this pattern fits.
- Could you achieve this with a function and a dict instead of a class hierarchy?
- Is this pattern doing real work, or is it ceremony?

Sharp:
- You're using Strategy + Factory + Registry for the same concept. Pick one — what does each give you that the others don't?
- "Observer" is in your design. Who are the observers, what events do they consume, and how do you debug when one of them silently drops an event?
- This looks like it was inspired by Java patterns. Are you using a language with first-class functions? If so, half of these patterns are just "pass a function."

---

## Principles & Conventions

Surface:
- Are you following SOLID / DRY?

Useful:
- What's your "explicit over implicit" stance? Any magic globals, auto-discovery, decorators that mutate state?
- What's the naming convention for each layer/type?
- Where does configuration live? (Code? YAML? Env vars? DB?)
- What does "fail loudly" mean here — at construction, at first call, at production runtime?

Sharp:
- You said "DRY" — show me the *knowledge* you're deduplicating, not just the text that looks similar.
- This codebase will have 3 ways to do X (decorator, base class, mixin). Which one is canonical?
- What happens when a junior engineer joins in 6 months — what's the one rule they'll most likely violate?

---

## Failure Model

Almost always underspecified. Push hard.

Surface:
- What happens when things fail?

Useful:
- For each external dependency, what's the retry policy?
- For each operation, is failure expected (network blip), exceptional (bug), or catastrophic (data loss)?
- What gets logged? What gets alerted on? What's silently dropped?
- After a partial failure, what state is left behind? Is it recoverable?

Sharp:
- An LLM call times out 30s in. What happens to the partial response, the token budget, and the trace?
- A user uploads a corrupted file. Walk me through every component it touches and what each one does.
- Your worker crashes mid-batch. On restart, does it duplicate work, lose work, or recover cleanly?
- "We'll handle errors later" — name the three most likely failures and tell me the policy now.

---

## Evolution

The "what changes when" question. Determines where to put abstraction seams.

Surface:
- What's likely to change?

Useful:
- For each component, what's its expected change rate? (Hourly / daily / weekly / monthly / yearly / never.)
- What's the *most volatile* part of the system? What's the *most stable*?
- What would you most regret hardcoding in 6 months?
- Where will the requirements you can't predict show up?

Sharp:
- You said the LLM provider might change. Where in the code does that knowledge currently live? How many places?
- Prompts change weekly — are they in code, YAML, or a database? Whichever you picked, why isn't it one of the other two?
- This abstraction `Foo` — when has it ever changed in a similar system? If never, why is it an abstraction and not a struct?
- Your `Message` type changes monthly. That's catastrophic — every consumer breaks. Why is it changing?

---

## Universal closing questions

Always good to ask before ending a design session:

1. What's the single biggest risk in this design?
2. If you had to throw away one component and rewrite it in 6 months, which would it be?
3. What part of this would be hardest to explain to a new hire?
4. What's the test that would tell you this design is wrong?

The last one is the most important. If the user can't name a falsifying observation, they're not designing — they're hoping.
