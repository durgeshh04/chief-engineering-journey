# Topic 10: API Design & Communication Patterns (REST, GraphQL, gRPC, WebSockets & SSE)

## 1. Core Mental Model

Every distributed system has to answer two fundamental questions when services or clients communicate:
1. **Contract & Serialization Format:** How is data structured and encoded over the wire? (Human-readable JSON vs. compact binary Protobuf).
2. **Communication Direction:** Is it request-response, server-push only, or full-duplex two-way real-time streaming?

Choosing the wrong pattern creates painful bottlenecks (e.g., polling a REST endpoint every 2 seconds for live site updates, or exposing gRPC directly to mobile browsers without a gateway).

```
Client-Driven Request/Response:   REST (JSON/HTTP)  |  GraphQL (Typed Query/HTTP)  |  gRPC (Protobuf/HTTP2)
Server-to-Client Real-Time Push:  Server-Sent Events (SSE - 1-Way Stream)
Bi-Directional Real-Time:         WebSockets (WS - 2-Way Full-Duplex)
```

---

## 2. Synchronous Request-Response Patterns

### A. REST (Representational State Transfer)
* **How it works:** Resource-oriented URLs (`/api/v1/projects/:id/dpr`), standard HTTP verbs (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `429`, `500`), and JSON payloads.
* **Strengths:** Universal browser/mobile support, effortless HTTP caching (`ETag`, `Cache-Control`), simple debugging (`curl`, DevTools), and strict statelessness.
* **Weaknesses:**
  * **Over-fetching:** `GET /projects/12` returns 45 fields when the mobile card only needs `name` and `progress`.
  * **Under-fetching (Chatty APIs):** Rendering one dashboard screen requires 4 sequential calls (`/project`, `/contractors`, `/dpr-summary`, `/alerts`).

### B. GraphQL
* **How it works:** A single endpoint (`POST /graphql`) backed by a strongly typed schema where the client specifies the exact nested fields it wants in one query.
* **Strengths:** Eliminates over-fetching and under-fetching across diverse clients (Web dashboard vs. lightweight mobile app).
* **Weaknesses:**
  * **N+1 Database Query Trap:** Nested resolvers easily trigger hundreds of SQL queries unless mitigated with **DataLoader** batching.
  * **Broken HTTP Caching:** Because every query is a `POST /graphql`, standard CDN/browser URL caching does not work out of the box.
  * **Query Complexity Attacks:** Malicious deeply nested queries can exhaust backend CPU/DB unless query depth and cost limits are enforced.

### C. gRPC (Google Remote Procedure Call)
* **How it works:** Contract-first APIs defined in `.proto` files (**Protocol Buffers**), serialized into compact binary payloads, and transported exclusively over **HTTP/2** with multiplexing and bi-directional streaming.
* **Strengths:** **5x–10x smaller payloads** and much faster serialization/deserialization than JSON; strict auto-generated TypeScript/Go/Python client SDKs.
* **Weaknesses:** Not human-readable in network tabs; browsers cannot call raw gRPC directly without an Envoy `gRPC-Web` proxy.
* **Sweet Spot:** Internal **microservice-to-microservice** communication behind an API gateway.

---

## 3. Real-Time & Server-Push Patterns

### A. Short Polling vs. Long Polling
* **Short Polling:** Client hits `GET /status` every 3 seconds. Easy to implement, but wastes server CPU and DB reads when nothing has changed 95% of the time.
* **Long Polling:** Client sends `GET /status`, and the server holds the HTTP request open until new data arrives (or a 30s timeout hits), then responds and the client immediately reconnects.

### B. Server-Sent Events (SSE)
* **How it works:** Client opens a single standard HTTP request with `Accept: text/event-stream`. The server keeps the response stream open and pushes UTF-8 text events (`data: {...}\n\n`) whenever updates occur.
* **Strengths:** Runs over plain HTTP/1.1 or HTTP/2 (works cleanly through corporate firewalls and Cloud Run/CDNs), has **automatic browser reconnection** built into the native `EventSource` API, and supports event IDs (`Last-Event-ID`) to resume missed messages.
* **Weaknesses:** **One-way only** (Server $\rightarrow$ Client). Client still uses standard REST `POST` requests to send data back.
* **Sweet Spot:** Live dashboards, AI token streaming, notifications, and live progress bars (e.g., report generation or site telemetry feeds).

### C. WebSockets (`ws://` / `wss://`)
* **How it works:** Starts as an HTTP/1.1 `GET` request with `Upgrade: websocket` (`101 Switching Protocols`), upgrading the underlying TCP socket into a persistent, **full-duplex (two-way)** binary/text message pipe.
* **Strengths:** Ultra-low latency bi-directional messaging without HTTP header overhead per message.
* **Weaknesses:**
  * **Stateful Connections Break Horizontal Scaling:** If User A connects to Cloud Run Instance 1 and User B connects to Instance 2, Instance 1 cannot deliver a message to User B without a shared **Redis Pub/Sub** backplane.
  * **Load Balancer & Timeout Pain:** Requires sticky sessions or careful idle-timeout/ping-pong heartbeats (`30s`) so proxies do not silently drop idle sockets.

