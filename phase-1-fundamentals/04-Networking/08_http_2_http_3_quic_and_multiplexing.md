# Topic 8: HTTP/2, HTTP/3 (QUIC), and Multiplexing

## 1. Why HTTP/1.1 Hit a Wall

To understand why **HTTP/2** and **HTTP/3** exist, look at how **HTTP/1.1** handles a modern web page or dashboard that needs to load 40 assets (JSON APIs, JS bundles, CSS, images) at the same time:

* **One Request at a Time per TCP Connection:** In HTTP/1.1, a single TCP connection can only process **one request-response cycle at a time**. Request #2 cannot start until Request #1 finishes downloading completely.
* **Application-Level Head-of-Line (HoL) Blocking:** If Request #1 is a slow analytics endpoint taking 2 seconds, Requests #2, #3, and #4 sit stuck behind it in the queue—even if they only take 20 ms.
* **The Browser Workaround (6 Parallel Connections):** Browsers hacked around this by opening up to **6 separate TCP connections per domain**. That meant paying **6 TCP handshakes + 6 TLS handshakes** and wasting memory/CPU on both the client and backend server.
* **Bloated Plain-Text Headers:** Every HTTP/1.1 request re-sent identical verbose text headers (`User-Agent`, `Cookie`, `Authorization`, `Accept`) uncompressed on every single call.

---

## 2. How HTTP/2 Fixes It (Binary Framing & Multiplexing)

**HTTP/2** (standardized in 2015) kept HTTP semantics intact (methods like `GET`/`POST`, status codes `200`/`404`, headers, and URLs are unchanged) while completely redesigning **how bytes move over the wire**.

### Core Upgrades in HTTP/2

1. **Binary Framing Layer (Instead of Plain Text):**
   * HTTP/1.1 sends human-readable text separated by newlines (`\r\n`).
   * HTTP/2 breaks every request and response into tiny binary **Frames** (`HEADERS` frame, `DATA` frame) tagged with a unique **Stream ID** (e.g., Stream `1`, Stream `3`, Stream `5`).
2. **Multiplexing over a Single TCP Connection:**
   * Instead of opening 6 TCP connections, HTTP/2 opens **1 single TCP + TLS connection** per domain.
   * Multiple requests and responses are chopped into interleaved frames and sent **simultaneously** over that one pipe, then reassembled by Stream ID at the receiver.
   * A slow API call on Stream `1` no longer blocks fast API calls on Streams `3` and `5` at the HTTP layer.
3. **HPACK Header Compression:**
   * Compresses repetitive HTTP headers using Huffman coding and a shared dynamic lookup table between client and server—shrinking multi-kilobyte `Cookie` and `Authorization` headers down to a few bytes on repeat requests.
4. **Prioritization:**
   * Browsers can mark critical CSS/JSON streams as higher priority than background images so the server sends critical frames first.

```text
HTTP/1.1 (Sequential — Slow Request #1 Blocks #2 & #3):
TCP Conn 1: [── Req 1 (Slow 500ms) ──][─ Req 2 ─][─ Req 3 ─]

HTTP/2 (Multiplexed — Interleaved Frames on 1 Connection):
TCP Conn 1: [S1:Hdr][S3:Hdr][S5:Hdr][S3:Data][S5:Data][S1:Data][S1:Data]
             ▲ Streams 3 & 5 finish immediately while Stream 1 continues!
```

---

## 3. The Hidden Flaw in HTTP/2: TCP Head-of-Line Blocking

HTTP/2 solved blocking at the **HTTP layer**, but because it still runs on top of **TCP**, it inherited a transport-layer bottleneck:

