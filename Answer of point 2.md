# Order Processing & Confirmation Flow (Event-Driven Architecture)

---

## 1. Request Entry

When the school admin clicks Submit, the request is sent to the Order Service.

---

## 2. Idempotency Key Generation

The service generates an IdempotencyKey internally using a deterministic hash of the request body (e.g., normalized items, schoolId).

---

## 3. Deduplication Check

- Check Redis first  
- Fallback to database if needed  

If an order with the same key exists:
- Return existing order
- Stop processing

Otherwise:
- Continue to order creation

---

## 4. Order Creation + Outbox

The Order Service:

- Creates the order
- Sets status = `Created`
- Writes order + Outbox event in a single DB transaction

A background Outbox publisher reliably sends events to RabbitMQ.

---

## 5. Messaging (RabbitMQ)

RabbitMQ is used due to:
- Durable queues
- At-least-once delivery
- Retry support

---

## 6. Downstream Services

### Inventory Service
- Consumes `OrderSubmitted`
- Reserves stock
- Emits `InventoryReserved` or `InventoryRejected`

### Payment Service
- Processes payment
- Emits `PaymentSucceeded` or `PaymentFailed`

---

## 7. State Management

Order Service acts as the **state machine**, updating order state based on events.

---

## 8. Retry & Failure Handling

- Exponential backoff retries
- Dead Letter Queues (DLQs) for failed messages

---

## 9. Email Flow

If payment succeeds but email fails:
- Order remains `Confirmed`
- Email Service retries independently without affecting order state