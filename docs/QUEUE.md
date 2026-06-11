# Async Order Processing Architecture (QUEUE.md)

## Section 1: Why Async?
As calculated in the concurrency math, synchronous updates to database records while waiting for external payment gateway handshakes (which routinely average 800ms to 2 seconds) will exhaust database connections at just **2,840 RPS**. 

By shifting the payment processing execution out of the core request thread and into an asynchronous queue, our application API nodes can instantly return a `202 Accepted` response to the client. This drops our database transaction hold times to under 15ms, raising our application capacity past our **25,000 RPS** target.

---

## Section 2: Queue Message Payload Specification (JSON)

```json
{
  "bookingId": "e30560a0-fa1d-4f15-998a-79a49cf9d721",
  "userId": "4c9b3d0a-1123-4b61-9e8a-dc1ff29bc012",
  "totalAmount": 12500.00,
  "paymentToken": "tok_coldplay2026_x9f28a",
  "seatIds": [
    "7a1b02c8-9124-4632-a567-0129bc34ef56",
    "7a1b02c8-9124-4632-a567-0129bc34ef57"
  ],
  "eventId": "b1b2b3b4-b5b6-b7b8-b9b0-c1c2c3c4c5c6",
  "idempotencyKey": "idem_srv_9921_1717672200"
}