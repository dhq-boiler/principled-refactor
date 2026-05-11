# Detection checklist

Fast-scan signals for each principle. Read this at the start of detection (Step 3 of the workflow). For full definitions and examples, see `principles.md`.

This file is organized by **what you can observe in code**, not by what the principle says. The same code can hit multiple checks — that's fine, just record one violation per principle.

---

## Top-tier checks (always do)

### DRY
- [ ] The same regex / formula / magic number appears in 2+ places
- [ ] Two functions differ only in one parameter or one branch
- [ ] A copy-pasted block has one line changed
- **Filter:** Is the duplication *coincidental* (two unrelated rules that happen to look alike)? If yes, leave it alone.

### SRP
- [ ] Class name needs an "and" to describe it accurately
- [ ] Class fields cluster into clearly different concerns (data + I/O + formatting)
- [ ] Class has 2+ unrelated reasons to change in the foreseeable future
- [ ] File is >300 lines AND covers multiple topics

### Tell, Don't Ask
- [ ] Pattern: `if obj.<getter>: obj.<action>` repeated across call sites
- [ ] A caller queries multiple fields of an object to make a decision the object could make itself
- [ ] Same `if x.is_admin then ... else ...` appears in 2+ places

### Law of Demeter
- [ ] Member-access chains of length ≥ 3 (`a.b.c.d`) outside fluent APIs
- [ ] The same chain repeated in multiple call sites
- **Skip:** Builder patterns, query builders, LINQ — these chain by design.

### CQS (Command-Query Separation)
- [ ] A method named like a query (`get_*`, `find_*`, `is_*`) mutates state
- [ ] A method "applies a change AND returns the new value"
- [ ] `Pop()`-style: one method does two things callers might want separately
- **Skip:** Idiomatic exceptions like `TryGetValue` out-params, fluent `WithX(...)` returning `this`.

---

## Mid-tier checks (when signals appear)

### OCP (Open/Closed)
- [ ] `if/else` or `switch` ladder on a type code, with comments like "add new types here"
- [ ] Same dispatch logic duplicated in 2+ methods
- [ ] Adding a new case requires editing 2+ files instead of adding 1

### DIP / IoC
- [ ] `new ConcreteThing()` inside business logic for things like DB / HTTP / file / clock
- [ ] Tests for this code require a real DB / HTTP server / filesystem
- [ ] Constructor doesn't accept its dependencies

### KISS
- [ ] Nested conditionals 3+ levels deep
- [ ] One function doing 4+ unrelated things (parse + validate + compute + persist)
- [ ] An interface with one implementer, used in one place
- [ ] A factory that always returns the same concrete class

### Skinny Controller / Fat Model
- [ ] HTTP handler / controller / endpoint method >50 lines
- [ ] Controller does validation + calculation + side effects inline
- [ ] Business logic test goes through HTTP

---

## Lower-tier checks (only when relevant)

### LSP
- [ ] Subclass overrides a method to throw `NotSupported`
- [ ] Subclass overrides to weaken the contract (returns less, mutates more)
- [ ] Callers do `if (obj is SubType)` to special-case behavior
- **Apply only when:** there's an actual inheritance hierarchy in scope.

### ISP
- [ ] Interface has 5+ methods grouped into clearly different capabilities
- [ ] Implementations throw `NotImplemented` for half the methods
- [ ] Tests stub methods that aren't exercised

### YAGNI
- [ ] A field / parameter / method has no current call site
- [ ] Justification is "we'll need this later" / "for future extension"
- [ ] Configuration knob no one uses
- **Be careful:** don't flag deliberate, documented extension points.

### Composition over Inheritance
- [ ] Inheritance tree ≥ 3 levels deep
- [ ] Subclass uses very little of the parent's behavior
- [ ] "Inherits from X for code reuse" is the actual reason
- [ ] Awkward multi-inheritance / mixin chain

### Information Expert / Creator / High Cohesion / Low Coupling
- [ ] Helper class computes things from a domain object's internals (Information Expert)
- [ ] Random callers construct domain entities owned by an aggregate root (Creator)
- [ ] Class methods touch disjoint subsets of fields (High Cohesion / SRP)
- [ ] Class news up many concrete dependencies (Low Coupling / DIP)

### Separation of Concerns
- [ ] Domain model imports a UI / web framework
- [ ] Template / view contains business calculations
- [ ] Data / repository layer contains business rules
- [ ] One file mixes UI rendering, data access, and domain logic

---

## How to use this checklist

1. **Walk the top tier first.** It catches 80% of what reviewers care about.
2. **Walk the mid tier if signals are visible.** Don't go fishing — only pursue checks where the code shape suggests a smell.
3. **Skip the lower tier on small targets** (a single ~20-line function won't have meaningful inheritance issues, etc.).
4. **For each hit, record:** principle, location, one-line description, confidence (high/medium/low), and rough fix sketch. Filtering happens later in step 4 of the workflow.

Aim for **specificity over coverage**. Five sharp findings beat fifteen lukewarm ones.
