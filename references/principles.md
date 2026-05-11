# The 16 principles

Reference catalog. For each principle, this file gives:
- **Definition** — what the principle says
- **Why it matters** — the consequence of ignoring it
- **Signals** — observable patterns that suggest a violation
- **Bad / Good** — minimal contrasting examples (language-agnostic pseudocode unless a specific language clarifies the point)

The examples are deliberately small. In real code, the same smells are usually buried in larger functions — the signals section is what helps you spot them at scale.

---

## 1. DRY (Don't Repeat Yourself)

**Definition.** Every piece of knowledge or logic should have a single, unambiguous representation in the system.

**Why it matters.** Duplicated logic means duplicated bugs and duplicated edits. When the rule changes, you have to find every copy — and you'll miss one. DRY is fundamentally about *change cost*, not aesthetics.

**Signals.**
- The same regex, magic number, or formula in two or more places
- Near-identical functions that differ only in one parameter or one branch
- A copy-pasted block with one line changed (the change is the abstraction trying to escape)

**Caveat.** "Premature DRY" is a real smell too — two pieces of code that look alike but represent *different* concepts shouldn't be merged. Ask: "if the rule for one of these changes, does the other have to change too?" If no, leave them alone.

**Bad.**
```
class UserSignup:
    def validate_email(e): return re.match(r"...", e)

class CompanySignup:
    def validate_email(e): return re.match(r"...", e)  # same regex, copy-pasted
```

**Good.**
```
def is_valid_email(e): return re.match(r"...", e)  # one place

class UserSignup:    use is_valid_email
class CompanySignup: use is_valid_email
```

---

## 2. Tell, Don't Ask

**Definition.** Don't ask an object for its state and then make decisions based on that state — tell the object what you want and let it decide.

**Why it matters.** When callers ask-and-decide, the decision logic gets scattered across every caller. The object becomes a dumb data bag, and any change to the rule has to be hunted down across the codebase. Tell-style code keeps decisions next to the data they depend on.

**Signals.**
- `if obj.state == X: obj.doThing()` — caller is making the decision
- Long chains of getter calls feeding into an `if`
- The same `if user.is_admin then ... else ...` block repeated in multiple call sites

**Bad.**
```
if user.is_admin():
    user.grant_access(resource)
else:
    log("denied")
```

**Good.**
```
user.handle_access_request(resource)  # the user knows what to do
```

---

## 3. Skinny Controller, Fat Model

**Definition.** Controllers (or HTTP handlers, or any orchestration layer) should be thin — translate input, dispatch to the model, return a response. Business logic belongs in the domain layer.

**Why it matters.** Logic in controllers is hard to test (requires HTTP context), hard to reuse (tied to one endpoint), and tends to grow until the controller is the application. Moving logic into the model makes it unit-testable and reusable across entry points (HTTP, jobs, CLI).

**Signals.**
- Controllers/handlers >50 lines
- Controllers performing validation, calculation, and side effects inline
- Tests for business logic that go through HTTP

**Bad.** Controller does validation + calculation + email + persistence inline.

**Good.** Controller calls `User.register(params)`; the model handles the rest.

---

## 4. SRP — Single Responsibility Principle

**Definition.** A class should have only one reason to change.

**Why it matters.** When a class has multiple responsibilities, a change in one area risks breaking the others, tests have to cover unrelated concerns together, and the class accumulates dependencies it doesn't need. "One reason to change" is the practical test — if you can name two unrelated business reasons the class might be edited, it's already too big.

**Signals.**
- Class name is "and"-joinable: `UserAndMailerAndReportGenerator`
- Class has fields/methods grouped into clearly different concerns
- Tests for the class are split into unrelated test groups

**Bad.** A `User` class that persists itself, sends welcome emails, and generates a PDF report.

**Good.** `User` (data + domain rules), `UserMailer` (notifications), `UserReportGenerator` (reports).

---

## 5. OCP — Open/Closed Principle

**Definition.** Software entities should be open for extension but closed for modification. Adding new behavior shouldn't require editing existing, working code.

**Why it matters.** Editing existing code risks regressions in already-working features. If new types/cases keep forcing edits to a central switch, you're paying a tax on every addition. Replacing the switch with a polymorphic structure (Strategy, dispatcher, registry) lets new cases plug in without touching the old ones.

**Signals.**
- Long `if/else` or `switch` ladders on a type code that grows over time
- Comments like "// add new types here" — a confession of OCP violation

**Bad.**
```
discount = (
    0.1 if customer.type == "regular"
    else 0.2 if customer.type == "vip"
    else 0.3 if customer.type == "wholesale"
    else 0
)
```

