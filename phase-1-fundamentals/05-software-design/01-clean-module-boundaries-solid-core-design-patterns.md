# Chapter 4, Topics 1 to 6: Software Design Fundamentals

Language- and framework-independent. The same ideas apply in TypeScript, Go, Python, Java, or C#. Framework mappings are at the end.

---

## 1. Module boundaries and separation of concerns

**The problem:** as a codebase grows, the main danger is accidental coupling. Changing one piece breaks unrelated pieces, because everything knows about everything else.

**The idea:** split code into layers with one-way dependencies.

```
Entry layer (HTTP, CLI, queue consumer)
   handles input, validation, response format
        |
        v
Business logic layer
   enforces rules, coordinates work, owns transactions
        |
        v
Data access layer
   talks to the database or external systems
```

Dependencies point downward only. The data layer never knows about HTTP. Business logic never knows about response codes.

**Organise by feature, not by technical type.** Group files by business area (orders, vendors, materials), each holding its own entry, logic, and data code. This is usually easier to change than top-level folders of "all controllers" and "all services".

**Separate internal models from external contracts.** Never return a raw database record directly. A separate response shape protects internal fields and lets the database change without breaking API clients.

**Circular dependencies between modules are a design smell.** The fix is to extract the shared part into a lower-level module or decouple with events. Fighting the circularity with language tricks hides the problem.

**When not to do this:** a tiny app with five endpoints doesn't need four layers. Add structure when the pain shows up.

---

## 2. SOLID

| Principle | Meaning | Violation looks like | Fix looks like |
| --- | --- | --- | --- |
| **Single Responsibility** | A unit has one reason to change | One service that calculates order totals, generates PDFs, and sends email | Three focused units |
| **Open/Closed** | Add behaviour without editing existing code | A growing chain of if/else on a "type" field | A new class per variant behind a shared contract |
| **Liskov Substitution** | A substitute must honour the original's contract | A read-only repository that fails when asked to save | Separate read and write contracts |
| **Interface Segregation** | Callers shouldn't depend on methods they don't use | One contract with 20 methods, most unused by any caller | Several small contracts |
| **Dependency Inversion** | High-level code depends on abstractions, not concrete classes | Business logic creating its own email client directly | Business logic receives a contract and doesn't care which implementation |

**Two corrections to common explanations:**

- Swapping in a mock for tests is dependency injection at work, not Liskov. Liskov is about whether a replacement behaves correctly everywhere the original did. A substitute that throws on a method the original supported breaks it.
- Dependency Inversion is the principle ("depend on abstractions"). Dependency Injection is a technique ("pass dependencies in from outside"). They're related but not the same thing.

**When SOLID is over-applied:** splitting everything into tiny units for a codebase that has one implementation and one caller adds files and indirection for no benefit. Apply it where change actually happens.

---

## 3. Repository pattern

**The idea:** hide data access behind methods named for the business, so logic never cares which database library or query style sits underneath.

**What it buys you:**

- **Tests:** logic can be tested with a fake repository, with no real database.
- **Tenant scoping and soft deletes in one place:** in a multi-tenant system, every query must filter by tenant and exclude deleted rows. A repository makes that one place to maintain.
- **Swapping data sources:** possible, but rarely needed. Don't use it as the main reason.

**Limits to know:**

- Scoping in a repository only works if every query goes through it. One raw query that skips it can leak another tenant's data. The database-level safety net is **row-level security**, which lets Postgres itself enforce tenant filters regardless of what the application does.
- Many ORMs already give you repository-like objects. A wrapper is worth adding only when it protects something, such as tenant rules, or hides query details you don't want spread across the code.

**When not to use it:** simple CRUD where the ORM object is already enough.

---

## 4. Strategy and Factory

**Strategy:** several interchangeable ways to do the same job (send by email, send by SMS), each behind a shared contract. It removes big if/else chains on "type".

**Factory:** the one place that decides which strategy to use for a given input.

They usually appear together. Adding a new variant means writing one new class and registering it, not editing existing logic. That's Open/Closed in practice.

**Rule of three:** wait until you have two or three real variants. A strategy and factory for one implementation "just in case" is speculative complexity.

**When not to use it:** if the variants differ only slightly, a simple function parameter or a lookup table can be clearer.

---

## 5. Observer (events)

