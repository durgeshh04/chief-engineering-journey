# Day 1 Practice: Easy Analogies, Before/After & Scenario Questions

Use this companion sheet alongside `topic_01_architecture_solid_design_patterns.md` to turn the concepts into muscle memory.

---

## 1. Plain-English Analogies (Remember in 5 Seconds)

| Concept | Everyday Analogy | Why It Matters in NestJS |
| :--- | :--- | :--- |
| **Controller / Service / Repository** | **Restaurant:** Waiter (Controller) takes the order $\rightarrow$ Chef (Service) cooks the food $\rightarrow$ Pantry/Storekeeper (Repository) fetches ingredients. | Waiters shouldn't walk into the freezer to chop vegetables; controllers shouldn't run SQL queries. |
| **Single Responsibility (SRP)** | A **Swiss Army knife** breaks easily when you use it as a hammer; separate tools last longer. | Keep PDF generation, email sending, and DB queries in separate services. |
| **Repository Pattern** | A **universal power adapter**—your laptop plugs into the adapter without caring what wiring is behind the wall. | Your Service asks `repo.findById()` without caring if it's Prisma, TypeORM, or raw PostgreSQL. |
| **Strategy Pattern** | **Google Maps routes**—same destination (`navigate()`), different strategies (Car, Bike, Walking). | Swap between `EmailStrategy`, `WhatsAppStrategy`, and `SmsStrategy` using one shared `send()` method. |
| **Factory Pattern** | A **coffee vending machine**—you press `"latte"` or `"espresso"`, and it hands you the right cup without you building it yourself. | `notificationFactory.get('whatsapp')` picks and returns the right Strategy class. |
| **Observer Pattern** | **YouTube Subscribe button**—the creator uploads one video (`emit`), and 10,000 subscribers get notified automatically without the creator calling each person. | `OrdersService` emits `order.approved`; separate listeners send emails, write audit logs, and update stats. |

---

## 2. Before vs. After: Cleaning Up a Messy Service

### Before (Hard to test, violates SRP & Open/Closed)

```ts
@Injectable()
export class OrdersService {
  constructor(private readonly db: PrismaService) {}

  async approveOrder(tenantId: string, orderId: string, channel: string) {
    // 1. Raw DB query directly inside Service
    const order = await this.db.order.update({
      where: { id: orderId, tenantId },
      data: { status: 'APPROVED' },
    });

    // 2. Growing if/else chain for providers
    if (channel === 'email') {
      // 30 lines of SMTP / SES logic...
    } else if (channel === 'whatsapp') {
      // 30 lines of WhatsApp API logic...
    }

    // 3. Tight coupling to unrelated side effects
    await this.db.auditLog.create({ data: { action: 'ORDER_APPROVED', orderId } });
    return order;
  }
}
```

### After (Repository + Strategy/Factory + Observer)

```ts
@Injectable()
export class OrdersService {
  constructor(
    private readonly ordersRepo: OrdersRepository,
    private readonly eventEmitter: EventEmitter2,
  ) {}

  async approveOrder(tenantId: string, orderId: string, channel: 'email' | 'whatsapp') {
    const order = await this.ordersRepo.markApproved(tenantId, orderId);

    // Side effects (notifications, audit logs) listen independently
    this.eventEmitter.emit('order.approved', { tenantId, orderId, channel });

    return order;
  }
}
```

---

## 3. Scenario Practice Questions (Try Answering Before Checking!)

### Q1: Multi-Tenant Data Leak Prevention

In `chainagex-backend`, three developers keep forgetting to add `where: { tenantId }` to random Prisma queries inside `OrdersService`, `ReportsService`, and `InvoicesService`.

* **Question:** Which pattern fixes this at the root, and how?

### Q2: Adding a New Export Format

Today, your backend exports Daily Progress Reports (DPR) as **PDF**. Next month, clients want **Excel (XLSX)** and **CSV**. Currently, `ReportsService` has one giant `generateReport()` method with a 150-line `if/else` block.

* **Question:** Which **two** patterns work together here, and which SOLID principle do they protect?

### Q3: Slow Approval API Endpoint

When a project manager clicks **Approve Purchase Order**, the API takes **4.5 seconds** because it synchronously generates a PDF, uploads it to S3/GCS, sends an email, sends a WhatsApp message, and writes an audit log—all before returning `200 OK`.

* **Question:** Which pattern makes the API return in **<150 ms**? What is the one **production caveat** on Google Cloud Run?

### Q4: Circular Module Error

`VendorsModule` imports `OrdersModule` (to count vendor orders), and `OrdersModule` imports `VendorsModule` (to validate vendor status). NestJS crashes on boot, so a teammate adds `forwardRef(() => VendorsModule)`.

* **Question:** Why is `forwardRef()` a warning sign, and what are two cleaner ways to fix it?

---

## 4. Answers & Explanations

* **A1 — Repository Pattern:** Move all Prisma queries into dedicated repositories (e.g., `OrdersRepository`) where every method requires `tenantId: string` as its first argument. Developers can no longer accidentally write an unscoped query inside a service.
* **A2 — Strategy + Factory Patterns (Open/Closed Principle):** Create a `ReportExporter` interface with `export(data)` (Strategy), implement `PdfExporter`, `ExcelExporter`, and `CsvExporter`, and use a `ReportExporterFactory` to pick the right one based on the requested format. Adding CSV later requires a new class without touching existing PDF logic.
* **A3 — Observer Pattern (`EventEmitter2`):** Return `200 OK` immediately after saving the approval to PostgreSQL and emit `purchase_order.approved`. Let separate listeners handle PDF, email, WhatsApp, and audit logs asynchronously.
  * *Cloud Run Caveat:* In-memory events (`EventEmitter2`) can be lost if the container scales down or restarts mid-task. For critical workflows (billing, guaranteed emails), use a durable queue (**GCP Pub/Sub** or **BullMQ**).
* **A4 — Break the Cycle:** `forwardRef()` hides tight two-way coupling between modules. Cleaner fixes:
  1. Extract the shared query/logic into a third smaller module (e.g., `VendorOrdersQueryService` or a shared repository).
  2. Use **Observer events** so `OrdersModule` doesn't need to call `VendorsModule` directly when an order changes.