* **TCP sees only one single byte stream:** TCP has no idea that Stream `1`, Stream `3`, and Stream `5` are independent API requests.
* **One Dropped Packet Freezes ALL Streams:** If a single TCP packet carrying bytes for Stream `1` gets lost on flaky mobile 4G/5G Wi-Fi, the operating system's TCP stack **holds back ALL subsequent packets**—including packets for Streams `3` and `5` that already arrived safely—until the missing packet for Stream `1` is retransmitted and acknowledged.
* On networks with >1–2% packet loss, HTTP/2 can actually perform *worse* than HTTP/1.1 with 6 connections because one lost packet stalls everything at once.

---

## 4. HTTP/3 & QUIC: Replacing TCP with UDP

**HTTP/3** (standardized in 2022) eliminates TCP Head-of-Line blocking by running over **QUIC**—a modern, encrypted transport protocol built on top of **UDP**.

### What QUIC Brings to HTTP/3

1. **True Independent Streams (Zero Cross-Stream Blocking):**
   * QUIC builds stream multiplexing directly into the transport layer over UDP.
   * If a packet for Stream `1` drops, QUIC retransmits only Stream `1`'s packet while Streams `3` and `5` keep delivering data to your app immediately without waiting.
2. **Faster Connection Setup (1-RTT Cold / 0-RTT Warm):**
   * Traditional HTTPS (TCP + TLS 1.3) requires **2 round-trips** (1 for TCP `SYN/ACK` + 1 for TLS `ClientHello/ServerHello`).
   * QUIC merges transport setup and **TLS 1.3 encryption** into a single **1-RTT handshake** (and **0-RTT** when reconnecting to a server you visited recently).
3. **Mandatory Encryption by Default:**
   * Unlike TCP where headers (sequence numbers, flags) are plain text, QUIC encrypts almost all packet metadata as well as the payload—preventing middleboxes from tampering with connections.
4. **Connection Migration (Surviving Wi-Fi $\rightarrow$ 5G Switches):**
   * A TCP connection is locked to a 4-tuple: `(Source IP, Source Port, Dest IP, Dest Port)`. When your phone walks out of your house and switches from Wi-Fi to 5G, your IP changes, breaking every active TCP socket and forcing reconnects.
   * QUIC identifies connections using a cryptographic **64-bit Connection ID** instead of your IP address—so active downloads and API calls continue seamlessly across network switches.

---

## 5. Side-by-Side Comparison

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
| :--- | :--- | :--- | :--- |
| **Transport Protocol** | TCP | TCP | **QUIC (over UDP)** |
| **Wire Format** | Plain Text | Binary Frames | Binary Frames |
| **Multiplexing** | No (1 req/conn at a time) | Yes (over 1 TCP conn) | Yes (independent QUIC streams) |
| **HTTP HoL Blocking** | Yes | Solved | Solved |
| **TCP HoL Blocking** | Yes | **Still exists** | **Solved** |
| **Header Compression** | None | HPACK | QPACK |
| **Cold Handshake (HTTPS)** | 2 RTT (TCP + TLS 1.3) | 2 RTT (TCP + TLS 1.3) | **1 RTT (Combined)** |
| **Survives IP Change** | No (breaks TCP) | No (breaks TCP) | **Yes (Connection ID)** |

---

## 6. Why This Matters for Backend Engineers

* **Node.js / NestJS Internals vs. Edge Proxies:**
  * Inside Node.js, standard `http` / Express / NestJS runs **HTTP/1.1** by default.
  * In production, your **Reverse Proxy / Load Balancer (Google Cloud Run, Nginx, Cloudflare, AWS ALB)** accepts **HTTP/2 and HTTP/3** from user browsers at the edge and translates them into fast local **HTTP/1.1 Keep-Alive** connections to your NestJS container.
* **No More Domain Sharding or Sprite Bundling Hacks:**
  * In the HTTP/1.1 era, engineers split assets across `static1.example.com` and `static2.example.com` to bypass the 6-connection browser limit. With HTTP/2 and HTTP/3 multiplexing, splitting domains actually *hurts* performance by forcing extra TLS handshakes and breaking header compression.
