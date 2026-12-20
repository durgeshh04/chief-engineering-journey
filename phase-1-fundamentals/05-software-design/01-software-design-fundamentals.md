# Chapter 5, Topics 1 to 6: Software Design Fundamentals (Simple Version)

These ideas work in any language: TypeScript, Go, Python, Java, C#. The code examples use TypeScript, but the idea is the same everywhere.

---

## 1. Module boundaries (keeping code in separate boxes)

**The problem:** as a project grows, everything starts knowing about everything else. You change one thing and three unrelated things break.

**The idea:** split code into layers. Each layer only talks to the one below it.

```text
Entry layer       takes the request, checks input, sends the response
      |
      v
Business layer    the real rules (can this order be approved?)
      |
      v
Data layer        talks to the database or other systems
```

- The data layer should not know about HTTP.
- The business layer should not know about response codes.

**Group by feature, not by type.** Make a folder per business area (orders, vendors, materials). Each folder holds its own entry, business, and data code. This is usually easier to change than one giant folder of "all controllers" and another of "all services".

**Don't send raw database records to the client.** Use a separate response shape. It hides internal fields (like password hashes) and lets you change the database without breaking the API.

**Two modules that need each other (circular dependency) is a warning sign.** Don't hide it with language tricks. Move the shared part into a third, lower module, or connect them with events.

**When not to do this:** a tiny app with five endpoints doesn't need four layers. Add structure when it starts hurting.

---

## 2. SOLID (five rules for code that is easy to change)

| Rule | In simple words | Bad example | Better example |
| --- | --- | --- | --- |
| **S** Single Responsibility | One job per piece of code | One service does order math, makes PDFs, and sends email | Three small services |
| **O** Open/Closed | Add new behaviour without editing old code | A long if/else on a "type" field that grows every month | One new class per type |
| **L** Liskov Substitution | A replacement must work wherever the original worked | A "read-only" version that crashes when you call save | Separate read and write contracts |
| **I** Interface Segregation | Don't force code to depend on things it doesn't use | One contract with 20 methods, most unused | Several small contracts |
| **D** Dependency Inversion | Depend on a contract, not on a specific class | Business code creates its own email client | Business code is given "something that can send" |

**Example of the D rule:**

```ts
// Bad: the order code is stuck with one email provider
class OrderService {
  private mailer = new SendGridMailer();
}

// Better: it asks for "a Mailer" and doesn't care which one
class OrderService {
  constructor(private mailer: Mailer) {}
}
```

**Two things people often mix up:**

- Using a fake object in tests is **dependency injection**, not Liskov. Liskov asks: if I swap this in, does everything still behave correctly? A replacement that crashes on a method the original supported breaks the rule.
- **Dependency Inversion** is the rule ("depend on contracts"). **Dependency Injection** is the way to do it ("hand the dependencies in from outside"). Related, but not the same.

**Note for TypeScript:** interfaces disappear when the code runs. That is why frameworks use a token or an abstract class to tell what to inject. In Java and C#, interfaces still exist at runtime.

**When SOLID goes too far:** splitting everything into tiny pieces when there is only one version and one user of it. That just adds files. Use SOLID where change really happens.

---

## 3. Repository pattern (one place for database code)

**The idea:** put database queries behind methods with business names, like `findOrderForTenant`. The rest of the code doesn't care how the data is fetched.

```ts
class OrdersRepository {
  findOne(tenantId: string, orderId: string) {
    return this.db.query(
      'SELECT * FROM orders WHERE id = $1 AND tenant_id = $2 AND deleted_at IS NULL',
      [orderId, tenantId],
    );
  }
}
```

**What you get:**

- **Easy tests:** use a fake repository, no real database needed.
- **Tenant rules in one place:** every query must filter by tenant and skip deleted rows. One repository means one place to get it right.
- **Swapping databases:** possible, but rare. Don't use this as the main reason.

**Limits:**

- It only protects queries that go through it. One raw query that skips it can show one company another company's data. The safety net at the database level is **row-level security (RLS)**: Postgres itself enforces the tenant rule, even if the app forgets.
- Many ORMs already work like repositories. Only add your own wrapper when it protects something (like tenant rules) or hides messy queries.

**When not to use it:** simple CRUD where the ORM is already enough.

---

## 4. Strategy and Factory

**Strategy:** several ways to do the same job (send by email, SMS, WhatsApp), each behind the same contract. It removes long if/else chains.

**Factory:** the one place that picks which strategy to use.

```ts
interface Sender { send(to: string, text: string): Promise<void>; }

const senders: Record<string, Sender> = {
  email: new EmailSender(),
  sms: new SmsSender(),
};

function getSender(channel: string): Sender {
  const sender = senders[channel];
  if (!sender) throw new Error('Unknown channel: ' + channel);
  return sender;
}
```

To add WhatsApp later, you write one new class and add one line to the list. The old code stays untouched. That is the Open/Closed rule in action.

