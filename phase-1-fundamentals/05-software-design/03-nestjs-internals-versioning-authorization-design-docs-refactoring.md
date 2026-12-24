# Chapter 4, Topics 7 (NestJS part), 12, 13, 14, 15

Topic 7 is the only NestJS-specific topic here. Everything else works in any language or framework.

Where a number is only a rule of thumb, it is marked **(rule of thumb)**.

The earlier notes already covered the request pipeline (middleware, auth check, validation, wrappers, error boundary). This file adds the missing NestJS parts: modules and dependency injection.

---

## Topic 7: NestJS internals (modules and dependency injection)

**Module:** a box that groups related code. A module lists:
- **controllers:** the entry points
- **providers:** things that can be injected (services, repositories)
- **imports:** other modules it needs
- **exports:** providers it lets other modules use

**Provider:** any class the framework can create and hand to other classes. By default, Nest creates **one shared copy** (a singleton) and reuses it for every request.

**The rule of exports:** a module can only use another module's provider if that module **exports** it and you **import** the module. This keeps boundaries clean. Don't mark everything `@Global()` just to avoid importing. That brings back the tangled-code problem.

**Injecting a contract, not a class.** In TypeScript, interfaces disappear when the code runs, so Nest can't use them to decide what to inject. You use a **token** instead.

```ts
const MAILER = Symbol('MAILER');

@Module({
  providers: [{ provide: MAILER, useClass: SendGridMailer }],
})
class NotificationsModule {}

class OrderService {
  constructor(@Inject(MAILER) private mailer: Mailer) {}
}
```

To use a fake in tests, you just provide a different class for the same token.

**Scopes** (how long a provider lives):
- **Default (singleton):** one copy for the whole app. Fast. Never store per-request data on it.
- **Request:** a new copy for every request. This also forces everything that depends on it to be rebuilt per request, which can slow things down.
- **Transient:** a new copy for each class that injects it.

**Nest's request order** (other frameworks differ, so check their docs):

```text
Middleware -> Guards -> Interceptors (before) -> Pipes -> Your handler
-> Interceptors (after) -> Exception filters (if anything failed)
```

**Circular imports:** if module A needs module B and B needs A, Nest forces you to use `forwardRef()`. Treat that as a design warning, not a fix.

---

## Topic 12: API versioning

**The problem:** once clients use your API, changing it can break them. Mobile apps are the worst case, because users don't update right away. Some people will run a three-month-old app.

### Breaking vs not breaking

| Breaking (old clients may fail) | Usually safe (additive) |
| --- | --- |
| Removing or renaming a field | Adding a new optional field |
| Changing a field's type or meaning | Adding a new endpoint |
| Making an optional input required | Adding an optional query parameter |
| Changing status codes or the error shape | Adding a new value to a response (only if clients ignore unknown values) |
| Removing an endpoint | |

For additive changes to be safe, clients must **ignore fields they don't know**. Build your clients that way from day one.

### Ways to put a version in the API

| Way | Example | Good | Bad |
| --- | --- | --- | --- |
| In the URL | `/api/v1/orders` | Easy to see, test, and cache | URLs change between versions |
| In a header | `Accept-Version: 2` | URLs stay clean | Harder to test in a browser, easy to forget |
| In a query string | `/orders?version=2` | Simple | Messy, easy to mix with other filters |

For most teams, **a version in the URL** is the simplest choice.

```ts
// NestJS: turn on URL versioning
app.enableVersioning({ type: VersioningType.URI });

@Controller({ path: 'orders', version: '2' })   // becomes /v2/orders
class OrdersV2Controller {}
```

### How to change an API safely

1. **Prefer additive changes.** Many changes don't need a new version.
2. **Only create a new version for real breaking changes.**
3. **Announce the old version's end.** Tell clients early. Use the `Sunset` header (RFC 8594) and a deprecation notice (a `Deprecation` header exists too, verify the current standard).
4. **Measure before removing.** Log the version of each request. Remove an old version only when almost nobody uses it.
5. **For mobile apps,** keep a "minimum supported app version" so you can ask very old apps to update.

### The database must keep up: expand, then contract

Old and new API versions often run on the same database. Change the database in safe steps:

1. **Expand:** add the new column (nullable). Old code keeps working.
2. **Deploy** code that writes to both and reads the new one.
3. **Backfill** old rows.
4. **Contract:** remove the old column once nothing uses it.

Never rename or drop a column in the same deploy that stops using it.

**When not to bother:** if you control the only client and deploy both together, a formal version may be overkill. Add it once outside clients exist.

---

