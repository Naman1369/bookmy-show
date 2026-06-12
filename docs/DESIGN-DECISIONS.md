# Architectural Tradeoffs & Core Decisions (DESIGN-DECISIONS.md)

## Decision 1: Hybrid Concurrency Strategy via Redis SETNX Pre-Filtering
* **Context:** Safeguard 100% of inventory records against double-booking attempts while under a 25,000 peak RPS load, working with an exclusive database hardware budget constraint of $360/month.
* **Options Considered:**
  1. *PostgreSQL Row-Level Locking (`SELECT FOR UPDATE`):* Rejected due to connection pool saturation mechanics. Heavy row-level locks saturate the PgBouncer pool at just 2,840 RPS due to transactional hold latencies.
  2. *Pure Distributed Redis Isolation:* Rejected because cache volatility or clustering failover events can trigger state drops, violating our absolute zero double-booking constraint.
* **Why Chosen:** A hybrid approach using an in-memory Redis `SETNX` lock combined with an engine-level database version check provides high performance and strict consistency. It safely filters out excess concurrent attempts for the same seats in-memory, ensuring only valid requests reach the database primary.
* **Tradeoffs Accepted:** If the core Redis cluster experiences an unexpected split-brain error or replica promotion, duplicate reservations for a specific seat could slip past the cache filter. However, the database layer's optimistic version validation will securely stop the transaction, preventing a double booking at the cost of returning a client-side error.
* **Revision Trigger:** If the maximum connection scalability of PostgreSQL increases by an order of magnitude via a managed serverless architecture without exceeding the $2,000/month budget constraint.

---

## Decision 2: Cache Invalidation Engine Profile
* **Context:** Keep user layout views up to date during rapid inventory changes without overwhelming the core database primary with redundant table lookups.
* **Options Considered:**
  1. *TTL-Only Expiration:* Rejected. Setting a high TTL (e.g., 2 minutes) displays stale seat mappings, leading to high user frustration. Setting a low TTL (e.g., 2 seconds) causes cache stampedes that impact the database tier under load.
  2. *Event-Driven Active Invalidation (Cache-Aside Eviction):* Chosen strategy.
* **Why Chosen:** An asynchronous cache-aside eviction strategy allows the application layer to instantly drop the specific availability map token `event:{id}:inventory` from Redis whenever a seat status changes. This ensures the next user request fetches fresh data from the database replica and repopulates the cache.
* **Tradeoffs Accepted:** Increases code dependency and complexity. If an edge-case worker process fails to publish an eviction signal, the system could display stale seat counts until the 10-second fallback TTL expires.
* **Revision Trigger:** If inventory write rates grow so high that cache eviction loops cause performance degradation on the database replicas, requiring a shift to a stream-based cache architecture.

---

## Decision 3: Cryptographic UUID Primary Keys for Bookings
* **Context:** Protect internal business data and transaction metrics while enabling multi-region data generation at the network edge without sequence locks.
* **Options Considered:**
  1. *Auto-Incrementing SERIAL Primary Keys:* Rejected. Serial IDs expose total booking volumes via simple integer scanning attacks and create write hotspots at the end of database indexes under high concurrency.
  2. *UUID v4 (Universally Unique Identifiers):* Chosen strategy.
* **Why Chosen:** UUID v4 values are generated cryptographically at the application edge tier, removing the requirement to wait for an ID sequence generation lock from the database engine.
* **Tradeoffs Accepted:** UUIDs occupy 16 bytes compared to the 4 or 8 bytes of standard integers. This increases index footprints and buffer pool memory usage in PostgreSQL.
* **Revision Trigger:** If index storage overhead degrades performance on our budget-constrained database hardware, forcing a migration to more compact sequential formats like ULIDs (Universally Unique Lexicographically Sortable Identifiers).

---

## Decision 4: SQS Queue Visibility Timeout Sizing
* **Context:** Ensure asynchronous payment processing pipelines do not double-process messages if third-party payment gateways take time to respond.
* **Options Considered:**
  1. *Standard 5-Second SQS Visibility Timeout:* Rejected. Third-party API payments regularly take longer than 5 seconds, causing other workers to pick up the same message and attempt duplicate charges.
  2. *30-Second SQS Visibility Timeout Loop:* Chosen strategy.
* **Why Chosen:** A 30-second window provides enough time for the payment worker to call external providers (with a 15-second internal timeout), handle retries, and update the database status safely.
* **Tradeoffs Accepted:** If a payment worker container crashes mid-execution, that specific user's seat assignment remains locked in a pending state for up to 30 seconds before another worker can retry it, increasing user checkout wait times.
* **Revision Trigger:** If our payment provider introduces webhooks with deterministic sub-second completion guarantees, allowing us to safely reduce our timeout windows.