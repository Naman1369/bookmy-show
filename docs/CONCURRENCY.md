# Concurrency Strategy & Tradeoff Analysis (CONCURRENCY.md)

## Option A: PostgreSQL `SELECT FOR UPDATE`
This approach utilizes database transactions holding row-level locks on target seats:
```sql
BEGIN;
SELECT id, status FROM seats 
WHERE id IN (:selected_seat_ids) AND status = 'available' 
FOR UPDATE NOWAIT;
-- (Application validates availability, then updates status)
UPDATE seats SET status = 'held', held_until = NOW() + INTERVAL '10 minutes', held_by = :user_id WHERE id IN (:selected_seat_ids);
COMMIT;