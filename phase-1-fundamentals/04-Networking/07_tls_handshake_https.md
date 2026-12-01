# Topic 7: TLS and HTTPS — The Handshake, Certificates, and What HTTPS Protects

## 1. What Are TLS and HTTPS?

**HTTP** sends data across the internet as **plain text**. Anyone sitting on the same public Wi-Fi, ISP router, or compromised network cable can read every password, JWT token, and JSON payload moving between a user's browser and your backend server.

**HTTPS** (`HTTP Secure`) is simply **HTTP running inside an encrypted tunnel** created by **TLS** (*Transport Layer Security*—the modern replacement for SSL).

Think of HTTP vs. HTTPS like sending mail:

* **HTTP:** Writing your bank PIN on the back of an open postcard—every postal worker who touches it can read or change it.
* **HTTPS (HTTP + TLS):** Locking your letter inside a tamper-proof steel safe that only the verified recipient has the key to open.

---

## 2. What HTTPS Actually Protects (The 3 Pillars)

Many engineers think HTTPS only hides data. In reality, TLS guarantees **three distinct security properties**:

1. **Confidentiality (Encryption):**
   * Scrambles all HTTP headers, URL query parameters, cookies, and JSON bodies so eavesdroppers only see random unreadable bytes.
   * *(Note: TLS does **not** hide the domain name you are connecting to—e.g., `api.example.com`—because DNS and the TLS SNI header travel unencrypted before the tunnel opens.)*
2. **Integrity (Tamper Detection):**
   * Every encrypted packet includes a cryptographic signature (MAC / AEAD tag). If an attacker or ISP tries to modify even **1 single bit** in transit (such as injecting ads or altering a payment amount), the receiver detects the mismatch and immediately drops the connection.
3. **Authentication (Server Identity Verification):**
   * Proves to the user's browser that it is genuinely talking to `api.yourcompany.com` and **not** an impostor server pretending to be your backend (*Man-in-the-Middle attack*).

---

## 3. How the TLS Handshake Works (Step-by-Step)

TLS uses **two types of encryption** together because each solves a different problem:

* **Asymmetric Encryption (Public + Private Key):** Very secure for proving identity and safely exchanging secrets over an open network, but mathematically **slow** for bulk data. Used **only during the handshake**.
* **Symmetric Encryption (One Shared Session Key):** Extremely **fast** (uses hardware CPU AES/ChaCha20 instructions). Used for **all actual HTTP requests and responses** once the handshake finishes.

### Modern TLS 1.3 Handshake (Takes Only 1 Round-Trip / 1 RTT)

Right after the **TCP 3-Way Handshake** (`SYN → SYN-ACK → ACK`) finishes, TLS 1.3 runs:

1. **Step 1 — `ClientHello`:**
   * Your browser sends:
     * Supported TLS version (`TLS 1.3`) and encryption algorithms (*Cipher Suites*).
     * **SNI (Server Name Indication):** The exact domain name (`api.example.com`) so a single server IP hosting 50 websites knows which certificate to return.
     * A client **Key Share** (public half of a temporary Diffie-Hellman key).
2. **Step 2 — `ServerHello` + Certificate + `Finished`:**
   * The server picks the strongest cipher suite, attaches its own **Key Share**, and immediately computes the shared symmetric **Session Key** using Diffie-Hellman math (without ever sending the key over the wire!).
   * The server sends back:
     * Its **TLS Certificate** (containing its public key and domain name, signed by a trusted Certificate Authority).
     * A cryptographic signature (`CertificateVerify`) proving it owns the matching **Private Key**.
3. **Step 3 — Client Verification & `Finished` + First HTTP Request:**
   * The browser verifies the server's certificate signature against its built-in list of trusted **Root Certificate Authorities (CAs)** and checks that the domain name matches and has not expired.
   * The browser computes the exact same **Session Key**, sends its `Finished` message, and **in the very same flight** sends the encrypted `GET /api/v1/profile HTTP/1.1` request.