* **UDP Port 443 Firewall Rule:**
  * HTTP/3 runs over **UDP port 443** (whereas HTTP/1.1 and HTTP/2 use **TCP port 443**). When configuring self-hosted proxies (like Nginx or Caddy), you must open **both TCP 443 and UDP 443** and send the `Alt-Svc: h3=":443"` response header so browsers discover HTTP/3 support.
* **gRPC Runs Exclusively on HTTP/2:**
  * Internal microservice-to-microservice communication using **gRPC** relies directly on HTTP/2's binary framing, multiplexing, and bi-directional streaming.

---

## 7. Top Interview Questions & Short Answers

**Q1: How does HTTP/2 multiplex multiple requests over a single TCP connection without mixing up the data?**  
**A:** HTTP/2 splits every request and response into small binary frames (`HEADERS` and `DATA`), and stamps each frame with a unique integer **Stream ID**. Frames from multiple concurrent requests are interleaved onto the single TCP pipe, and the receiving end groups frames back together by their Stream ID.

**Q2: If HTTP/2 already supports multiplexing, why was HTTP/3 invented?**  
**A:** Because HTTP/2 still runs over TCP, which treats all data as one single ordered byte stream. If a single TCP packet drops on a lossy network, TCP stalls *all* multiplexed HTTP/2 streams until that one packet is retransmitted (TCP Head-of-Line blocking). HTTP/3 moves to **QUIC over UDP**, giving each stream independent packet recovery.

**Q3: How does HTTP/3 keep a session alive when a mobile user switches from Wi-Fi to 5G?**  
**A:** TCP ties a connection to the client's IP address and port, so an IP change kills the connection. QUIC assigns each session a unique **Connection ID** inside the packet header; when the phone's IP changes, the server still recognizes the Connection ID and keeps the session alive without a new handshake.

**Q4: How does a browser know a website supports HTTP/3 if the first connection starts over TCP?**  
**A:** On the initial HTTPS response (over HTTP/1.1 or HTTP/2), the server includes an **`Alt-Svc` (Alternative Service)** header—such as `Alt-Svc: h3=":443"; ma=86400`—telling the browser that HTTP/3 is available on UDP port 443 for subsequent requests.

---

## 8. Hands-On Practice Exercises (Windows PowerShell)

Open **PowerShell** tomorrow and run these three quick checks to inspect HTTP/2 negotiation, header compression, and HTTP/3 `Alt-Svc` headers live.

### Exercise 1: Verify HTTP/2 (`h2`) Negotiation on Cloud Run

Force `curl.exe` to negotiate HTTP/2 via ALPN and check the protocol version returned by Google Cloud Run:

```powershell
curl.exe -sI --http2 "https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health" | Select-Object -First 5
```

**What to look for:**
* The very first line prints **`HTTP/2 200`** instead of `HTTP/1.1 200 OK`—proving Cloud Run's edge proxy automatically upgrades clients to HTTP/2 over TLS.

### Exercise 2: Discover HTTP/3 (`Alt-Svc`) Support on Production Servers

Inspect the `alt-svc` response header from Cloud Run and Google to see how servers advertise HTTP/3 (`h3`) over UDP:

```powershell
curl.exe -sI "https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health" | Select-String -Pattern "HTTP/|alt-svc"
```

**What to look for:**
* You will see **`alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000`**—this is Google's load balancer advertising that your production backend already supports **HTTP/3 (QUIC)** out of the box!

### Exercise 3: Observe Multiplexing in Chrome DevTools

1. Open **Google Chrome**, press **`F12`** $\rightarrow$ **Network** tab.
2. Right-click the table column headers (`Name`, `Status`, `Type`...) and enable **Protocol** and **Connection ID**.
3. Load any modern web app (or your frontend connected to `chainagex-backend`) and observe:
   * **`Protocol` column:** Shows **`h2`** (HTTP/2) or **`h3`** (HTTP/3).
   * **`Connection ID` column:** Notice that dozens of parallel API and asset requests share the **exact same Connection ID**—confirming multiplexing over a single connection.