---

## 4. Side-by-Side Comparison

| Pattern | Transport & Format | Direction | Stateful? | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **REST** | HTTP/1.1–3 + JSON | Client $\rightarrow$ Server (1:1) | No (Stateless) | Public & mobile CRUD APIs, microservices |
| **GraphQL** | HTTP + JSON | Client $\rightarrow$ Server (1:1) | No (Stateless) | Complex UIs aggregating multiple entities |
| **gRPC** | HTTP/2 + Binary Protobuf | Client $\leftrightarrow$ Server (Streaming) | Optional | High-throughput internal microservices |
| **SSE** | HTTP + Text Event Stream | Server $\rightarrow$ Client (1-Way) | Yes (Open Stream) | Live feeds, notifications, AI streaming |
| **WebSockets** | TCP (`101 Upgrade`) + Frames | Client $\leftrightarrow$ Server (2-Way) | Yes (Persistent Socket) | Chat, multiplayer collaboration, live GPS |

---

## 5. Production REST API Design Checklist (Senior Standards)

1. **Idempotency Keys (`Idempotency-Key` header):**
   * Network retries on mobile connections can cause duplicate `POST` requests (e.g., creating duplicate Daily Progress Reports or double-charging payments). Store the `Idempotency-Key` in Redis/PostgreSQL for 24h and return the cached response on duplicate retries.
2. **Cursor-Based Pagination over Offset Pagination:**
   * `OFFSET 50000 LIMIT 20` forces PostgreSQL to scan and discard 50,000 rows (slowing down as tables grow) and causes duplicate/skipped items if new rows are inserted mid-scroll.
   * Use **Cursor (Keyset) Pagination**: `WHERE created_at < :cursor ORDER BY created_at DESC LIMIT 20`—uses an index seek ($O(\log n)$) regardless of page depth.
3. **Consistent Error Envelope (RFC 9457 Problem Details):**
   * Always return predictable JSON error shapes (`statusCode`, `errorCode`, `message`, `timestamp`, `path`, `requestId`) so frontends can handle validation and auth failures uniformly.
4. **URI Versioning (`/api/v1/...`):**
   * Never ship unversioned breaking changes to mobile apps—field users update apps slowly, so `v1` and `v2` often coexist during rollouts.

---

## 6. Hands-On PowerShell Verification (Windows)

### Exercise 1: Inspect REST Headers, Content-Type & Caching on Cloud Run
```powershell
curl.exe -sI "https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health" | Select-String -Pattern "HTTP/|content-type:|etag:|cache-control:|x-powered-by:"
```
*(Check whether `x-powered-by: Express` is exposed—best practice in NestJS is `app.disable('x-powered-by')` or `helmet()` so attackers cannot fingerprint your framework version.)*

### Exercise 2: Test a Live Server-Sent Events (SSE) Stream
Watch real-time HTTP streaming over a single open connection using Wikimedia's public live edit stream:
```powershell
curl.exe -sN "https://stream.wikimedia.org/v2/stream/recentchange" | Select-Object -First 12
```
*(Notice `-N` disables output buffering so events print line-by-line in real time over one persistent HTTP response without closing the connection.)*

---

## 7. Senior Engineer Interview Questions & Short Answers

**Q1: Why choose Server-Sent Events (SSE) over WebSockets for live notifications or dashboard status updates?**
**A:** SSE runs over standard HTTP without protocol upgrades, natively reconnects with `Last-Event-ID` recovery when mobile networks drop, works cleanly through standard L7 proxies/CDNs, and avoids WebSocket complexity when the client does not need to stream high-frequency binary messages back to the server.

**Q2: How do you scale WebSockets horizontally across 10 stateless Node.js/NestJS containers?**
**A:** Place a **Redis Pub/Sub** backplane behind the containers. When Instance 1 receives a message intended for a user connected to Instance 7, Instance 1 publishes the event to a Redis channel; all instances subscribe to Redis, and Instance 7 pushes the frame down its local open WebSocket to that user.

**Q3: Why does `OFFSET` pagination degrade in PostgreSQL at scale, and how do you fix it?**
**A:** PostgreSQL still has to fetch and count all `OFFSET` rows before discarding them, turning page 5,000 into a heavy scan. Switching to **cursor-based pagination** (`WHERE (created_at, id) < (:lastCreatedAt, :lastId)`) lets PostgreSQL jump directly to the exact B-Tree index position in $O(\log n)$ time.