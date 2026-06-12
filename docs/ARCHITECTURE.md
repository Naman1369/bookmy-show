# ShowTime End-to-End System Architecture (ARCHITECTURE.md)

   [ 500,000 Concurrent Users / 25,000 Peak RPS Burst ]
                           │
                           ▼
┌───────────────────────────────────────────────────────────┐
│                     AWS CloudFront CDN                    │◄── [See CACHE.md: Event Meta Layouts]
└─────────────────────────────┬─────────────────────────────┘
│
┌──────────────────┴──────────────────┐
(Cache Miss / POST API Calls)             (Cache Hit / Static Reads)
│                                     │
▼                                     ▼
┌───────────────────────────────────┐     ┌───────────────────────────────────┐
│   Application Load Balancer (ALB) │     │   Edge Assets / HTML Layouts      │
└──────────────────┬────────────────┘     └───────────────────────────────────┘
│ [SSL Termination / HTTPS Rate-Limiting Engine]
▼
┌───────────────────────────────────────────────────────────┐
│          Node.js API Server Auto-Scaling Group            │◄── [See README.md: 6x t3.xlarge Instances]
└──────────────┬───────────────┬──────────────────────┬─────┘
│               │                      │
[Check Cache / Set Lock]  [Write Stage]      [Enqueue Task]
│               │                      │
▼               │                      ▼
┌──────────────────────────┐   │         ┌──────────────────────────────────┐
│   Redis Cluster ElastiCache│ │         │     AWS SQS Async Payment Queue   │◄── [See QUEUE.md: Decoupling Loop]
└──────────────┬───────────┘   │         └────────────────┬─────────────────┘
│               │                          │ [Visibility Timeout: 30s]
(a) TTL Cache │               │                          │ [Max Receive Loop: 3]
(b) SETNX Lock│               │                          ▼
(c) Counter   │               │         ┌──────────────────────────────────┐
│               │         │        Dead Letter Queue (DLQ)   │
│               │         └──────────────────────────────────┘
│               │                          │
│               │                          ▼ (Poll Work Payload)
│               │         ┌──────────────────────────────────┐
│               │         │      Payment Workers (ECS Tasks) │◄── [See QUEUE.md: Worker Paths]
│               │         └────────┬─────────────────┬───────┘
│               │                  │                 │
│               │      [Trigger Notification]   [Process Charge]
│               │                  │                 │
▼               ▼                  ▼                 ▼
┌───────────────────────────────────────────┐    ┌──────────────────┐
│      PostgreSQL Primary (Writes Only)      │    │ Payment Gateway  │
└─────────────────────┬─────────────────────┘    │   (Stripe/Razor) │
│                          └──────────────────┘
[Streaming Replication]
│
▼
┌───────────────────────────────────────────┐
│   PostgreSQL Read Replicas (x2 Reads)     │◄── [See SCHEMA.md: Separate Read Traffic]
└───────────────────────────────────────────┘
│
▼
┌───────────────────────────────────────────┐
│             AWS SNS Routing               │
└─────────────────────┬─────────────────────┘
│
┌──────────┴──────────┐
▼                     ▼
┌───────────────┐     ┌───────────────┐
│   AWS SES     │     │ SMS Gateway   │
│ (Email Conf)  │     │ (Mobile Tix)  │
└───────────────┘     └───────────────┘


### Architectural Component Annotations

* **CloudFront CDN:** Serves static landing assets, event metadata wrappers, and high-density venue configurations directly from edge memory. Passes through `/api/v1/booking/*` dynamic traffic straight to the load balancers.
* **Application Load Balancer (ALB):** Performs TLS termination. Evaluates rate-limiting profiles dynamically via AWS WAF to mitigate script-based brute-force seat extraction attacks.
* **Node.js API Tier:** Horizontally auto-scales across availability zones. Handles incoming requests, validates in-memory authorization states against Redis, and generates decoupled payment tasks.
* **Redis Cluster:** Acts simultaneously as (a) a micro-TTL data cache for event seat layout profiles, (b) an atomic transactional lock engine (`SETNX` with explicit lock expirations), and (c) an anti-abuse request token tracker.
* **SQS Payment Queue:** Safely holds inbound ticket confirmation payloads. Prevents transactional pool degradation by delaying database commit actions until payment settlement completes.
* **Payment Worker Node:** Scaled worker containers executing an independent task loop: Read SQS $\rightarrow$ Verify Idempotency $\rightarrow$ Settle External Charge Gateway $\rightarrow$ Commit Status to PostgreSQL Primary $\rightarrow$ Emit Success Event to SNS $\rightarrow$ Acknowledge/Delete SQS Message.
* **PostgreSQL Primary Database:** The definitive system ledger. Accepts explicit transactional status write updates (`available` $\rightarrow$ `held` $\rightarrow$ `booked`).
* **PostgreSQL Read Replicas (x2):** Receives asynchronous replication streams. Offloads user tracking lookup dashboards and historical booking searches from the primary transactional instance.
* **SNS Event Core:** Coordinates reliable post-booking customer notifications via AWS SES (Email) and cellular carrier text gateways.