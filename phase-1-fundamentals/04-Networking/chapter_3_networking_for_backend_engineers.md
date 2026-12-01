# Chapter 3: Networking for Backend Engineers

> **Complete Topic-by-Topic Notes, PowerShell Commands, Full Request Lifecycle, Interview Q&As & Capstone Project**

*Why networking separates strong engineers from average coders: Any developer can write a controller on `localhost:3000`. Strong backend engineers know what happens when DNS caches expire, TLS handshakes fail, load balancers drop WebSockets, or CORS blocks a frontend request.*

---

## 1. The Layered Model (Four-Layer TCP/IP)

Sending data across the internet works like mailing a letter inside nested envelopes. Each layer wraps the data from the layer above it and adds its own address label:

| Layer | Protocols | What It Adds & Its Job |
| :--- | :--- | :--- |
| **4. Application** | HTTP, HTTPS, DNS, WebSockets | Creates the actual message (JSON payload, HTTP headers). |
| **3. Transport** | TCP, UDP | Adds **Port numbers** to pick the exact app; guarantees delivery (TCP). |
| **2. Internet** | IP (IPv4, IPv6) | Adds **IP addresses** to route packets from source to destination across routers. |
| **1. Network Access** | Ethernet, Wi-Fi, ARP | Moves raw bits hop-by-hop using hardware **MAC addresses**. |

> **Interview Q1:** How do MAC addresses and IP addresses work together when your laptop calls an API?  
> **Answer:** The destination **IP address** stays constant across the entire journey from your laptop to the cloud server, while the **MAC address** changes at every single router hop (e.g., laptop Wi-Fi card $\rightarrow$ home router $\rightarrow$ ISP router) to physically move the frame to the next device.

---

## 2. IP Addresses, Ports & IPv4 vs. IPv6

* **IP Address:** Identifies the machine on the network. **Private IPs** (`192.168.x.x`, `10.x.x.x`) work inside your home Wi-Fi or cloud VPC; your router uses **NAT (Network Address Translation)** to share one **Public IP** with the internet.
* **Port Number (0–65535):** Identifies the exact program running on that machine. Common ports: `80` (HTTP), `443` (HTTPS), `53` (DNS), `5432` (PostgreSQL), `6379` (Redis).
* **IPv4 vs. IPv6:** IPv4 uses 32-bit numbers like `34.143.73.2` (~4.3 billion addresses, completely exhausted). IPv6 uses 128-bit hexadecimal addresses like `2600:1900:4244:200::` (340 undecillion addresses—enough for every grain of sand on Earth without needing NAT).

> **Interview Q2:** Why do we need both an IP address and a Port number?  
> **Answer:** An IP address routes traffic to the correct server machine on the network, while the Port number routes that traffic to the specific software process listening on that machine (such as Nginx on `443` vs. PostgreSQL on `5432`).

---

## 3. TCP: 3-Way Handshake, Sequence Numbers, Retransmission & Closing

TCP builds a reliable, ordered connection over messy internet cables:

1. **3-Way Handshake (Opening):**
   * `SYN`: Client sends a random starting sequence number.
   * `SYN-ACK`: Server replies with its own sequence number and acknowledges the client's.
   * `ACK`: Client confirms $\rightarrow$ connection is `ESTABLISHED` (costs 1 Round-Trip Time).
2. **Sequence Numbers & Retransmission:** Every byte sent gets a sequence number. The receiver sends back `ACK` receipts. If a packet drops on bad Wi-Fi, the sender's timer expires (or it receives 3 duplicate `ACK`s) and automatically resends only the missing piece.
3. **Closing (4-Way `FIN`):** Both sides send `FIN` and `ACK` messages to finish sending remaining bytes cleanly, entering `TIME_WAIT` briefly so delayed packets don't collide with new connections.

> **Interview Q3:** Why does TCP need a 3-way handshake instead of a 2-way handshake?  
> **Answer:** Both the client and server must confirm that two-way communication works and synchronize their initial sequence numbers. A 2-way handshake would confirm the client can reach the server, but the server wouldn't know if the client received its reply.

---

## 4. TCP vs. UDP

| Feature | TCP | UDP |
| :--- | :--- | :--- |
| **Reliability** | Guaranteed delivery & strict ordering | Best-effort; packets can drop or arrive out of order |
| **Speed / Overhead** | Higher overhead (handshake, ACKs, flow control) | Minimal overhead (tiny 8-byte header, zero handshake) |
| **Use Cases** | REST APIs, HTTPS, PostgreSQL, file downloads | DNS lookups, live video calls, gaming, HTTP/3 (QUIC) |

> **Interview Q4:** Why is UDP preferred over TCP for live video calls and online gaming?  
> **Answer:** In live video or gaming, waiting 300ms for TCP to pause and retransmit a dropped frame ruins the real-time experience. UDP skips retransmissions and head-of-line blocking so the newest frames arrive immediately.

---

## 5. DNS: Resolution, Caching & TTL

**DNS (Domain Name System)** is the internet's phonebook, translating human names (`api.chainagex.com`) into IP addresses over **UDP Port 53**.

