# Chapter 5, Topics 7 to 11: Request Lifecycle and API Reliability (Corrected)

These ideas work in any language or framework. Framework names (like NestJS) appear only in the table at the end.

Where a number is only a rule of thumb, it is marked **(rule of thumb)**.

---

## 1. The request lifecycle

**The problem:** if one function does login checks, input checks, logging, business rules, and error formatting, it becomes fragile. Forget one check and you may open a security hole.

**The idea:** every request goes through the same steps, in the same order, before and after your business code.

```text
Incoming request
      |
      v
1. Setup steps        request ID, body-size limit, body parsing, CORS, logging
      |
      v
2. Auth check         "Who are you? Are you allowed here?"   -> 401 / 403
      |
      v
3. Input validation   "Is the data the right shape and type?" -> 400
      |
      v
4. Business logic     rules and database work
      |
      v
5. Response wrapper   shape the response, record timing, remove internal fields
      |
      v
Error boundary        catches any failure above and returns one clean error shape
```

**Why this order:**

- **Auth before validation.** If someone is not logged in, they should not learn how your input rules work. Validation error messages can reveal field names and formats.
- **Validation before business logic.** By the time your logic runs, the data is already clean.
- **One error boundary.** Business code throws clear errors like "order not found". The boundary turns them into HTTP codes. Business code never needs to know about HTTP.

**A correction to a common belief:** auth does not stop big payloads from being parsed. In most frameworks the body is parsed in the setup step, before the auth check. To protect yourself from huge payloads, set a **body-size limit** at the setup step or at your proxy.

### The shared-service trap

Most frameworks create one shared copy of each service. Many requests use that same copy at the same time.

```ts
// BAD: this field is shared by every request
class ReportService {
  currentTenantId: string;

  async run(tenantId: string) {
    this.currentTenantId = tenantId;
    await slowDatabaseCall();
    return load(this.currentTenantId); // may now hold ANOTHER request's tenant
  }
}

// GOOD: pass the value in, keep it in a local variable
class ReportService {
  async run(tenantId: string) {
    await slowDatabaseCall();
    return load(tenantId);
  }
}
```

Rule: never store per-user or per-request data on a shared object.

Passing the tenant through every function can get tedious. Node has `AsyncLocalStorage`, which carries per-request data automatically. It is useful, but the cost is that the data becomes invisible in function signatures, so it is harder to see where it comes from. Another option is request-scoped services in your framework, but those rebuild their dependencies on every request and can slow things down.

---

## 2. REST API design

**The idea:** name your URLs after things (nouns), and let the HTTP method say what to do.

| Avoid (verbs in the URL) | Prefer | Meaning |
| :--- | :--- | :--- |
| `POST /getOrders` | `GET /api/v1/orders` | List orders |
| `POST /createOrder` | `POST /api/v1/orders` | Create an order |
| `POST /updateOrder/42` | `PATCH /api/v1/orders/42` | Change part of order 42 |
| `POST /deleteOrder/42` | `DELETE /api/v1/orders/42` | Delete order 42 |
| `GET /orders/42/approve` | `POST /api/v1/orders/42/approve` | Do an action |

**Actions that don't fit CRUD** (approve, cancel, submit): either use a clear action path like `POST /orders/42/approve`, or treat the action as a sub-resource like `POST /orders/42/approvals`. Pick one style and use it everywhere. Being consistent matters more than being "pure".

**Richardson Maturity Model (you only need to know the levels):**

- **Level 0:** one URL, the action is hidden in the body.
- **Level 1:** a separate URL for each resource.
- **Level 2:** proper HTTP methods plus correct status codes. **This is what most real APIs use.**
- **Level 3:** responses include links telling the client what it can do next (HATEOAS). Rare in normal web and mobile backends.

**Status code mistakes:**

