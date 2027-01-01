# R&D System Design Cheatsheet & Interview Framework

How to structure a 45-minute system design interview and make sharp, R&D-level trade-offs.

---

## 1. The 4-Step 45-Minute Interview Framework
1. **Clarify Requirements (5 min):**
   - *Functional:* Core features (MVP scope—don't try to build everything).
   - *Non-Functional:* Scale (DAU/QPS), latency SLA ($\text{p95}/\text{p99}$), consistency vs. availability, read/write ratio, data retention.
2. **High-Level Design & APIs (10 min):**
   - Define 2–3 core APIs/schemas and draw the end-to-end boxes (Client $\rightarrow$ LB $\rightarrow$ Services $\rightarrow$ Cache/Queue/DB).
3. **Deep Dive into Bottlenecks (20 min):**
   - Pick the 2–3 hardest parts (e.g., sharding key, cache stampede, GPU batching, consistency, hot partitions) and explain *why* you chose each approach.
4. **Failure Modes, Observability & Trade-offs (10 min):**
   - What breaks if a node/region/dependency dies? How do you monitor it (metrics, traces, alerts, evals)?

---

## 2. Quick Technology Decision Matrix

| Need | Good Default | When to Switch |
| :--- | :--- | :--- |
| **ACID transactions, complex queries** | PostgreSQL | Massive write scale $\rightarrow$ shard or use CockroachDB/Spanner |
| **Ultra-high write throughput / simple KV** | DynamoDB / Cassandra | Need strong multi-row transactions $\rightarrow$ SQL |
| **Sub-ms caching, rate limits, leaderboards** | Redis | Data doesn't fit in RAM $\rightarrow$ SSD-backed KV |
| **Event streaming, replayable logs** | Apache Kafka | Simple task queue without replay $\rightarrow$ SQS / RabbitMQ |
| **Semantic search / RAG embeddings** | pgvector (small/med) or Qdrant/Milvus (scale) | Exact keyword matching needed $\rightarrow$ add BM25 / Elasticsearch |
| **Blobs, images, datasets, checkpoints** | S3 / Object Storage + CDN | Need POSIX filesystem for training $\rightarrow$ Lustre / EFS |

---

## 3. Back-of-the-Envelope Numbers to Know
- **1 day** $\approx 86,400\text{ s} \approx 10^5\text{ s}$ (so $100\text{M req/day} \approx 1,000\text{ QPS}$ average; assume $3\times$–$5\times$ peak).
- **L1 cache ref:** ~1 ns | **RAM access:** ~100 ns | **NVMe SSD read:** ~100 µs | **Same-DC network round-trip:** ~0.5 ms | **Cross-continent RTT:** ~100–150 ms.
- **Single Postgres node:** comfortably handles ~5k–10k simple QPS (with proper indexing/pooling); **Redis node:** ~100k+ QPS.

---

## 4. R&D Engineer Superpowers in System Design
1. **Tail Latency Awareness:** Mention $\text{p95}/\text{p99}$ and fan-out amplification instead of just average latency.
2. **Idempotency & Safe Retries:** Always pair retries with idempotency keys and exponential backoff + jitter.
3. **Measure Before Optimizing:** Propose the simple architecture first, identify the measured bottleneck (CPU, memory bandwidth, I/O, network), and *then* introduce caching, sharding, or async queues.
4. **Offline/Online Separation:** Keep heavy compute (training, indexing, batch analytics) off the synchronous user-facing request path.

