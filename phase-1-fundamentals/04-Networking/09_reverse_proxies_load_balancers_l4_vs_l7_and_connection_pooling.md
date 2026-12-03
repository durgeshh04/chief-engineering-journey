# Topic 9: Reverse Proxies, Load Balancers (L4 vs. L7), and Connection Pooling

## 1. Core Mental Model

A **Forward Proxy** sits in front of **clients** (hiding who is making the request, like a corporate VPN or office proxy). A **Reverse Proxy** sits in front of **backend servers** (hiding which internal server actually handles the request).

In production, clients almost never connect directly to a Node.js/NestJS process. Instead, every incoming request hits an edge **Reverse Proxy / Load Balancer** first (Google Front End on Cloud Run, Nginx, Cloudflare, or AWS ALB), which handles TLS termination, slow-client buffering, traffic routing, and health checks before forwarding clean traffic to your application container.

```text
[ Client ] ── TLS + Public Internet ──► [ Reverse Proxy / LB ] ── Private Network ──► [ NestJS Instance 1 ]
                                              │  (TLS Termination)                 ──► [ NestJS Instance 2 ]
                                              │  (Health Checks)
                                              │  (Rate Limiting / Buffering)
```

---

## 2. L4 (Transport) vs. L7 (Application) Load Balancing

| Dimension | Layer 4 (L4) Load Balancer | Layer 7 (L7) Load Balancer |
| :--- | :--- | :--- |
| **OSI Layer** | Transport Layer (TCP / UDP) | Application Layer (HTTP / HTTPS / gRPC) |
| **Inspects** | Source/Dest IP address and TCP/UDP port only | HTTP headers, URL path (`/api/v1/*`), cookies, JWTs |
| **TLS Handling** | **TLS Passthrough:** forwards encrypted TCP packets untouched to backend | **TLS Termination:** decrypts HTTPS at the edge, inspects HTTP, re-encrypts or sends plain HTTP internally |
| **Routing Power** | Basic (IP + port forwarding) | Smart content-based routing (`/auth` $\rightarrow$ Auth Service, `/reports` $\rightarrow$ Report Worker) |
| **Speed & Overhead** | Ultra-fast packet forwarding, lowest CPU overhead | Slightly higher latency/CPU due to HTTP parsing and decryption |
| **Examples** | AWS Network Load Balancer (NLB), HAProxy (TCP mode), IPVS | Google Cloud Run Edge / External ALB, Nginx, Cloudflare, Envoy |

---

## 3. Why Production Backends Always Put a Reverse Proxy in Front of Node.js

1. **Slow Client Protection (Buffering):**
   * Mobile users on weak 3G/4G connections trickle request payloads slowly. Without a reverse proxy, a slow client ties up a Node.js event-loop socket for seconds. Nginx/Cloud Run buffers the entire request body at the edge first and hands it to NestJS in milliseconds.
2. **TLS Offloading:**
   * Asymmetric cryptography (RSA/ECDSA handshakes) is CPU-heavy. Offloading TLS termination to the edge proxy frees your single-threaded Node.js event loop to focus strictly on business logic and database queries.
3. **Zero-Downtime Deployments & Health Checks:**
   * The load balancer continuously polls `/api/v1/health`. During a new Cloud Run revision rollout, traffic shifts gradually to healthy new containers while draining in-flight requests from old containers (`SIGTERM`).
4. **Header Injection (`X-Forwarded-*`):**
   * Because the proxy terminates the client's connection and opens a *new* internal connection to your container, `req.ip` inside NestJS would look like the proxy's internal IP (`10.x.x.x`) unless the proxy injects:
     * `X-Forwarded-For`: Original client IP address
     * `X-Forwarded-Proto`: `https` (critical when validating secure cookies or building redirect URLs)
     * `X-Forwarded-Host`: Original domain requested by the client

---

## 4. Load Balancing Algorithms & Sticky Sessions