## Topic 13: Permission and authorization design for multi-tenant systems

**Two different questions:**
- **Authentication:** who are you?
- **Authorization:** what are you allowed to do?

In a multi-tenant system, check **three layers**, in this order:

```text
1. Tenant     Which company do you belong to? You may only see that company's data.
2. Role       Does your role allow this kind of action? (can approve orders)
3. Record     Are you allowed to touch THIS specific record? (your own draft, your site)
```

### Common models

| Model | Idea | Fits when |
| --- | --- | --- |
| **RBAC** (role-based) | Users get roles, roles hold permissions | Most business apps. Start here |
| **ABAC** (attribute-based) | Rules use attributes, like "only before 6pm" or "amount under 50,000" | You need conditions beyond the role |
| **ReBAC** (relationship-based) | Access depends on relationships, like "member of this project" | Sharing and teams, like Google Docs |

A practical path: start with RBAC, then add a few conditions where you truly need them.

### A simple design

- **Permissions are fixed strings** in the code, written as `resource:action`, like `order:approve` or `material:read`.
- **Roles are bundles of permissions.** Some roles are system roles shared by all tenants. Tenants may also create custom roles that belong only to them.
- **Users get roles, per tenant.** The same person could be an admin in one company and a viewer in another.

### Rules that keep it safe

1. **Deny by default.** If a permission isn't clearly granted, the answer is no. If the permission lookup fails, deny. Fail closed.
2. **Always check on the server.** Hiding a button in the UI is only convenience, not security.
3. **Take the tenant from the verified login, never from the request.** If the client sends `tenantId` in the body or URL, an attacker will change it.
4. **Fetch records by ID and tenant together.** Looking up by ID alone leads to IDOR, where a user changes an ID in the URL and sees someone else's record.
5. **For another tenant's record, return 404, not 403.**
6. **Add a database-level backstop.** Row-level security means Postgres enforces the tenant rule even if the app has a bug.
7. **No privilege escalation.** A user can't give out permissions they don't have, can't edit their own role, and the last admin can't be removed.
8. **Log sensitive actions.** Role changes, approvals, deletions, and any admin or support access to a tenant.

### Where do permissions live: in the token or in the database?

- **In the login token (JWT):** fast, but changes take effect only when the token expires. A fired employee keeps access until then.
- **Looked up on each request, with a short cache:** changes take effect within the cache time. Clear the cache entry when a role changes, and give it a short expiry as a safety net, like 5 minutes **(rule of thumb)**.
- **Multiple server copies:** each one has its own in-memory cache, so they can disagree for a short time. A shared cache like Redis fixes that.

```ts
function can(user, permission) {
  const allowed = permissionsFor(user.roleId, user.tenantId); // database or short cache
  return allowed.includes(permission);                        // not listed = denied
}

// in the endpoint
if (!can(user, 'order:approve')) throw new Forbidden();
const order = await orders.findOne(user.tenantId, orderId);   // tenant comes from the login
if (!order) throw new NotFound();                             // also hides other tenants' records
```

### Test it

- A user from company A must never read or change company B's data. Write this as an automated test.
- Test each role against each sensitive endpoint, including the "no" cases.

**When not to over-build:** if you only have two roles and no custom roles, a simple role column may be enough for now. Don't build a rules engine you don't need.

---

## Topic 14: Design docs and RFCs

**The problem:** coding first, then finding out the idea was wrong, is expensive. Changing a document is cheap. A doc also records **why** a decision was made, so people months later don't have to guess.

**Write one when:**
- the feature is risky or touches many parts
- the decision is hard to undo (data model, public API)
- there are several reasonable options
- more than one person will work on it

**Don't write one** for a small, easy-to-undo change.

### A short template (one to two pages)

1. **Title, owner, date, status** (draft, in review, approved)
2. **Problem and context:** what is wrong, and for whom?
3. **Goals and non-goals:** what you will do, and what you will deliberately not do
4. **Proposed design:** the main idea, with a simple diagram
5. **Alternatives considered:** at least one other option, and why you didn't pick it
6. **Risks and open questions:** what could go wrong, what you don't know yet
7. **Rollout and rollback:** how it ships, and how you undo it
8. **Testing and monitoring:** how you'll know it works

### Writing tips

- Start with the problem, not the solution.
- Use plain words and short sentences.
- Use real numbers when you can ("about 2,000 requests per day").
- Be honest about trade-offs. A doc with no downsides isn't believable.
- State what you are **not** doing. It prevents long arguments later.

### Related terms (names vary between companies)

