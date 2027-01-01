# System Design Interview Questions & Answers (With Walkthroughs)

Structured answers to high-frequency system design questions—including an AI/R&D serving system.

---

## Q1: Design a Distributed Rate Limiter
**Goal:** Limit a user/IP/API key to $N$ requests per minute across a fleet of API servers with low latency (<5 ms overhead).

### Core Concepts Used
- **Token Bucket** or **Sliding Window Counter**
- **Centralized Atomic Store (Redis)** with **Lua Scripts**
- **Fail-open vs. Fail-closed** resilience

### Architecture & Walkthrough
1. **Where does it live?** API Gateway / Reverse Proxy middleware before requests hit backend services.
2. **Why Redis + Lua?** If each API server counts locally, a user can bypass limits via round-robin load balancing. Storing counters in Redis keeps state shared; using an atomic **Lua script** avoids race conditions (`GET` $\rightarrow$ check $\rightarrow$ `DECR`/`INCR` in one atomic op).
3. **Scale & Latency Optimization:**
   - Use **local in-memory token caching** (syncing batches with Redis every few hundred ms) if ultra-low latency is required.
   - Shard Redis by `user_id` / `api_key`.
4. **Failure Mode:** If Redis goes down, **fail open** (let traffic through and alert) rather than taking down the entire API—unless it's a strict security/billing endpoint.

---

## Q2: Design a URL Shortener (e.g., bit.ly)
**Goal:** Shorten long URLs, redirect with ultra-low latency, handle 100:1 read-to-write ratio.

### Core Concepts Used
- **Base62 Encoding** vs. **Snowflake / Range-Based IDs**
- **Read-Heavy Caching (Redis + CDN)**
- **HTTP 301 vs. 302 Redirects**

### Architecture & Walkthrough
1. **ID Generation (Avoid Collisions):**
   - Don't just hash + truncate (causes collisions). Use a **Distributed ID Generator** (e.g., Snowflake IDs or a Token Range Service using Zookeeper/etcd where each app node leases a block of 1M IDs) and encode the integer in **Base62** (`[a-zA-Z0-9]`). 7 chars of Base62 $= 62^7 \approx 3.5$ trillion URLs.
2. **Storage & Caching:**
   - Write path: Store `(short_code, long_url, created_at)` in a sharded DB (NoSQL/KV store like DynamoDB or sharded Postgres).
   - Read path: Check **Redis cache** first (80/20 rule—20% of URLs drive 80% of traffic).
3. **301 vs. 302 Redirect:**
   - **301 (Permanent):** Browser caches redirect $\rightarrow$ lowers server load, *but* you lose click analytics.
   - **302 (Temporary):** Browser hits your server every time $\rightarrow$ enables accurate analytics.

---

## Q3: Design a Scalable AI / LLM Inference & RAG Serving Platform (R&D Focus)
**Goal:** Serve low-latency streaming LLM responses grounded in private documents (RAG) with high GPU utilization and evaluation observability.

### Core Concepts Used
- **Continuous Batching & KV-Cache Management (PagedAttention)**
- **Semantic Caching & Vector Indexing (HNSW)**
- **Async Ingestion Pipeline + Streaming SSE**

### Architecture & Walkthrough
1. **Offline Document Ingestion Pipeline:**
   - Upload $\rightarrow$ Object Storage (S3) $\rightarrow$ Message Queue (Kafka) $\rightarrow$ Workers chunk text, generate embeddings, and upsert into a **Vector DB** (e.g., Qdrant/Milvus/pgvector with HNSW index) + metadata store.
2. **Online Query Path:**
   - **Step 1 (Semantic Cache):** Check if a semantically similar query was recently answered (cosine similarity above threshold) to skip expensive LLM inference.
   - **Step 2 (Hybrid Retrieval + Rerank):** Run vector search + BM25 keyword search in parallel, then apply a lightweight cross-encoder reranker on top-$k$ chunks.
   - **Step 3 (Inference Cluster):** Route to GPU workers (vLLM / TGI) using **continuous batching** and **PagedAttention** to maximize GPU tensor utilization and stream tokens via **SSE (Server-Sent Events)**.
3. **R&D Guardrails & Evals:**
   - Log `(query, retrieved_chunks, prompt_version, response, latency_ttft, latency_tpot)` asynchronously to an eval pipeline to track **TTFT (Time To First Token)**, **TPOT (Time Per Output Token)**, and hallucination/groundedness scores.

---

## Q4: Design a Reliable Notification / Event-Driven System
**Goal:** Send push, email, and SMS notifications at scale without duplicate sends or dropping critical alerts.

### Core Concepts Used
- **Fan-out via Message Queue (Kafka)**
- **Idempotency Keys & Deduplication**
- **Rate Limiting / Backpressure & Retry with Exponential Backoff + DLQ**

### Architecture & Walkthrough
1. **Ingestion:** API validates request, checks user preferences/opt-outs, assigns a unique `event_id` (idempotency key), and publishes to channel-specific topics (`email_topic`, `push_topic`, `sms_topic`).
2. **Channel Workers:** Separate worker pools per provider (APNs, FCM, SendGrid, Twilio) so a slow SMS provider doesn't block push notifications.
3. **Reliability:**
   - Workers check Redis/DB for `event_id` before calling external provider to prevent duplicates on retry.
   - Failed deliveries retry with **exponential backoff + jitter**, then move to a **Dead Letter Queue (DLQ)** for inspection.