**Good.** Each customer type owns its discount logic (Strategy / polymorphism). New types add new classes; the dispatcher doesn't change.

---

## 6. LSP — Liskov Substitution Principle

**Definition.** Subtypes must be usable wherever the supertype is expected, without changing the program's correctness.

**Why it matters.** When subtypes break the supertype's contract, callers can't trust the supertype anywhere — they have to special-case subtypes, which defeats the purpose of inheritance. The classic example: `Square` inheriting from `Rectangle` breaks any code that sets width and height independently.

**Signals.**
- Subclass overrides a method to throw "not supported"
- Subclass overrides a method to weaken its postcondition (returns less, side-effects more)
- Callers doing `if (obj is SubType)` to special-case behavior — the inheritance is lying

**Note.** Only check this when there's an actual inheritance hierarchy. Don't manufacture LSP concerns about non-hierarchical code.

---

## 7. ISP — Interface Segregation Principle

**Definition.** Clients should not be forced to depend on methods they don't use.

**Why it matters.** Fat interfaces force every implementer to deal with every method, even those irrelevant to them, leading to "throw NotImplementedException" stubs and unnecessary coupling. Splitting interfaces by capability keeps each client's contract minimal.

**Signals.**
- An interface with 5+ methods grouped into clearly different capabilities
- Implementations that throw `NotSupported` or return defaults for half the methods
- Mocks in tests stubbing methods the test doesn't actually exercise

**Bad.** `IWorker { Work(); Eat(); Sleep(); }` — a robot worker has to fake `Eat`/`Sleep`.

**Good.** `IWorkable`, `IFeedable`, `ISleepable` — implement what applies.

---

## 8. DIP — Dependency Inversion Principle

**Definition.** High-level modules should depend on abstractions, not on concrete low-level modules. Both should depend on abstractions.

**Why it matters.** When business logic news up its database/HTTP/file dependencies directly, the logic is untestable in isolation and hard to swap out. Depending on an interface (and getting the implementation injected) decouples policy from mechanism.

**Signals.**
- `new Database()` / `new HttpClient()` / `File.Read(...)` directly inside business logic
- Tests that require a real DB to run because the code can't be otherwise

**Bad.** `OrderProcessor` constructs `MySqlRepository()` in its constructor.

**Good.** `OrderProcessor(IRepository repo)` — caller decides what to pass; tests pass a fake.

---

## 9. GRASP — Information Expert

**Definition.** Assign a responsibility to the class that has the information needed to fulfill it.