- **Design doc:** one feature or system.
- **RFC (request for comments):** same idea, written to collect feedback, often for bigger or cross-team changes.
- **ADR (architecture decision record):** a very short note about one decision: context, the decision, and the consequences. Good for keeping a history.

### Mini example: the heart of a doc

```text
Problem: A mobile user who taps "Submit" twice can create two purchase orders.
Goals: Make order creation safe to repeat. Non-goals: Changing the order model.
Proposal: Client sends an Idempotency-Key. Server stores it with a unique constraint.
Alternative: Disable the button in the app only. Rejected: doesn't protect against retries.
Risk: Key table grows. Mitigation: delete keys after 24 hours.
Rollback: Feature flag; old behaviour stays available.
```

### Review process

- Share it **early**, while it's still a draft.
- Ask specific questions ("Is the cache invalidation plan safe?"), not just "any feedback?"
- Set a deadline for comments **(rule of thumb: a few days)**.
- When it's decided, record the decision. People can disagree and still commit.

**Common mistakes:** writing it after the code is done, making it too long to read, leaving out alternatives, no non-goals, and never updating it.

---

## Topic 15: Refactoring and technical debt triage

**Refactoring:** changing how code is organised **without changing what it does**.

**Rules for safe refactoring:**
1. **Have tests first.** Without tests you can't tell if you broke something. If there are none, write a few tests that record current behaviour before changing anything.
2. **Small steps.** Change one thing, run the tests, commit.
3. **Don't mix refactoring with new features** in the same commit or pull request. If something breaks, you won't know which change caused it.
4. **Avoid big rewrites.** They take longer than planned and freeze everything else. Replace one piece at a time instead.

```ts
// Before: deep nesting is hard to read
function approve(order, user) {
  if (order) {
    if (order.status === 'PENDING') {
      if (can(user, 'order:approve')) {
        return doApprove(order);
      }
    }
  }
}

// After: same behaviour, flatter
function approve(order, user) {
  if (!order) return;
  if (order.status !== 'PENDING') return;
  if (!can(user, 'order:approve')) return;
  return doApprove(order);
}
```

**Common code smells (signs something needs attention):**
- very long functions or giant classes
- the same code copied in several places
- functions with many parameters
- deep nesting
- unexplained "magic" numbers
- a class that mostly uses another class's data

### Technical debt

**Technical debt** is the extra cost you pay later because of a shortcut or mess today.

**Kinds:**
- **On purpose:** a shortcut taken to meet a deadline (like your MVP)
- **By accident:** a mess that grew slowly
- **From age:** outdated libraries, missing tests, missing docs

Taking debt on purpose is fine **if you write it down** and plan to revisit it.

### Triage: decide what to fix

Keep one list (your risk register is a good place). For each item, score:

1. **Impact:** what happens if we leave it? Data loss, security risk, outages, or just slow work?
2. **How often it hurts:** debt in code you change every week costs far more than debt in code nobody touches.
3. **Cost to fix:** hours or days?
4. **Risk of waiting:** does it get worse as you grow?

| Situation | What to do |
| --- | --- |
| Security or data-loss risk | Fix soon, before the next release if possible |
| High pain, cheap to fix | Fix now |
| High impact, expensive | Schedule it, with a date and a plan |
| Low impact, in code you're already changing | Fix it while you're there |
| Low impact, in code nobody touches | Leave it, and accept that |

### How to pay it down

- **Small and steady:** fix a bit with each feature. Many teams set aside a share of time for this, such as 10 to 20 percent **(rule of thumb)**.
- **Dedicated time:** after a big deadline like your MVP, schedule a cleanup block.
- **Explain it in business terms:** not "the code is ugly," but "this slows every new feature by a day and risks showing one company's data to another."

**For ChainageX:** until MVP ships, take shortcuts on purpose, but put each one in the register with a short note and a date to look at it again.

---

## Common mistakes across these topics

1. Creating a new API version for a change that was additive.
2. Dropping a database column in the same deploy that stops using it.
3. Trusting `tenantId` from the request instead of the verified login.
4. Putting permissions in a long-lived token and then being surprised when changes don't apply.
5. Hiding a button in the UI and calling it security.
6. Writing a design doc after the code is finished.
7. Refactoring and adding a feature in the same change.
8. A debt list nobody reads or updates.

---

## Hands-on exercise on ChainageX (about 60 minutes)

Write down real file names for each finding.