* **Round Robin:** Cycles sequentially through healthy instances ($1 \rightarrow 2 \rightarrow 3 \rightarrow 1$). Works well when all requests have roughly equal CPU/DB cost.
* **Least Connections / Least Outstanding Requests (Cloud Run default):** Routes incoming requests to the instance with the fewest active requests—prevents overloading a container currently busy generating a heavy PDF/Excel report.
* **IP Hash / Sticky Sessions:** Routes the same client IP or session cookie to the exact same backend instance. **Anti-pattern for stateless REST APIs**—store session/auth state in JWTs or Redis instead so any container can serve any request during autoscaling.

---

## 5. Production Pitfalls & Backend Configuration

* **Trust Proxy Misconfiguration:**
  * In Express/NestJS, `req.ip` ignores `X-Forwarded-For` unless `app.set('trust proxy', 1)` is configured. Without it, rate limiters (`@nestjs/throttler`) treat the Google Cloud load balancer's internal IP as a single user and accidentally rate-limit **all** your users at once.
* **Keep-Alive Timeout Race Condition (`502 Bad Gateway`):**
  * If Node.js closes an idle HTTP keep-alive socket (`keepAliveTimeout` defaults to **5 seconds** in Node) at the exact millisecond the load balancer reuses that connection for a new request, the proxy returns `502 Bad Gateway`. Always set `server.keepAliveTimeout` higher than the upstream load balancer's idle timeout (e.g., `65000` ms).
* **Database Connection Exhaustion Under Autoscaling:**
  * Load balancers scale app containers horizontally (e.g., $1 \rightarrow 20$ Cloud Run instances), while PostgreSQL has a hard `max_connections` cap (often `100`). If each container opens a pool of `20` DB connections, just `6` instances crash PostgreSQL (`too many clients already`). Keep per-instance pool sizes small (e.g., `5–10`) or use a connection pooler (PgBouncer / Cloud SQL Auth Proxy).

---

## 6. Hands-On PowerShell Verification (Windows)

### Exercise 1: Inspect Edge Proxy & Trace Headers on Cloud Run
```powershell
curl.exe -sI "https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health" | Select-String -Pattern "server:|via:|alt-svc:|x-cloud-trace-context:"
```
**What to look for:**
* `server: Google Frontend` and `x-cloud-trace-context`—proof that Google's L7 reverse proxy intercepted, logged, and tagged your request before NestJS ever saw it.

### Exercise 2: Test Connection Reuse Across Multiple Requests
```powershell
curl.exe -s -o NUL -w "Req 1 Connect: %{time_connect}s | TTFB: %{time_starttransfer}s`n" "https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health" --next -s -o NUL -w "Req 2 Connect: %{time_connect}s | TTFB: %{time_starttransfer}s`n" "https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health"
```
**What to look for:**
* `Req 2 Connect` drops to `0.000000s` because `curl` reuses the pooled connection to the edge proxy without paying another TCP/TLS handshake.

---

## 7. Senior Engineer Interview Questions & Short Answers

**Q1: Why might your NestJS rate limiter block every user simultaneously right after deploying behind a load balancer?**

**A:** The reverse proxy terminates the client's TCP connection and opens its own internal connection to NestJS. Without `trust proxy` enabled, NestJS reads the load balancer's internal IP instead of the `X-Forwarded-For` header, lumping all global traffic under one IP bucket.

**Q2: You get intermittent `502 Bad Gateway` errors under light traffic on a Node.js service behind an L7 load balancer. What is the first timeout mismatch to check?**

**A:** Node.js's default `server.keepAliveTimeout` (`5s`) being shorter than the load balancer's idle pool timeout (often `60s`), causing Node to send a TCP `FIN` packet right as the proxy sends a new HTTP request on that reused socket.

**Q3: When would you choose an L4 Network Load Balancer over an L7 Application Load Balancer?**

**A:** When handling non-HTTP TCP/UDP protocols (databases, MQTT/IoT, custom binary protocols), ultra-high throughput with minimal latency, or compliance requirements demanding end-to-end TLS passthrough directly to the backend instance.