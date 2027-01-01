# Core System Design Concepts — Interview Reference

A concise breakdown of the foundational building blocks that come up in almost every system design interview.

---

## 1. Scalability & Load Balancing
- **Vertical Scaling (Scale Up):** Bigger CPU/RAM/NVMe on one node. Simple, no distributed consistency overhead, but has a hard hardware ceiling and single point of failure (SPOF).
- **Horizontal Scaling (Scale Out):** Adding more commodity nodes behind a **Load Balancer (L4 vs. L7)**:
  - **L4 (Transport Layer):** Routes by IP/TCP port—ultra-fast, low overhead.
  - **L7 (Application Layer):** Inspects HTTP headers, URLs, cookies—supports smart routing, TLS termination, and rate limiting.
- **Routing Algorithms:** Round-Robin, Weighted Round-Robin, Least Connections, IP Hash, and **Consistent Hashing** (for stateful caches/shards).

---

## 2. Consistent Hashing
- **Problem:** Naive `hash(key) % N` breaks when $N$ (number of nodes) changes—almost all keys remap, causing massive cache misses or data migration.
- **Solution:** Map both nodes and keys onto a hash ring $[0, 2^{32}-1]$. Each key goes to the first node clockwise.
- **Virtual Nodes (vnodes):** Each physical server gets multiple points on the ring so load stays balanced and adding/removing a node only moves $\approx 1/N$ of the keys.

---

## 3. Caching Strategies & Pitfalls
- **Patterns:**
  - **Cache-Aside (Lazy Loading):** App checks cache $\rightarrow$ on miss, reads DB $\rightarrow$ writes to cache. Most common; resilient to cache failure.
  - **Write-Through:** App writes to cache and DB synchronously. Strong consistency, higher write latency.
  - **Write-Back (Write-Behind):** App writes to cache, which flushes to DB asynchronously. Ultra-fast writes, risk of data loss if cache crashes before flush.
- **Eviction Policies:** LRU (Least Recently Used), LFU (Least Frequently Used), TTL (Time-To-Live).
- **Three Classic Cache Failure Modes:**
  1. **Cache Stampede (Thundering Herd):** Hot key expires $\rightarrow$ thousands of requests miss simultaneously and hammer the DB. *Fix:* Mutex/singleflight per key, probabilistic early expiration, or background refresh.
  2. **Cache Penetration:** Requests for non-existent keys bypass cache every time. *Fix:* Cache negative/null results with short TTL or use a **Bloom Filter**.
  3. **Cache Avalanche:** Many keys expire at the exact same time. *Fix:* Add random jitter to TTLs.

---

## 4. Databases: Replication, Sharding & CAP / PACELC
- **Replication:**
  - *Single-Leader (Primary-Replica):* Writes go to primary; reads scale across replicas. Watch out for **replication lag** (read-your-own-writes consistency).
  - *Multi-Leader / Leaderless (Dynamo-style):* High write availability via quorums ($W + R > N$ for strong consistency).
- **Sharding (Horizontal Partitioning):**
  - Split data across machines by shard key (hash-based vs. range-based).
  - *Pitfalls:* **Hot shards** (celebrity key problem), cross-shard joins, and resharding complexity.
- **CAP Theorem:** During a network **Partition (P)**, a distributed store must choose **Consistency (C)** or **Availability (A)**.
- **PACELC Theorem (More Practical):** Even when there is *no* partition (**E**lse), systems trade off **Latency (L)** vs. **Consistency (C)**.

---

## 5. Asynchronous Processing, Queues & Backpressure
- **Message Queues (Kafka, RabbitMQ, SQS):** Decouple producers from consumers, absorb traffic spikes (load leveling), and enable retries/DLQs (Dead Letter Queues).
- **Delivery Guarantees:**
  - *At-most-once:* Fire and forget (fast, may drop).
  - *At-least-once:* Retry until ACKed (requires **idempotent consumers** to handle duplicates).
  - *Exactly-once:* Achieved via idempotency keys + transactional outbox/dedup.
- **Backpressure:** When consumers fall behind, bound queue sizes and shed/throttle incoming load (`429 Too Many Requests`) rather than letting memory OOM.

---

## 6. Rate Limiting Algorithms
1. **Token Bucket:** Bucket refills at rate $r$, capacity $b$. Allows controlled bursts up to $b$; smooths average rate to $r$. (Most common in APIs).
2. **Leaky Bucket:** Requests enter a queue and drain at a constant rate. Smooths traffic strictly; drops overflow.
3. **Sliding Window Log / Counter:** Accurate boundary enforcement without the edge-spike problem of Fixed Window counters.