1. **Modules:** pick one module. What does it export? Is anything marked `@Global()` that doesn't need to be? Is there any `forwardRef`?
2. **Versioning:** list every field your mobile or web client reads. Which ones would break the client if renamed? Is the API version in the URL today?
3. **Permissions:** for three sensitive endpoints, write down: where does the tenant come from, how is the permission checked, and what happens if you change the ID to another company's record?
4. **Tenant test:** try to read another company's record by ID. Do you get 404? If you get the data, stop and fix it today.
5. **Permission cache:** what happens right after an admin changes a role? How long until the change is live?
6. **Design doc:** pick one upcoming feature (for example, the Materials module). Write a one-page design doc using the template above.
7. **Debt list:** list five real debt items in the register. Score each one for impact, cost, and risk of waiting. Which one would you fix first?

**Done check:** a short written list of findings with file names, a one-page design doc, and one debt item chosen to fix.

---

## Recall questions (answer from memory first)

1. Why must a module export a provider before another module can use it?
2. Why does TypeScript need a token to inject a contract?
3. Name three changes that break old API clients, and three that don't.
4. What does expand-then-contract mean for a database column rename?
5. What are the three layers of authorization checks in a multi-tenant app?
6. Why should `tenantId` come from the verified login and not from the request?
7. What are the trade-offs of putting permissions in a JWT?
8. What goes in the "alternatives" and "non-goals" parts of a design doc, and why?
9. Why shouldn't you refactor and add a feature in the same pull request?
10. Name two factors you use to decide which technical debt to fix first.

---

## Interview questions

**Q1. How do you change an API without breaking mobile apps that don't update?**
Prefer additive changes that don't need a new version. For real breaking changes, add a new version in the URL, keep the old one for a clear window, announce its end date, and track usage per version before removing it. Keep a minimum supported app version so very old apps can be asked to update.

**Q2. How would you design permissions for a multi-tenant SaaS?**
Check three layers: tenant, role, then the specific record. Take the tenant from the verified login, use roles made of `resource:action` permissions, deny by default, and always check on the server. Add row-level security in the database as a backstop, and log sensitive actions.

**Q3. A user changes an ID in the URL and sees another company's data. What is this, and how do you stop it?**
It is an IDOR (insecure direct object reference). Always fetch by ID and tenant together, return 404 when the record isn't in the user's tenant, and add database-level tenant rules as a second layer.

**Q4. When is a design doc worth writing?**
When the change is risky, hard to undo, touches many parts, or has several reasonable options. The doc captures the problem, the choice, the alternatives, and the risks before expensive work begins.

**Q5. How do you decide which technical debt to fix?**
Look at the impact, how often it hurts, the cost to fix, and the risk of waiting. Fix security and data-loss risks first, fix cheap high-pain items now, schedule expensive ones, and leave low-impact debt in code nobody touches.

---

## Same ideas in different tools (reference only)

| Idea | NestJS | Spring / Java | Go | Python (FastAPI) |
| --- | --- | --- | --- | --- |
| Modules and DI | Modules and providers | Spring beans and configuration | Constructors and small packages | Dependencies (`Depends`) |
| Versioning | `enableVersioning` | Path prefixes or header mapping | Router groups per version | Routers per version |
| Permission check | Guards | Spring Security | Middleware | Dependencies |
| Tenant rule at the database | Row-level security (same in all) | Row-level security | Row-level security | Row-level security |

---

## Videos and reading

I can't confirm exact titles, so search these and pick a recent, well-reviewed video under 30 minutes:

- "NestJS modules and dependency injection explained"
- "API versioning strategies explained"
- "RBAC vs ABAC explained"
- "How to write a design doc"
- "Refactoring techniques explained"

Books and long reads:
- *Refactoring* by Martin Fowler
- *Software Engineering at Google*, the chapters on design docs (the book is free online)
- *A Philosophy of Software Design* by John Ousterhout

---

## Answer key

1. Exports keep boundaries clean. A module only shares what it chooses to share.
2. Interfaces don't exist when the code runs, so Nest can't use them to pick what to inject. A token or abstract class does exist at runtime.
3. Breaking: removing or renaming a field, changing a type or meaning, changing the error shape. Not breaking: adding an optional field, adding a new endpoint, adding an optional query parameter.
4. Add the new column first, deploy code that uses both, backfill old data, and only then remove the old column.
5. Tenant, role, and the specific record.
6. An attacker can change anything the client sends. The verified login is the only source you can trust.
7. Fast, but changes apply only when the token expires. The cost is stale permissions.
8. Alternatives show you considered other options and why you rejected them. Non-goals stop scope from growing and prevent arguments later.
9. If something breaks, you can't tell whether the cleanup or the new feature caused it.
10. Any two of: impact, how often it hurts, cost to fix, risk of waiting.
