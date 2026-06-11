# Cache Layer Specification (CACHE.md)

## Cache Schema Strategy

| Entity Name | Redis Key Pattern | TTL Value | Invalidation Trigger | Expiry Type |
| :--- | :--- | :--- | :--- | :--- |
| **Event Details** | `event:{event_id}:meta` | 1 Hour | Admin update or event status change | Event-Driven |
| **Category Inventory** | `event:{event_id}:inventory` | 10 Seconds | Read-Through Fallback / Seat Status Change | Hybrid (TTL + Event) |
| **Static Layout Map** | `event:{event_id}:layout` | 24 Hours | Event configuration update | TTL-Only |

---

## Architectural Exclusions
We **explicitly will not cache** individual seat states (`seat:{id}:status`). 
* **Reasoning:** In a 5-lakh user rush, checking thousands of individual seat statuses against Redis keys would generate immense network overhead and risk stale cache reads, leading to false availability displays. Individual statuses are fetched dynamically from the database using our partial composite coverage index `idx_seats_event_status`.

---

## Invalidation Strategy: Cache-Aside with Write-Through Synchronisation

We utilize a **Cache-Aside Pattern** for global lists and real-time inventory counters. When changes happen, we actively evict keys to prevent stale reads.