- Returning `200 OK` with `{ "success": false }` inside the body. This hides failures from monitoring, alerts, and any generic client retry code.
- Mixing up `401` (not logged in or bad token) and `403` (logged in, but not allowed).
- Using `400` for a business conflict. Use `409 Conflict` when the request is valid but clashes with current state, for example "order already approved".

**Multi-tenant rule:** if a user asks for a record that belongs to **another tenant**, return **404**, not 403. A 403 tells the attacker "this exists, you just can't see it". A 404 reveals nothing. Use 403 only when the record is in the user's own tenant but they lack permission.

**Pick one status for validation errors and use it everywhere.** This guide uses `400`. Many teams use `422` instead. Either is fine. Mixing them is the mistake.

---

## 3. Idempotency and retries

**The problem:** the network can drop the response after the server has already saved the data. The app thinks it failed and retries. Now you have two orders, or a double charge.

**Idempotent means:** sending the same request once or ten times leaves the same final result.

| Method | Naturally safe to repeat? | Why |
| :--- | :--- | :--- |
| `GET` | Yes | Only reads |
| `PUT` | Yes | Replaces the whole thing with the same data |
| `DELETE` | Yes | Deleting twice leaves it deleted |
| `PATCH` | Depends | "Set status to APPROVED" is safe. "Add 1 to count" is not |
| `POST` | **No** | Creates something new each time |

### Making POST safe with an idempotency key

1. The client creates a random key (a UUID) when the user taps Submit, and sends it in a header: `Idempotency-Key: 9b1deb4d-...`
2. The server stores the key in a table that has a **unique constraint**.

```sql
CREATE TABLE idempotency_keys (
  tenant_id     uuid        NOT NULL,
  user_id       uuid        NOT NULL,
  endpoint      text        NOT NULL,
  key           text        NOT NULL,
  request_hash  text        NOT NULL,
  status        text        NOT NULL,   -- 'IN_PROGRESS' or 'DONE'
  response_body jsonb,
  expires_at    timestamptz NOT NULL,
  PRIMARY KEY (tenant_id, user_id, endpoint, key)
);
```

**How the flow works:**

1. **Claim the key first, in its own small transaction that commits right away.** Insert a row with status `IN_PROGRESS`.
   - Why a separate step? If the claim and the real work share one transaction, a second request cannot see the "in progress" row. It just waits on the unique index until the first finishes, then fails.
2. **If the insert fails, the key already exists. Look at the row:**
   - `DONE` and same request body: return the saved response. Do not run the work again.
   - `IN_PROGRESS`: return `409 Conflict` and tell the client to retry shortly.
   - Same key but a **different** request body (compare `request_hash`): return `400`. That is a client bug.
3. **Do the real work in a new transaction, and mark the key `DONE` with the saved response in that same transaction.** Then the work and the "done" mark succeed or fail together.

**Extra rules:**

- **Keys expire.** Delete them after a window such as 24 hours **(rule of thumb)**. If the server crashes while a key is `IN_PROGRESS`, treat it as stale after a timeout so the client can retry.
- **Scope the key** by tenant, user, and endpoint. The same key on a different endpoint is a different request.
- **Decide what happens when the first attempt fails.** Usually you delete the key (or mark it failed) so the client can retry with the same key.
- **A database transaction cannot cover an outside call.** If you call a payment gateway, a rollback will not undo the charge. Send your idempotency key to that service too, so it can protect itself.

### Retry rules

- **Retry only temporary failures:** timeouts, `429`, `502`, `503`, `504`.
- **Never retry** `400`, `401`, `403`, `404`. They will fail the same way again.
- **Retrying a POST is only safe if the endpoint is idempotent** (for example, it uses an idempotency key).
- **Respect the `Retry-After` header** when the server sends it.
- **Use a retry limit.** For example, 3 to 5 attempts **(rule of thumb)**, then stop and show an error.
- **Use exponential backoff with jitter.** Wait about 1s, 2s, 4s, plus a small random amount. Without the random part, many clients retry at the same second and knock a recovering server down again (the "thundering herd").