* **Lookup Chain:** Local Browser/OS Cache $\rightarrow$ **Recursive Resolver** (`8.8.8.8` / `1.1.1.1`) $\rightarrow$ **Root Server (`.`)** $\rightarrow$ **TLD Server (`.com`)** $\rightarrow$ **Authoritative Nameserver** (Vercel/Cloudflare).
* **Key Records:**
  * `A`: Maps domain to an IPv4 address.
  * `AAAA`: Maps domain to an IPv6 address.
  * `CNAME`: Alias to another domain (cannot be used on bare root domain `@`).
  * `TXT`: Domain verification & `SPF`/`DKIM` email security.
* **TTL (Time to Live):** Seconds a resolver caches an answer before asking again. Lower TTL to `60s` 24 hours before migrating servers so users switch smoothly.

> **Interview Q5:** Why can't you put a `CNAME` record on a root domain like `example.com`?  
> **Answer:** DNS rules forbid a `CNAME` record from coexisting with any other record on the same node. Because a root domain must contain `NS` and `SOA` records, you must use an `A` record (or provider ALIAS flattening) at the root and reserve `CNAME` for subdomains.

---

## 6. HTTP: Structure, Methods, Status Codes, Keep-Alive & HTTP/1.1 vs. 2 vs. 3

* **Structure:** Request Line (`POST /orders HTTP/2`) + Headers (`Authorization`, `Content-Type`) + JSON Body.
* **Idempotency:** `GET`, `PUT`, and `DELETE` produce the same result if retried 10 times; `POST` is not idempotent.
* **Status Codes:**
  * `200` OK, `201` Created
  * `301` Permanent Redirect
  * `400` Bad Request, `401` Unauthorized (not logged in), `403` Forbidden (logged in, wrong role), `404` Not Found, `429` Rate Limited
  * `500` Server Bug, `502`/`503` Gateway/Server Unavailable
* **Keep-Alive:** Reuses the same open TCP connection across multiple API calls instead of paying the 3-way handshake cost every time.
* **Evolution:**
  * **HTTP/1.1:** Sends 1 request at a time per TCP connection.
  * **HTTP/2:** Multiplexes dozens of parallel streams over 1 TCP connection (still suffers from TCP head-of-line blocking if 1 packet drops).
  * **HTTP/3:** Runs over **QUIC (UDP)** so one lost packet never stalls other streams.

> **Interview Q6:** What is the difference between `401 Unauthorized` and `403 Forbidden`?  
> **Answer:** `401` means authentication failed—the request lacks valid credentials (missing or expired JWT). `403` means authorization failed—the server authenticated who the user is, but their role lacks permission to access the resource.

---

## 7. TLS & HTTPS: The Handshake, Certificates & Protection

**HTTPS** wraps HTTP inside an encrypted **TLS 1.3** tunnel on Port `443`. It protects three things:
1. **Confidentiality:** Nobody on public Wi-Fi can read your tokens or JSON.
2. **Integrity:** Nobody can tamper with packets in transit.
3. **Authenticity:** Proves you are talking to the real server, not an impostor.

**How the TLS Handshake works fast:** During the handshake, the server sends its signed **TLS Certificate** (containing its Public Key). Both sides use slow **Asymmetric Encryption** once to verify identity and securely derive a shared secret key, then immediately switch to ultra-fast **Symmetric Encryption** for all API data.

> **Interview Q7:** Why does HTTPS combine Asymmetric and Symmetric encryption instead of using only Asymmetric encryption?  
> **Answer:** Asymmetric cryptography (public/private keys) solves the key-exchange and identity verification problem over an untrusted network, but is computationally expensive. Once a shared session key is established, switching to symmetric encryption (AES) provides much higher throughput and lower CPU load.

---

## 8. Load Balancers & Reverse Proxies

* **Reverse Proxy (Nginx, Caddy, Envoy):** Sits in front of your Node.js app, hiding your internal ports, terminating HTTPS/TLS encryption, compressing responses (Gzip/Brotli), and serving static files.
* **Load Balancer:** Distributes incoming traffic across multiple backend container instances using algorithms like **Round Robin**, **Least Connections**, or **IP Hash**, while automatically removing unhealthy containers via `/health` checks.
* **L4 vs. L7 Load Balancing:** Layer 4 routes blindly based on IP/Port (ultra-fast TCP forwarding). Layer 7 inspects HTTP paths and headers (e.g., routing `/api/payments` to Service A and `/api/orders` to Service B).

