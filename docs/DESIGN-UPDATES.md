# Post-Roast System Design Updates (DESIGN-UPDATES.md)

## Update 1: Distributed Anti-Hoarding Throttle
* **Triggered by:** Panel Question 3 - Risk of inventory abuse from scripts or malicious actors hoarding seats.
* **What Changed:** Introduced an atomic seat-hold tracking counter inside the Redis layer for each user session: `user:{user_id}:hold_count`.
[Inbound Hold Request]
│
▼
INCRBY user:{id}:hold_count 1
│
├───────( Value > 6 )──────► [Reject: Limit Exceeded] (Decrement Counter)
│
└───────( Value <= 6 )─────► [Proceed to DB Reservation]

* **Why This is Necessary:** The original design relied on application-level checks, which left a race condition open where an automated user could bypass limits by sending concurrent multi-seat requests simultaneously. This update stops hoarding attempts at the memory tier before they can consume database connections.
* **What it Costs:** Adds minimal latency (~1.2ms) for an additional Redis check per reservation attempt and requires a small amount of extra cache memory to store user session counters.
* **What it Still Doesn't Solve:** Does not prevent a coordinated attacker from creating multiple distinct user accounts using different phone numbers and email addresses to bypass the per-user constraint.

---

## Update 2: Real-time Queue Depth Alerting and Auto-Scaling Hook
* **Triggered by:** Panel Question 4 - Unmanaged cloud cost spikes and the risk of unmonitored queue backlogs during flash sales.
* **What Changed:** Added a CloudWatch alarm that monitors the SQS metric `ApproximateNumberOfMessagesVisible`. If the backlog exceeds 10,000 messages for more than 60 seconds, it triggers an alert and scales out our worker instances up to a strict cap.
* **Why This is Necessary:** The original design assumed standard consumer polling would keep pace with incoming traffic. If a downstream payment gateway encounters slowdowns, messages would pile up undetected, causing checkouts to stall and impacting the user experience.
* **What it Costs:** Adds a nominal fee for CloudWatch custom metric monitoring and alarm routing configurations (~$15/month).
* **What it Still Doesn't Solve:** If a payment gateway goes down completely, scaling up worker instances will not resolve the issue. Instead, it will speed up gateway timeout errors until a circuit breaker pauses the queue processing.