**Why it matters.** When the calculation lives away from the data, callers have to gather data and shuttle it across boundaries — and the holder of the data ends up being a dumb bag (see also: Tell Don't Ask). Putting the responsibility on the information expert keeps logic next to data.

**Signals.**
- A helper/utility class that takes a domain object and computes something the domain object could compute itself
- Repeated `for item in order.items: total += item.price` outside `Order`

**Bad.** `OrderTotalCalculator.calculate(order)` reaches into `order.items`.

**Good.** `order.total_amount()` — the order knows its items.

---

## 10. GRASP — Creator

**Definition.** Class B should create instances of class A if B contains/aggregates A, closely uses A, has the data needed to create A, or records A.

**Why it matters.** Creation responsibility colocated with usage avoids scattered factories and clarifies ownership. When `Order` owns `OrderItem`s and creates them, the relationship is unambiguous.

**Signals.**
- Random callers constructing domain entities and then handing them to the aggregate root
- Factories for trivial cases that don't need a factory

---

## 11. GRASP — Low Coupling

**Definition.** Assign responsibilities so that coupling between classes remains low.

**Why it matters.** Tightly coupled classes change together. Adding a field, renaming a method, or swapping an implementation cascades into edits across the codebase. Low coupling preserves local-reasoning.

**Signals.**
- A class that imports / news up many concrete dependencies
- Test setup that requires constructing a long chain of real collaborators

**Fix.** Inject dependencies via interfaces (overlaps with DIP).

---

## 12. GRASP — High Cohesion

**Definition.** A class's responsibilities should be strongly related, focused on a single purpose.

**Why it matters.** Low cohesion is just SRP violation seen from the inside — the class's methods touch unrelated fields, the data shape is a grab bag, and changes in one area force you to re-read everything. High cohesion makes the class easier to name, easier to test, and easier to reuse.

**Signals.**
- Methods operate on disjoint subsets of fields (one method touches `email/password`, another touches `tax_rate/region`, etc.)
- The class can be split along field-usage lines without losing anything

---

## 13. KISS (Keep It Simple, Stupid)

**Definition.** Prefer the simplest design that solves the problem.

**Why it matters.** Complexity is a tax on every future reader, every test, and every change. The "clever" solution that saves three lines but takes ten minutes to understand is a net loss.

**Signals.**
- Nested conditionals 3+ levels deep
- One function doing 4+ unrelated things
- Custom DSLs / metaprogramming where straight code would work
- Premature abstraction (interfaces with one implementer, factories that always return the same class)

**Bad.** A 5-level nested `if` discount calculator with mixed business rules.

**Good.** A flat sequence of strategy lookups, or a small table.

---

## 14. YAGNI (You Aren't Gonna Need It)

**Definition.** Don't build something until you actually need it.

**Why it matters.** Speculative features have to be designed, tested, maintained, and reasoned about — and most of them never get used. The "future use" you're building for usually arrives in a different shape than imagined, and the speculative scaffolding has to be rewritten anyway.

**Signals.**
- Fields / parameters / methods with no current call site, justified as "we'll need this later"
- Configuration knobs no one uses
- Abstract base classes with one concrete subclass that "we might extend someday"

**Caveat.** Don't apply YAGNI to genuine extension points the team has consciously decided to build. The signal is *speculative* additions, not *deliberate* ones.

---

## 15. Composition over Inheritance

**Definition.** Prefer building behavior by composing collaborators rather than by extending a base class.

**Why it matters.** Inheritance creates a tight, lifetime-of-the-class coupling and tends to be misused as code-reuse. Composition is more flexible: you can change the collaborator at runtime, swap implementations in tests, and combine behaviors without multiple-inheritance gymnastics.

**Signals.**
- Deep inheritance trees (3+ levels)
- A subclass that uses very little of the parent's behavior
- Inheritance used "for code reuse" rather than for true is-a relationships
- Multiple inheritance / mixins simulated awkwardly

**Bad.** `FlyingCar : Car, IFlyable` — composition would express the relationship more cleanly.

**Good.** `FlyingCar` *has-a* `FlightSystem` and *has-a* `Car` (or wraps one).

---

## 16. Law of Demeter

**Definition.** A method should call only methods of (1) itself, (2) its parameters, (3) objects it creates, (4) its direct fields. Don't reach through one object to talk to another.

**Why it matters.** Long member-access chains mean the caller knows about the internal structure of objects it doesn't own. Any change to that structure cascades to every chain user. Hiding the chain behind a method on the immediate neighbor keeps the structure private.

**Signals.**
- `a.b.c.d` style chains in non-fluent code
- Repeated chains in different call sites (definitely a delegate-method opportunity)

**Bad.** `customer.address.city.postal_code`

**Good.** `customer.postal_code()` — the chain is hidden behind a method on `customer`.

**Caveat.** Fluent interfaces (builder patterns, query builders, LINQ) intentionally chain. Don't flag them.

---

## 17. Separation of Concerns

**Definition.** Different concerns (UI, domain, persistence, networking) should live in different modules/layers.

**Why it matters.** When concerns mix — e.g., a UI control issuing SQL queries, or a domain model formatting HTML — every layer becomes harder to test, swap, or evolve independently. Layered architectures (MVC, hexagonal, clean) exist to enforce this separation.

**Signals.**
- Domain model imports a UI library / web framework
- View / template containing business calculations
- Repository / data layer containing business rules

---

## 18. Inversion of Control

**Definition.** Frameworks and the runtime control the flow; your code provides the pieces. (DIP is the principle; IoC is one mechanism — the *flow* is inverted, not just the dependency direction.)

**Why it matters.** Without IoC, your code drives every collaborator and ends up coupled to all of them. With IoC (DI containers, lifecycle hooks, event handlers), your code provides handlers and the framework wires things up — making testing and reconfiguration trivial.

**Signals.**
- Services manually instantiating their dependencies in constructors
- "God object" wiring that everyone calls into

**Note.** In small / single-purpose code, manual wiring is fine. IoC matters at the application/composition-root level.

---

## 19. Command Query Separation (CQS)

**Definition.** Every method should either be a command (changes state, returns nothing) or a query (returns a value, no observable side effects) — never both.

**Why it matters.** Methods that both mutate and return values are surprising to callers. You can't safely call them in assertions, in logs, or twice in a row. Splitting command and query makes intent obvious and side effects auditable.

**Signals.**
- A method named like a query (`get_*`, `find_*`, `is_*`) that mutates state
- A method that returns "the new value after the change" — usually two methods in a trench coat
- `Pop()` style: returns the value AND removes it (the canonical CQS-violator)

**Bad.** `stack.pop()` — returns top AND removes it.

**Good.** `stack.peek()` (query) and `stack.discard()` (command) — caller composes.

**Caveat.** Some idioms (TryGetValue out-params, builder methods returning `this`) are widely accepted exceptions. Don't flag them.