---

## 4. Error contracts

**The problem:** if each endpoint returns errors in a different shape, every screen needs its own error handling, and raw database errors can leak table names.

**The idea:** use one error shape for the whole API. The example below is a **custom** shape.

```json
{
  "statusCode": 409,
  "errorCode": "ORDER_ALREADY_APPROVED",
  "message": "This order is already approved and cannot be edited.",
  "requestId": "req_8f92c1a0",
  "timestamp": "2026-12-21T01:02:00Z",
  "path": "/api/v1/orders/42"
}
```

If you want an official standard instead, **RFC 9457 (Problem Details)** uses the fields `type`, `title`, `status`, `detail`, and `instance`, with the content type `application/problem+json`. You can add your own extra fields, like `errorCode` and `requestId`, on top of it.

**Why each field is there:**

- `statusCode`: matches the real HTTP status.
- `errorCode`: a fixed code that never changes. Frontend code checks this, not the English sentence, because the sentence may be reworded or translated.
- `message`: safe text a person can read. Never put SQL errors or stack traces here.
- `requestId`: lets you match what the user saw to the exact log line.

**Validation errors:** return all the bad fields at once as a list of `field` and `reason`, so users can fix everything in one try.

---

## 5. Pagination

**The problem:** returning 200,000 rows at once overloads memory, the database, and mobile connections.

### A. Offset pagination (`?page=3&limit=20`)

- **How it works:** skip the first N rows, return the next 20.
- **Good for:** small tables, or admin screens that need "jump to page 14" and a total page count. A common cutoff is around 10,000 rows **(rule of thumb)**, but it depends on your data.
- **Two real problems:**
  1. **Deep pages are slow.** The database still reads and throws away all the skipped rows.
  2. **Rows repeat or go missing.** If a new row is added while the user scrolls, everything shifts by one and the last item of page 1 appears again on page 2.

### B. Cursor pagination (`?cursor=...&limit=20`)

- **How it works:** the client sends back a bookmark (the last item it saw), and the server returns the items after it.

```sql
SELECT *
FROM orders
WHERE tenant_id = $1
  AND deleted_at IS NULL
  AND (created_at, id) < ($2, $3)      -- skip this line on the first page
ORDER BY created_at DESC, id DESC
LIMIT 21;                              -- ask for one extra row
```

- **The extra row** (21 instead of 20) tells you if there is a next page, without running a slow `COUNT(*)`.
- **Why `id` too?** Two rows can have the same `created_at`. Without a unique second column, rows can be skipped.
- **Index to support it:**

```sql
CREATE INDEX idx_orders_page
ON orders (tenant_id, created_at DESC, id DESC)
WHERE deleted_at IS NULL;
```

  Because the query filters out soft-deleted rows, a partial index like this one matches it. Check with `EXPLAIN ANALYZE` that the planner really uses it.

- **Why it wins at scale:** it jumps straight to the bookmark, so page 50,000 is as fast as page 1, and new rows don't shift your place.
- **Cost:** no "jump to page 12", and no cheap exact total.

### Cursor safety

- Make the cursor **opaque**. Encode the last `created_at` and `id` into one string, so clients don't build their own.
- **Treat the cursor as untrusted input.** Decode it, check it has the right shape and types, and reject it if it doesn't. Never put it straight into a query.
- **Tenant filtering still applies on every page request.** A cursor must never let someone step into another tenant's data.

---

## 6. Common mistakes

1. Storing per-request data (like `this.tenantId`) on a shared service.
2. Returning `200` for failures.
3. Doing idempotency checks in memory, or without a unique constraint in the database.
4. Putting the idempotency claim and the work in one transaction, so "in progress" is never visible.
5. Retrying `4xx` errors, retrying without jitter, or retrying without a limit.
6. Using offset pagination on big tables that keep growing, or running `COUNT(*)` on every scroll.
7. Paginating on `created_at` alone with no unique tie-breaker.
8. Returning 403 for another tenant's record instead of 404.
9. Using both `400` and `422` for validation errors with no clear rule.