**The idea:** when something important happens (an order is approved), the code announces it as an event. Interested parts listen, instead of the origin calling each one directly.

**What it buys you:** the origin doesn't need to know about audit logging, notifications, or inventory updates.

**Costs and risks:**

- **Hidden flow:** it becomes hard to see what happens after an event, because there's no direct call to read.
- **Errors:** a failing listener needs its own handling, or its failure can go unnoticed.
- **In-memory events aren't durable.** If the process stops before a listener finishes, that work is lost. In a container environment that scales down or redeploys, this is a real risk.
- **Serverless CPU caveat (verify for your setup):** on some platforms, including Cloud Run in its default request-based mode, the container may only get full CPU while handling a request. Work done after the response is sent can be slowed or starved. Check your platform's CPU allocation setting before relying on after-response work.

**Rule of thumb:** for anything that must not be lost (billing, webhooks, document generation), use a durable queue or message broker with retries. Use in-memory events only for best-effort side effects.

---

## 6. Common mistakes across all of these

1. Applying a pattern because it sounds professional, not because the code needs it.
2. Treating a pattern as universally correct. Each one has conditions where it helps and conditions where it adds cost.
3. Confusing the principle with the technique (Dependency Inversion vs Dependency Injection).
4. Relying on one safety layer for tenant isolation instead of layering application checks and database rules.
5. Splitting code so finely that following one request means opening ten files.

---

## 7. Hands-on exercise on your own codebase (about 45 minutes)

Do these on the ChainageX repo and write what you find.

1. **Find your largest service file.** List every distinct job it does. Pick one that could be separated and say what the new unit would be called. Don't refactor yet.
2. **Search for circular dependency workarounds.** For each hit, say what the two modules share that could be pulled out.
3. **Find one repeated if/else or switch on a type, channel, role, or provider.** Say how many real variants exist today. If it's fewer than three, say whether a strategy is justified yet.
4. **Check tenant scoping.** Find every place the code queries a tenant-owned table. Are all of them filtered by tenant? Note any that aren't.
5. **List your in-memory events or after-response work.** For each, say what happens if the container stops mid-way.

**Done check:** you have a short list of real findings with file names, and one small refactor you could make.

---

## 8. Recall questions (answer from memory first)

1. Why should the entry layer never contain business rules or data queries?
2. What does the Liskov principle say, and why is swapping in a mock not an example of it?
3. How are Dependency Inversion and Dependency Injection different?
4. When is a repository wrapper worth adding, and when isn't it?
5. Why can in-memory events lose work, and what do you use instead for critical work?

---

## 9. Interview questions

**Q1. How do Strategy and Factory support the Open/Closed principle?**
Strategy puts each behaviour behind a shared contract. Factory picks the right one. Adding a behaviour means adding a class and registering it, with no edits to existing logic.

**Q2. Why is scoping by tenant in one repository not enough for multi-tenant safety?**
It only protects queries that go through it. Any query that bypasses it can leak data. A database-level mechanism, such as row-level security, applies the rule no matter what the application does.

**Q3. When would you avoid an in-memory event emitter?**
When losing an event has real cost, such as billing or external notifications. If the process stops before listeners finish, the work is gone. A durable queue with retries is safer.

---

## 10. Same ideas, different ecosystems (reference only)

| Concept | NestJS / TypeScript | Spring / Java | Go | Python (FastAPI/Django) |
| --- | --- | --- | --- | --- |
| Dependency injection | Built-in container, injection by token or class (interfaces vanish at runtime in TypeScript) | Built-in container, interfaces exist at runtime | Usually manual wiring through constructors | Framework-provided or manual |
| Repository | Wrap ORM calls | Spring Data repositories | Plain structs with methods | Wrapper around the ORM |
| Events | Event emitter module | Application events | Channels or a message bus | Signals or a message bus |
| Layers | Controller, service, repository | Controller, service, repository | Handler, service, store | View, service, repository |

Interviewers rarely care which framework you used. They want to hear the reasoning, the trade-offs, and when you'd choose something simpler.

---

## 11. Videos to watch

I can't confirm exact video titles for these topics, so search by name and pick a recent, well-reviewed one under 30 minutes:

- "SOLID principles explained" (any language)
- "Repository pattern explained"
- "Strategy pattern explained"
- "Observer pattern explained"

For a book to read alongside: *A Philosophy of Software Design* by John Ousterhout, which is already on your reading list.