```text
[ Browser / Client ]                                      [ Backend Server ]
        │                                                         │
        │ ══════════ TCP 3-Way Handshake Completed (1 RTT) ══════ │
        │                                                         │
        │ ─── 1. ClientHello (TLS 1.3, SNI, Client KeyShare) ───► │
        │                                                         │
        │                        [ Server computes Session Key ]  │
        │ ◄── 2. ServerHello (Server KeyShare, Certificate, ───── │
        │         Signature, Encrypted Finished)                  │
        │                                                         │
        │ [ Browser verifies Cert & computes same Session Key ]   │
        │ ─── 3. Finished + Encrypted HTTP Request ─────────────► │
        │                                                         │
        │ ◄── 4. Encrypted HTTP Response (Symmetric AES Key) ──── │
```

*(Interview Tip: Older **TLS 1.2** required **2 full round-trips (2 RTT)** before sending HTTP data. **TLS 1.3** cut that down to **1 RTT**—and **0 RTT** for repeat visitors using session resumption.)*

---

## 4. TLS Certificates & Chain of Trust

How does your browser know a certificate wasn't forged by a hacker? **Digital Signatures and Certificate Authorities (CAs).**

* **What is inside a TLS Certificate?**
  1. Domain name (`Common Name` / `SAN`, e.g., `*.chainagex.com`).
  2. The server's **Public Key**.
  3. Expiration date (typically **90 days** for Let's Encrypt or up to 1 year for commercial CAs).
  4. Digital signature of the issuing **Certificate Authority** (like Let's Encrypt, DigiCert, or Google Trust Services).
* **The Chain of Trust (3 Levels):**
  1. **Root CA Certificate:** Pre-installed inside Windows, macOS, Android, iOS, and Chrome. Stored offline in ultra-secure vaults.
  2. **Intermediate CA Certificate:** Signed by the Root CA; used day-to-day to issue website certificates so the Root key stays safe.
  3. **Leaf (Server) Certificate:** Installed on your load balancer or Cloud Run domain.
* **Private Key Rule:** Your server's **Private Key** never leaves your server/load balancer. Anyone who steals the private key can decrypt traffic or impersonate your domain.

---

## 5. Why This Matters for Backend Engineers

* **TLS Termination at the Edge (Reverse Proxy / Load Balancer):**
  * In production, your Node.js/NestJS container usually runs plain **HTTP on port 3000** inside a private VPC.
  * An edge proxy (**Cloud Run Load Balancer, Nginx, Cloudflare, or AWS ALB**) handles the heavy TLS decryption ("TLS Termination") and forwards plain HTTP internally—keeping certificate management centralized and freeing Node.js CPU.
* **Latency Cost on Cold Connections:**
  * A brand-new HTTPS call costs **1 RTT (TCP) + 1 RTT (TLS 1.3) = 2 RTTs** before your controller even executes. Always enable **HTTP Keep-Alive** and **TLS Session Tickets** so repeat API calls reuse the existing encrypted session (`0 RTT` handshake overhead).
* **HSTS (HTTP Strict Transport Security):**
  * If a user types `example.com`, the browser defaults to insecure `http://` first before redirecting to `https://`. An attacker on public Wi-Fi can hijack that very first `http://` request (*SSL Stripping*).
  * Returning the header `Strict-Transport-Security: max-age=31536000; includeSubDomains` forces browsers to **never** send plain HTTP to your domain for a full year.
* **Automated Certificate Renewal:**
  * Expired TLS certificates cause instant full-site outages with scary browser security warnings. Always automate renewal using **Let's Encrypt (Certbot)** or managed cloud certificates (GCP / AWS Certificate Manager).

---

## 6. Top Interview Questions & Short Answers

**Q1: Why does TLS use both asymmetric and symmetric encryption instead of just one?**  
**A:** Asymmetric encryption (RSA/ECDSA/ECDHE) solves the key-exchange problem over an untrusted network without needing a pre-shared password, and verifies the server's identity via certificates. However, asymmetric math is too CPU-expensive for megabytes of JSON or video. Once both sides safely agree on a shared secret during the handshake, they switch to fast symmetric encryption (AES-GCM or ChaCha20) for the rest of the session.

**Q2: What is the difference between TLS 1.2 and TLS 1.3?**  
**A:** TLS 1.3 reduces the handshake from **2 round-trips (2 RTT) to 1 round-trip (1 RTT)** by sending key shares in the very first `ClientHello` message, supports **0-RTT resumption** for returning clients, encrypts almost the entire handshake (including the server certificate), and removes weak legacy ciphers (like RSA key exchange, SHA-1, and CBC mode).

**Q3: What happens if a Man-in-the-Middle attacker intercepts traffic and sends their own fake certificate?**  
**A:** The browser checks the fake certificate's digital signature against its trusted Root CA store. Because the attacker does not have a trusted CA's private key to sign a certificate for `yourdomain.com`, signature verification fails and the browser blocks the connection with a `NET::ERR_CERT_AUTHORITY_INVALID` warning.

**Q4: What is SNI (Server Name Indication) and why is it necessary?**  
**A:** Cloud load balancers and CDNs host thousands of different HTTPS domains behind a single shared IP address. Because the TLS handshake happens *before* the HTTP `Host` header is sent, SNI lets the client send the target domain name in plain text during `ClientHello` so the server knows which TLS certificate to present.

**Q5: Does HTTPS hide the full URL path (like `/api/users/42?token=abc`) from your ISP or Wi-Fi router?**  
**A:** **Yes.** Only the IP address, port (`443`), and domain name (via DNS and TLS SNI) are visible on the network. The HTTP method (`GET`/`POST`), full URL path, query parameters, headers (`Authorization`), and request/response bodies are completely encrypted inside the TLS tunnel.

---

## 7. Hands-On Practice Exercises (Windows PowerShell)

Open **PowerShell** on your laptop and run these three exercises to inspect a live TLS 1.3 handshake and server certificate chain.

### Exercise 1: Watch a Full TLS Handshake with `curl.exe -v`

Run `curl.exe` in verbose mode against your Cloud Run backend (or `https://www.google.com`) to see the exact TLS version, cipher suite, and certificate details:

```powershell
curl.exe -vI [https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health](https://chainagex-backend-prod-601125650534.asia-south1.run.app/api/v1/health) 2>&1 | Select-String -Pattern "SSL|TLS|subject:|issuer:|expire date:|ALPN"
```

**What to look for:**

* **`TLSv1.3 (OUT), TLS handshake, Client hello` / `Server hello`:** The exact handshake steps happening live.
* **`ALPN: server accepted h2`:** How TLS negotiates **HTTP/2** during the handshake before any HTTP data flows.
* **`subject:` and `issuer:`:** Shows the domain covered by the certificate and the Certificate Authority (e.g., Google Trust Services / Let's Encrypt) that signed it.

### Exercise 2: Measure Exact TCP vs. TLS Handshake Latency

Compare the time taken by the TCP 3-way handshake versus the TLS handshake:

```powershell
curl.exe -s -o NUL -w "1. DNS Lookup:   %{time_namelookup}s`n2. TCP Handshake: %{time_connect}s`n3. TLS Handshake: %{time_appconnect}s`n4. First Byte:   %{time_starttransfer}s`n" [https://www.google.com](https://www.google.com)
```

**How to read the numbers:**

* **Pure TCP time** = `time_connect - time_namelookup` (1 RTT).
* **Pure TLS time** = `time_appconnect - time_connect` (1 RTT for TLS 1.3).
* Notice how `time_appconnect` is roughly double the TCP connection time because TLS adds its own round-trip right after TCP finishes.

### Exercise 3: Inspect a Website's Certificate Expiry & Thumbprint in PowerShell

Use .NET's `HttpClient` inside PowerShell to programmatically fetch and inspect a live server's TLS certificate details:

```powershell
$req = [System.Net.HttpWebRequest]::Create("[https://www.google.com](https://www.google.com)")
try { $req.GetResponse().Dispose() } catch {}
$cert = $req.ServicePoint.Certificate
[PSCustomObject]@{
    Subject   = $cert.Subject
    Issuer    = $cert.Issuer
    ValidFrom = $cert.GetEffectiveDateString()
    ExpiresOn = $cert.GetExpirationDateString()
} | Format-List
```

**What to observe:**

* You can inspect the exact `ValidFrom` and `ExpiresOn` dates—the exact fields monitoring tools (like Prometheus Blackbox Exporter) check to alert backend teams before a certificate expires.
