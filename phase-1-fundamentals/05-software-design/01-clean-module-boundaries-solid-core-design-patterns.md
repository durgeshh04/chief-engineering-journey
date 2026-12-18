# Topic 1: Clean Module Boundaries, SOLID Principles & Core Design Patterns

## 1. Core Mental Model

As a NestJS backend grows from 5 endpoints to 100+, the #1 threat isn't raw database speed—it's **accidental coupling**: changing one line in `OrdersService` breaks PDF generation, email notifications, and tenant filtering simultaneously.

Clean software design solves this by enforcing **one-way dependencies** across strict layers inside each feature module:

```text
[ Controller (HTTP Layer) ]
            │  Validates DTOs, maps HTTP status codes, calls Service
            ▼
[ Service (Business Logic) ] ── emits events ──► [ Event Listeners (Observer) ]
            │  Enforces domain rules, transactions, orchestration
            ▼
[ Repository (Data Access) ]
            │  Encapsulates SQL/ORM queries & tenant scoping
            ▼
[ PostgreSQL / External APIs ]
```

* **Structure by Feature (Domain), Not by Technical Layer:** Group files into `orders/`, `vendors/`, `materials/` (each holding its own controller, service, repository, and DTOs) instead of giant top-level `controllers/` and `services/` folders.
* **DTO vs. Entity:** Never return a raw database entity straight from a controller. DTOs protect internal columns (`passwordHash`, internal flags) and decouple your API contract from database migrations.
* **Avoid `forwardRef()`:** Circular dependencies between NestJS modules are a design smell—extract shared logic into a lower-level service or decouple with domain events.

---

## 2. SOLID Principles Applied to NestJS

Think of SOLID as five practical guardrails that keep NestJS services small, testable, and safe to change:

| Principle | Plain Meaning | In NestJS / `chainagex-backend` |
| :--- | :--- | :--- |
| **S — Single Responsibility** | One reason to change | Split PDF generation, email sending, and order math out of `OrdersService` into focused services. |
| **O — Open/Closed** | Open for extension, closed for modification | Adding a new notification channel (e.g., WhatsApp) adds a *new class* instead of editing a growing `if/else` block. |
| **L — Liskov Substitution** | Subtypes safely replace base types | Any `MockOrderRepository` or `S3StorageService` can swap in for the real implementation during tests without breaking callers. |
| **I — Interface Segregation** | Small, focused interfaces | Prefer focused interfaces (`ReadableRepo`, `WritableRepo`) over one bloated interface with 20 unused methods. |
| **D — Dependency Inversion** | Depend on abstractions, not concretions | Inject abstract tokens/interfaces via NestJS DI instead of hardcoding `new EmailService()` inside a service. |

---

## 3. Repository Pattern (Data Access Abstraction)

The **Repository Pattern** wraps ORM/SQL calls behind domain-focused method names so business logic never cares whether you use TypeORM, Prisma, or raw SQL.

```ts
@Injectable()
export class OrdersRepository {
  constructor(private readonly db: PrismaService) {}

  findActiveByTenant(tenantId: string, orderId: string) {
    return this.db.order.findFirst({
      where: { id: orderId, tenantId, deletedAt: null },
    });
  }
}
```

* **Why it matters in multi-tenant SaaS:** You enforce `tenantId` isolation and soft-delete filters (`deletedAt: null`) in **one single place**, eliminating accidental cross-tenant data leaks.
* **Testing payoff:** Unit-test `OrdersService` in milliseconds by mocking `OrdersRepository` without spinning up PostgreSQL.

---

## 4. Strategy + Factory Patterns (Interchangeable Behaviors)

In real NestJS applications, **Strategy** and **Factory** almost always work together:

* **Strategy** defines a shared interface and separate classes for each algorithm/provider (eliminating giant `if/else` chains).
* **Factory** centralizes *which* concrete Strategy class to return at runtime.

```ts
// 1. Common Strategy Contract
export interface NotificationStrategy {
  send(to: string, message: string): Promise<void>;
}

// 2. Concrete Strategies
@Injectable()
export class EmailStrategy implements NotificationStrategy {
  async send(to: string, message: string) { /* send via SES/SMTP */ }
}

@Injectable()
export class WhatsAppStrategy implements NotificationStrategy {
  async send(to: string, message: string) { /* send via WhatsApp API */ }
}

// 3. Factory Selector
@Injectable()
export class NotificationFactory {
  constructor(
    private readonly email: EmailStrategy,
    private readonly whatsapp: WhatsAppStrategy,
  ) {}

  get(channel: 'email' | 'whatsapp'): NotificationStrategy {
    if (channel === 'whatsapp') return this.whatsapp;
    return this.email;
  }
}
```

* **Rule of Three (Anti-Over-Engineering):** Don't build a Factory + Strategy for a single implementation "just in case." Wait until you actually have 2–3 interchangeable variations.

---

## 5. Observer Pattern (Event-Driven Decoupling)

When an important domain action completes (e.g., `order.approved`), the service should **emit an event** instead of directly importing and calling `EmailService`, `AuditLogService`, and `InventoryService`.

```ts
// Producer (OrdersService)
this.eventEmitter.emit('order.approved', { orderId, tenantId, approvedBy });

// Consumer (AuditListener) — completely decoupled from OrdersModule
@OnEvent('order.approved', { async: true })
async handleOrderApproved(payload: OrderApprovedEvent) {
  await this.auditLog.record(payload);
}
```

* **In NestJS:** Use `@nestjs/event-emitter` (`EventEmitter2`).
* **Payoff:** Keeps core API endpoints fast and stops one module from importing half the application.
* **Production caveat:** In-memory events (`EventEmitter2`) are lost if the Cloud Run container restarts mid-execution. For critical workflows (billing, PDF exports, external webhooks), publish to a durable queue (**Pub/Sub, BullMQ, or Redis Streams**).

---

## 6. Hands-On Codebase Audit (5-Minute Exercise for `chainagex-backend`)

Run these three quick checks inside your local `chainagex-backend` repo tomorrow:

1. **Find Bloated Services (Single Responsibility check):** Look for any `*.service.ts` file over **300–400 lines**—identify one secondary responsibility (PDF/Excel export, email, or raw SQL building) that could be extracted.
2. **Check for Circular Imports:** Search your repo for `forwardRef` (`grep -rn "forwardRef" src/`). Each hit marks a module boundary that can be cleaned up with a shared service or event.
3. **Spot `if/else` Provider Chains:** Search for repeated `switch` or `if/else` blocks checking `type`, `channel`, `role`, or `provider`—those are prime candidates for **Strategy + Factory**.

---

## 7. Senior Engineer Interview Questions & Short Answers

**Q1: Why should controllers never contain database queries or business logic?** **A:** Controllers exist strictly to handle HTTP concerns (parsing params, validating DTOs, mapping status codes). Keeping business rules in services and queries in repositories lets you reuse the same logic across REST endpoints, cron jobs, and message queue workers, and makes unit testing trivial without HTTP mocking.

**Q2: How do the Strategy and Factory patterns work together to satisfy the Open/Closed Principle?** **A:** Strategy encapsulates each varying behavior behind a shared interface, and Factory selects the right implementation at runtime. Adding a new behavior only requires creating a new Strategy class and registering it—existing business logic stays untouched.

**Q3: When is NestJS `EventEmitter2` (in-memory Observer) risky in production?** **A:** Because events live inside Node.js memory. If a container crashes or scales down during a Cloud Run deployment before an async listener finishes, that event is permanently lost. Critical side effects require a durable broker like GCP Pub/Sub, SQS, or BullMQ.