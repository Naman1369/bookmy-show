# ShowTime: Core Engineering Constraints & Architecture

## Constraint 1: 5 Lakh (500,000) Concurrent Users at 12:00:00 Noon

### Peak RPS Calculation
* **Assumptions:** 500,000 users arrive simultaneously. A standard user refresh/landing action plus a seat selection request generates an average of 3 API calls within the first crucial 60 seconds of the window opening.
* **Math:** $$\text{Total Requests} = 500,000 \times 3 = 1,500,000 \text{ requests}$$
  $$\text{Peak RPS} = \frac{1,500,000}{60} = 25,000 \text{ Requests Per Second (RPS)}$$

### Initial Bottlenecks
1. **Database Connection Pool Exhaustion:** PostgreSQL cannot handle 25,000 concurrent transactional operations or connections directly.
2. **Reverse Proxy / Application Tier Thread Starvation:** If downstream requests (like checking seat availability) wait on disk I/O or locks, the Application Load Balancer (ALB) or ECS Tasks will rapidly exhaust ephemeral ports and worker threads.

---

## Constraint 2: Zero Acceptable Double-Bookings

### Technical Definition
A double-booking occurs if two distinct records exist in the database assigning the same `seat_id` to two different `booking_id` records where the booking status is not `failed` or `cancelled`. Or, when a single seat row changes state from `held` to `booked` for two distinct users concurrently.

### Prevention Mechanisms
* **Immediate Mitigation:** Row-level locks inside short-lived ledger transactions combined with a strict application-enforced reservation state window (`held_until`). 
* **Mechanisms Explored:** Pessimistic locking via PostgreSQL (`SELECT FOR UPDATE`) vs. Distributed Locks via Redis. We will use a highly optimized database-level state machine coupled with localized isolation constraints.

---

## Constraint 3: $2,000/Month AWS Budget

### Infrastructure Sizing Allocation

| Component | AWS Resource Type | Estimated Monthly Cost | Purpose |
| :--- | :--- | :--- | :--- |
| **Compute** | 6x EC2 `t3.xlarge` (or ECS Tasks equivalents) | ~$550 | Application layer scaling |
| **Database** | 1x RDS PostgreSQL `r6g.xlarge` (Single AZ, Reserved) | ~$360 | Transactional core ledger |
| **Connection Proxy**| PgBouncer (Sidecar / dedicated micro-instance) | ~$30 | DB connection conservation |
| **Cache** | 2x ElastiCache Redis `r6g.large` (1 Primary, 1 Replica) | ~$270 | High-read absorption layer |
| **Queue & Networking**| AWS SQS + ALB + NAT Gateway + Data Transfer | ~$700 | Async decoupling & user traffic routing |
| **Total** | | **~$1,910 / month** | **Under budget with ~$90 buffer** |

### Budget Downgrade Scenario ($500/Month)
If the budget drops to $500/month:
1. We must migrate completely away from managed RDS/ElastiCache instances to self-hosted instances on raw, spot EC2 instances.
2. The concurrency strategy must abandon heavy database locking entirely, shifting to a distributed Redis atomic counter/bitmap structure to reject excess load *before* it touches a tiny database instance (e.g., an RDS `db.t3.medium`).