---

## 7. Hands-on exercise on ChainageX (about 45 minutes)

Write down real file names for each finding.

1. **Trace one write endpoint** from request arriving, through auth, validation, service, and response or error. Is any check in the wrong place?
2. **Search shared services for mutable fields** set during a request (like `this.user` or `this.tenant`).
3. **Pick your 3 riskiest POST endpoints** (approvals, submissions, report creation). What happens today if a user on a weak connection taps twice, or the app retries after a timeout?
4. **Trigger a validation error, a not-found, and a database constraint error.** Do all three return the same shape, with a request ID and no stack trace?
5. **List every list endpoint.** Which use OFFSET? Which run `COUNT(*)` on every call? Which have no matching index like `(tenant_id, created_at, id)`?
6. **Try to read another tenant's record by ID.** Do you get 404 or 403?

**Done check:** you have a short list of real findings, plus one small fix you can make.

---

## 8. Recall questions (answer from memory first)

1. Why check auth before validating input? Does auth stop a huge body from being parsed?
2. Why is `this.currentUser` on a shared service dangerous?
3. Why is POST not naturally idempotent, and why isn't an in-memory map enough?
4. Why must the idempotency key be claimed in its own committed step?
5. Why add jitter to retries?
6. What are two problems with offset pagination, and why does cursor pagination need `id`?
7. Why return 404 for another tenant's record?

---

## 9. Interview questions

**Q1. How do you stop a retried `POST /payments` from running twice, even with concurrent requests?**
Require an `Idempotency-Key` and store it with a unique constraint (scoped by tenant, user, and endpoint). First, claim the key in a small committed step. Then do the work and mark the key done in one transaction. A retry that finds a finished key gets the saved response, and one that finds an in-progress key gets a 409. Also pass the key to any outside payment service.

**Q2. Why use a fixed `errorCode` in error responses?**
Messages change when wording or translations change. A fixed code lets clients react correctly without matching text.

**Q3. When would you still use offset pagination?**
For small or bounded data, or admin screens that need page numbers and totals. For big, growing lists and infinite scroll, use cursor pagination.

**Q4. A user asks for a record from another tenant. What do you return and why?**
404, so you don't confirm the record exists.

---

## 10. Same ideas in different frameworks (reference only)

The ideas are the same everywhere, but the **order and names differ** between frameworks. Check your framework's docs for its exact order.

| Idea | NestJS | Spring / Java | Go (net/http, Chi) | Python (FastAPI) |
| :--- | :--- | :--- | :--- | :--- |
| Setup steps | Middleware | Servlet Filter | Middleware | Middleware |
| Auth check | Guards | Spring Security filters | Auth middleware | Dependencies (`Depends`) |
| Input validation | Pipes + DTO | Bean Validation (`@Valid`) | Struct tags + validator | Pydantic models |
| Response wrapper | Interceptors | HandlerInterceptor | Middleware around the handler | Middleware / dependencies |
| Error boundary | Exception filters | `@ControllerAdvice` | Central error handler | Exception handlers |

---

## Answer key

1. Auth first so unauthenticated users learn nothing about your input rules. No: the body is usually parsed earlier, so use a body-size limit.
2. Many requests share one object, so one request can overwrite another's value.
3. POST creates something new each time. Memory is lost on restart and not shared across instances, so only a database constraint is reliable.
4. Otherwise other requests cannot see "in progress" until the first transaction ends, so they just block and then fail.
5. Without random delay, many clients retry together and overload the server.
6. Deep pages are slow, and rows repeat or go missing when data changes. Several rows can share the same `created_at`, so `id` breaks ties.
7. A 403 would confirm the record exists.