> **Interview Q8:** What is the difference between a Forward Proxy and a Reverse Proxy?  
> **Answer:** A **Forward Proxy** sits in front of clients (like a corporate VPN) to hide client identities from the internet. A **Reverse Proxy** sits in front of backend servers (like Nginx or Cloud Run's load balancer) to handle TLS termination, routing, caching, and load distribution.

---

## 9. WebSockets

Standard HTTP is client-driven: the server can never speak unless the client asks first. For live chat, live delivery tracking, or real-time dashboards, constantly polling every second wastes bandwidth.

**WebSockets** start as a normal HTTP request with an `Upgrade: websocket` header (returning `101 Switching Protocols`). Once upgraded, that same TCP connection stays open as a **full-duplex (two-way)** pipe where both the browser and Node.js server can push messages at any millisecond.

*Scaling tip:* Because WebSockets hold stateful connections in memory, scaling across 3 Node containers requires a **Redis Pub/Sub adapter** so a message sent to Container 1 reaches a user connected to Container 2! (If you only need one-way server-to-browser updates, **Server-Sent Events (SSE)** is simpler and works over standard HTTP).

> **Interview Q9:** How do you scale a WebSocket server horizontally across multiple Node.js instances?  
> **Answer:** Since each WebSocket client maintains a persistent TCP connection to one specific server instance, introduce a shared message broker like **Redis Pub/Sub** so instances broadcast events to each other and deliver messages to whichever instance holds the target socket.

---

## 10. Tracing One Full Request: From User's Tap to Your Controller

Follow every step when a user taps **"Create Order"** on their phone:

1. **DNS Resolution:** Phone checks local cache, then queries `8.8.8.8` (UDP `:53`) to get the Public IP of `api.yourapp.com`.
2. **Local Hop & NAT:** Phone sends frames over Wi-Fi using the router's MAC address; router swaps private IP for its public IP via NAT.
3. **TCP + TLS Handshake:** Phone and Cloud Load Balancer complete the TCP 3-way handshake (`:443`) and TLS 1.3 handshake (or reuse an existing HTTP/2 connection via Keep-Alive).
4. **Reverse Proxy / Load Balancer:** Google Frontend / Nginx decrypts TLS, adds `X-Forwarded-For` (real client IP), and forwards plain HTTP over a private VPC network to a healthy NestJS container on port `8080`.
5. **NestJS Pipeline:** Request enters libuv's `epoll` loop $\rightarrow$ Express parses JSON body $\rightarrow$ Guards verify the JWT $\rightarrow$ ValidationPipe checks the DTO $\rightarrow$ Controller calls Service.
6. **Database Query & Response:** Service grabs an open connection from the PostgreSQL pool (`:5432`), runs the `INSERT` transaction, and returns `201 Created` back down the same encrypted pipe to update the user's screen in ~80ms!

> **Interview Q10:** Why do backend servers behind a load balancer check `X-Forwarded-For` instead of `req.socket.remoteAddress`?  
> **Answer:** Behind a reverse proxy or load balancer, `remoteAddress` shows the internal IP of the load balancer itself. The proxy appends the real client's IP into the `X-Forwarded-For` header so rate limiters and audit logs see the true user IP.

---

## Senior Engineer Bonus: CORS & Rate Limiting in Production

**CORS (Cross-Origin Resource Sharing)** is enforced by the *browser*, not Postman or `curl`. When your frontend on `app.com` sends a JSON `POST` with an `Authorization` header to `api.com`, the browser first sends an `OPTIONS` **preflight request** asking if `app.com` is allowed. Always configure explicit allowed origins (never `*` with credentials) and protect public endpoints with a Redis-backed **Token Bucket Rate Limiter** (returning `429 Too Many Requests`).

---

## Hands-On Practice Drills (Windows PowerShell)

1. **Full DNS & TLS Trace:**
   ```powershell
   curl.exe -v https://google.com -o NUL
   ```
   Identify the exact lines showing DNS IP resolution, TCP connection establishment, TLS version negotiation, and HTTP response headers.

2. **Inspect Live Socket States:**
   ```powershell
   netstat -ano -p TCP
   ```
   Run while loading a heavy webpage and spot connections in `SYN_SENT`, `ESTABLISHED`, and `TIME_WAIT`.

3. **Test CORS Preflight Manually:**
   ```powershell
   curl.exe -i -X OPTIONS -H "Origin: https://evil.com" -H "Access-Control-Request-Method: POST" http://localhost:3000/api/v1/health
   ```
   Run against your local backend to inspect your `Access-Control-Allow-Origin` response header.

---

## Chapter 3 Capstone Project: Mini Reverse Proxy & Rate-Limited API Gateway

**Goal:** Build a lightweight Node.js Reverse Proxy + Load Balancer in front of two local backend instances so you understand Nginx and Cloud Run load balancers from the inside out.

* **Two Upstream Servers:** Run two simple HTTP servers on ports `4001` and `4002` that return their port ID and a `/health` endpoint.
* **Round-Robin Load Balancer (Port `8080`):** Forward incoming requests alternately between `4001` and `4002` using Node's `http.request` stream piping, injecting `X-Forwarded-For` and `X-Request-Id` headers.
* **Active Health Checks:** Ping `/health` on both upstreams every 5 seconds; if you kill server `4002`, your gateway automatically routes 100% of traffic to `4001` with zero failed requests.
* **Sliding-Window Rate Limiter:** Limit each client IP to 10 requests per minute at the gateway layer, returning `429 Too Many Requests` with a `Retry-After` header when exceeded.