**Rule of three:** wait until you have two or three real versions. Building this for one version "just in case" is extra work you may never need.

**When not to use it:** if the versions are almost the same, a simple function argument or a lookup table is clearer.

---

## 5. Observer (events)

**The idea:** when something important happens (an order is approved), the code announces it as an event. Other parts listen and react. The code that announces doesn't call each one directly.

```ts
// Announce
events.emit('order.approved', { orderId, tenantId });

// Listen (in a different file)
events.on('order.approved', (data) => auditLog.record(data));
```

**What you get:** the order code doesn't need to know about audit logs, emails, or stock updates.

**What it costs:**

- **Hard to follow:** there is no direct call to read, so it's harder to see what happens next.
- **Silent failures:** a listener that fails needs its own error handling, or nobody notices.
- **Events kept in memory can be lost.** If the process stops before a listener finishes, that work is gone. This is a real risk when containers restart or scale down.
- **Serverless CPU caveat (verify for your setup):** on some platforms, including Cloud Run in its default mode, the container may only get full CPU while a request is running. Work done after you send the response can be slowed down or starved. Check your platform's CPU setting before relying on work that runs after the response.

**Simple rule:** for things that must not be lost (billing, webhooks, document generation), use a durable queue with retries. Use in-memory events only for "nice to have" side effects.

---

## 6. Common mistakes

1. Using a pattern because it sounds professional, not because the code needs it.
2. Treating a pattern as always right. Every pattern has a cost.
3. Mixing up Dependency Inversion (the rule) and Dependency Injection (the technique).
4. Using only one layer of protection for tenant data, instead of app checks plus database rules.
5. Splitting code so much that following one request means opening ten files.

---

## 7. Hands-on exercise on ChainageX (about 45 minutes)

Write down real file names for each finding.

1. **Find your biggest service file.** List every job it does. Pick one that could be moved out and name it. Don't change anything yet.
2. **Search for circular dependency workarounds** (like `forwardRef`). For each, what do the two modules share that could be pulled out?
3. **Find one repeated if/else or switch on a type, channel, role, or provider.** How many real versions exist today? If fewer than three, is a strategy worth it yet?
4. **Check tenant filtering.** Find every query on a tenant-owned table. Is each one filtered by tenant? Write down any that aren't.
5. **List your in-memory events or after-response work.** What happens to each if the container stops halfway?

**Done check:** you have a short list of real findings with file names and one small fix you can make.

---

## 8. Recall questions (answer from memory first)

1. Why should the entry layer not contain business rules or database queries?
2. What does the Liskov rule say, and why is using a fake in tests not an example of it?
3. How are Dependency Inversion and Dependency Injection different?
4. When is a repository wrapper worth adding, and when not?
5. Why can in-memory events lose work, and what do you use instead for important work?

---

## 9. Interview questions

**Q1. How do Strategy and Factory support the Open/Closed rule?**
Strategy puts each behaviour behind the same contract. Factory picks the right one. Adding a behaviour means adding a class and registering it, without editing old code.

**Q2. Why isn't tenant filtering in one repository enough for multi-tenant safety?**
It only protects queries that go through it. A query that skips it can leak data. A database rule like row-level security works no matter what the app does.

**Q3. When would you avoid an in-memory event emitter?**
When losing an event has a real cost, like billing or outside notifications. A durable queue with retries is safer.

---

## 10. Same ideas in different tools (reference only)

| Idea | NestJS / TypeScript | Spring / Java | Go | Python (FastAPI / Django) |
| --- | --- | --- | --- | --- |
| Dependency injection | Built-in container, uses a token or class | Built-in container | Usually passed in by hand through constructors | Framework-provided or by hand |
| Repository | Wrapper around the ORM | Spring Data repositories | Plain structs with methods | Wrapper around the ORM |
| Events | Event emitter module | Application events | Channels or a message bus | Signals or a message bus |
| Layers | Controller, service, repository | Controller, service, repository | Handler, service, store | View, service, repository |

Interviewers rarely care which framework you used. They want your reasoning, the trade-offs, and when you would pick the simpler option.

---

## 11. Videos to watch

I can't confirm exact titles, so search these and pick a recent, well-reviewed video under 30 minutes:

- "SOLID principles explained"
- "Repository pattern explained"
- "Strategy pattern explained"
- "Observer pattern explained"

For a book alongside the videos: *A Philosophy of Software Design* by John Ousterhout.

---

## Answer key

1. The entry layer should only handle input and output. Rules and queries there get copied around and are hard to test and reuse.
2. A replacement must behave correctly everywhere the original did. A fake in tests is dependency injection. A replacement that crashes on a supported method breaks Liskov.
3. Inversion is the rule: depend on contracts. Injection is the technique: pass dependencies in from outside.
4. Worth it when it protects something (tenant rules) or hides messy queries. Not worth it for plain CRUD that the ORM already handles.
5. They live in memory, so a stopped process loses them. Use a durable queue with retries.
