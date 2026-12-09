# 💸 UPI Offline Mesh

> **Mesh-routed deferred settlement for UPI payments — send money with zero connectivity.**

![Java](https://img.shields.io/badge/Java-17+-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)
![Crypto](https://img.shields.io/badge/Crypto-RSA--OAEP%20%2B%20AES--GCM-blue)
![Status](https://img.shields.io/badge/Status-Demo%20%2F%20Portfolio-lightgrey)

🔗 **Live Demo:** _Coming soon — link will be added here._

---

## 📖 Overview

You're in a basement with no signal. You send your friend ₹500. Your phone encrypts the payment and broadcasts it to nearby phones. The packet hops device-to-device until *some* phone walks outside, gets 4G, and silently uploads it to the backend. The backend decrypts, deduplicates, and settles.

This repository is the **server side** of that system, plus a **software simulator of the mesh**, so the entire flow can be demonstrated on a single laptop — no Bluetooth hardware required.

## ✨ What This Project Demonstrates

| # | Guarantee | How |
|---|-----------|-----|
| 1 | Payments travel through **untrusted intermediaries** without being read or tampered with | Hybrid **RSA-OAEP + AES-256-GCM** encryption |
| 2 | A payment delivered by **multiple bridge nodes at once settles exactly once** | Atomic compare-and-set on the SHA-256 ciphertext hash |
| 3 | **Tampered or replayed packets are rejected** before touching the ledger | GCM auth tag + 24h freshness window + nonce |

## 🧰 Tech Stack

- **Backend:** Java 17, Spring Boot 3.3, Spring Data JPA
- **Database:** H2 (in-memory)
- **Security:** RSA-2048 (OAEP), AES-256-GCM, SHA-256
- **Frontend:** Thymeleaf-served interactive dashboard (HTML/CSS/JS)
- **Build / Test:** Maven Wrapper, JUnit

---

## 🚀 Getting Started

### Prerequisites

- **JDK 17+** (check with `java -version`)

No database, Redis, or Maven installation needed — the Maven wrapper handles it.

### Run

**Windows**
```cmd
mvnw.cmd spring-boot:run
```

**macOS / Linux**
```bash
./mvnw spring-boot:run
```

> The first run downloads Maven and dependencies, so give it a couple of minutes. Later runs start in a few seconds.

Once you see `Started UpiMeshApplication`, open the dashboard in your browser on the port configured in `application.properties` (default `8080`).

### Test

```bash
./mvnw test
```

The key test is `IdempotencyConcurrencyTest`, which fires three threads delivering the same packet simultaneously and asserts that exactly one settles.

---

## 🎬 Demo Flow

The dashboard walks through the full pipeline in four steps:

1. **Compose a payment** — choose sender, receiver, amount and PIN, then click **Inject into Mesh**. The server acts as the sender's phone: it builds a `PaymentInstruction` (with nonce + timestamp), encrypts it with the server's RSA public key, wraps it in a `MeshPacket` (TTL = 5) and hands it to an offline virtual device.
2. **Run gossip rounds** — every device holding a packet broadcasts it to devices in range; TTL decrements per hop.
3. **Bridge uploads to backend** — the only device with `hasInternet=true` POSTs its packets to `/api/bridge/ingest`. Watch balances and the transaction ledger update.
4. **Prove idempotency** — run the concurrency test to see three bridges deliver one packet and the sender get debited exactly once:
   ```bash
   ./mvnw test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
   ```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         SENDER PHONE (offline)                          │
│  PaymentInstruction { sender, receiver, amount, pinHash, nonce, time }  │
│              │                                                          │
│              ▼ encrypt with server's RSA public key                     │
│   MeshPacket { packetId, ttl, createdAt, ciphertext }                   │
└──────────────────────────────────────┬──────────────────────────────────┘
                                       │ Bluetooth gossip
                                       ▼
        ┌─────────┐  hop   ┌─────────┐  hop   ┌─────────┐
        │stranger1│ ─────▶ │stranger2│ ─────▶ │ bridge  │ ◀── walks outside
        └─────────┘        └─────────┘        └────┬────┘     gets 4G
                                                   │
                                                   ▼ HTTPS POST
┌─────────────────────────────────────────────────────────────────────────┐
│                     SPRING BOOT BACKEND (this project)                  │
│                                                                         │
│  /api/bridge/ingest                                                     │
│       │                                                                 │
│       ▼                                                                 │
│  [1] hash ciphertext (SHA-256)                                          │
│       │                                                                 │
│       ▼                                                                 │
│  [2] IdempotencyService.claim(hash)  ◀── atomic putIfAbsent (≈ Redis    │
│       │                                  SETNX). Duplicates rejected    │
│       │                                  here, before any work.         │
│       ▼                                                                 │
│  [3] HybridCryptoService.decrypt(ciphertext)                            │
│       │       (RSA-OAEP unwraps AES key, AES-GCM decrypts payload       │
│       │        AND verifies the auth tag — tampering = exception)       │
│       ▼                                                                 │
│  [4] Freshness check: signedAt within last 24h                          │
│       │                                                                 │
│       ▼                                                                 │
│  [5] SettlementService.settle()                                         │
│       @Transactional: debit sender, credit receiver, write ledger       │
│       @Version on Account = optimistic locking (defense in depth)       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 🔐 The Three Hard Problems

### 1. Untrusted intermediaries
A stranger's phone carries your transaction. **Solution: hybrid encryption.** A fresh AES-256 key encrypts the payload (AES-GCM), and only that key is encrypted with the server's RSA public key (RSA-OAEP). Packet layout:

```
[256 bytes RSA-encrypted AES key][12 bytes IV][AES ciphertext + 16-byte GCM tag]
```

GCM is authenticated encryption — flipping a single bit anywhere makes decryption fail, so the server can't be tricked into processing tampered data.

### 2. The duplicate storm
Three bridges hold the same packet and upload within milliseconds of each other. Naive processing would debit ₹1500 instead of ₹500. **Solution: atomic compare-and-set on the ciphertext hash.**

```java
Instant prev = seen.putIfAbsent(packetHash, now);
return prev == null;  // true = first claimer, false = duplicate
```

- The **ciphertext hash** is used as the key (not `packetId`, which an intermediary can rewrite, and not the plaintext, which would require decrypting first).
- Fallback: a **unique index** on `transactions.packet_hash` rejects duplicates at the DB level.
- In production this becomes Redis: `SET key NX EX 86400`.

### 3. Replay attacks
**Solution: two layers**, both inside the encrypted payload:
- `signedAt` timestamp — packets older than 24 hours are rejected.
- A unique **nonce** (UUID) — two legitimate identical payments produce different ciphertexts, while a replay is byte-identical and caught by idempotency.

---

## 📁 Project Structure

```
upi-offline-mesh/
├── pom.xml
├── mvnw, mvnw.cmd
└── src/main/
    ├── resources/
    │   ├── application.properties           H2 in-memory DB, port, TTLs
    │   └── templates/dashboard.html         Interactive demo UI
    └── java/com/demo/upimesh/
        ├── UpiMeshApplication.java
        ├── model/        Account, Transaction, MeshPacket, PaymentInstruction + repositories
        ├── crypto/       ServerKeyHolder (RSA-2048), HybridCryptoService (RSA-OAEP + AES-GCM)
        ├── service/      DemoService, VirtualDevice, MeshSimulatorService,
        │                 IdempotencyService, SettlementService, BridgeIngestionService
        ├── controller/   ApiController, DashboardController
        └── config/       AppConfig

src/test/java/com/demo/upimesh/
└── IdempotencyConcurrencyTest.java
```

---

## 📡 API Reference

| Method | Path | Description |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/api/server-key` | Server's RSA public key (base64) |
| GET | `/api/accounts` | All accounts and balances |
| GET | `/api/transactions` | Last 20 transactions |
| GET | `/api/mesh/state` | State of every virtual device |
| POST | `/api/demo/send` | Simulate sender phone — encrypt + inject packet |
| POST | `/api/mesh/gossip` | Run one gossip round |
| POST | `/api/mesh/flush` | Bridges with internet upload to backend |
| POST | `/api/mesh/reset` | Clear mesh + idempotency cache |
| POST | `/api/bridge/ingest` | **Production endpoint** — real bridges POST here |
| GET | `/h2-console` | Browse the in-memory DB (`jdbc:h2:mem:upimesh`, user `sa`, no password) |

### `POST /api/bridge/ingest`

```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3

{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "base64-encoded-RSA-and-AES-blob"
}
```

**Response**
```json
{
  "outcome": "SETTLED",
  "packetHash": "a3f8c9...",
  "reason": null,
  "transactionId": 42
}
```
`outcome` is one of `SETTLED`, `DUPLICATE_DROPPED`, or `INVALID`.

---

## ✅ Tests

| Test | What it verifies |
|---|---|
| `encryptDecryptRoundTrip` | Hybrid encryption is symmetric |
| `tamperedCiphertextIsRejected` | A flipped byte returns `INVALID` — no crash, no settlement |
| `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce` | 3 threads, 1 packet → exactly 1 `SETTLED`, 2 `DUPLICATE_DROPPED`, sender debited once |

---

## 🏭 Demo vs. Production

| Demo | Production |
|---|---|
| H2 in-memory DB | PostgreSQL / MySQL with replicas |
| `ConcurrentHashMap` idempotency | Redis `SET NX EX` |
| RSA keypair regenerated on startup | Private key in HSM / KMS / Vault |
| Software-simulated mesh | Real BLE GATT or Wi-Fi Direct |
| Server-side `DemoService.createPacket()` | Same logic on Android (Kotlin) |
| Single settlement service | Integration with NPCI / bank core |
| No auth on `/api/bridge/ingest` | Mutual TLS / signed bridge certificates |
| H2 console exposed | Disabled |
| No rate limiting | Per-bridge and per-sender limits |

The cryptography and idempotency code is production-shaped; the surrounding infrastructure is what would change.

## ⚠️ Known Limitations of the Concept

These are inherent to "no internet anywhere in the chain", not implementation bugs:

1. **No offline proof of funds** — the receiver sees an IOU, not a settled payment. If the sender's account is empty at settlement, the transaction is `REJECTED`. (Real offline UPI, like UPI Lite, uses a pre-funded hardware-backed wallet.)
2. **Offline double-spend** — a malicious sender can send the same funds to two people; whichever packet reaches the backend first wins.
3. **Real-world Bluetooth is hard** — background BLE is throttled on Android and iOS peripheral mode is restricted. This demo simulates the mesh instead.
4. **Privacy / liability** — strangers carry encrypted packets; their existence is metadata.

A more accurate name for the concept is **mesh-routed deferred settlement**, rather than "real-time offline UPI".

---

## 🛠️ Troubleshooting

- **`java: command not found`** — Install JDK 17+ (e.g. `winget install EclipseAdoptium.Temurin.17.JDK` on Windows).
- **Port already in use** — Change `server.port` in `application.properties`.
- **First run is slow** — Maven and dependencies are being downloaded; wait 2–3 minutes.
- **`mvnw.cmd` not recognized (PowerShell)** — Use `.\mvnw.cmd spring-boot:run`.
- **Intermittent test failure** — The concurrency test is timing-sensitive; re-run it a few times.

---

## 👤 Author

**Priyanshu** — B.Tech IT, PSIT Kanpur
GitHub: [@your-username](https://github.com/your-username)

## 📄 License

Demo code for learning purposes. Add a license of your choice (e.g. MIT) before publishing.
