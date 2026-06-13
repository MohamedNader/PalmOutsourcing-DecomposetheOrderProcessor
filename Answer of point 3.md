# Order Submission Flow (Redis + DB Idempotency + 30s Window)

---

## 1. Request Entry

When the school admin clicks Submit Order, the request is sent to the Order Service with order details (items, schoolId, etc.).  

---

## 2. Idempotency Key Generation

The Order Service generates an IdempotencyKey by hashing the request body so identical requests map to the same key.

---

## 3. First-Level Check (Redis)

- If key EXISTS:
  - Return existing OrderId immediately
  - Stop processing

- If NOT EXISTS:
  - Proceed to database check

---

## 4. Second-Level Check (Database)

- If order exists with same IdempotencyKey (within 30s window):
  - Return existing OrderId
  - Do NOT create duplicate

- If NOT EXISTS:
  - Proceed to create new order

## 5. Summary

This design prevents duplicate orders caused by retries or UI delays. Redis provides fast deduplication, while the database ensures correctness as the source of truth. The 30-second window configured.