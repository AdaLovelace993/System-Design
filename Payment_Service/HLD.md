# A high-level payment system can be designed around one core principle: never charge a customer twice, even if requests are retried, services crash, or payment providers time out.

1. High-level architecture

                         ┌──────────────────┐
                         │   Client / App    │
                         └────────┬─────────┘
                                  │
                           HTTPS / API
                                  │
                         ┌────────▼─────────┐
                         │   API Gateway    │
                         │ Auth / RateLimit │
                         └────────┬─────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │      Payment Service      │
                    │                            │
                    │ Create / Authorize /       │
                    │ Capture / Refund / Status  │
                    └──────┬─────────┬──────────┘
                           │         │
              ┌────────────┘         └─────────────┐
              ▼                                    ▼
     ┌─────────────────┐                  ┌─────────────────┐
     │ Idempotency /   │                  │ Payment Provider│
     │ Transaction DB  │                  │ Adapter Layer   │
     └─────────────────┘                  └────────┬────────┘
                                                   │
                                  ┌────────────────┼───────────────┐
                                  ▼                ▼               ▼
                              Stripe/PSP A     PSP B           Bank/UPI
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ Webhook Handler  │
                         └────────┬─────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │ Event Bus / Kafka         │
                    └───┬─────────┬─────────┬───┘
                        ▼         ▼         ▼
                   Ledger      Notification  Fraud
                   Service       Service     Service


2. Core services

# Payment Service

* Creates payment attempts.
* Performs authorization/capture.
* Handles refunds and cancellations.
* Maintains payment state.
* Provides idempotent APIs.

# Payment Provider Adapter

* Abstracts different PSPs/banks.
Example:
* PaymentProvider
   ├── StripeAdapter
   ├── AdyenAdapter
   ├── RazorpayAdapter
   └── Bank/UPIAdapter

# Ledger Service

* Records the financial truth.
* Uses double-entry accounting.
* Should be treated as an append-only financial record rather than simply updating a balance column.

# Webhook Service

* Receives asynchronous payment events.
* Validates signatures.
* Deduplicates events.
* Updates payment state.
* Publishes events to Kafka/event bus.

# Fraud/Risk Service

* Evaluates transaction risk.
* Can block, challenge, or allow a transaction.

# Notification Service

* Sends payment success/failure notifications.
* Should consume events asynchronously rather than blocking the payment path.

3. Payment state machine

A payment should have explicit states:
CREATED
   │
   ▼
PROCESSING
   │
   ├──────────────► FAILED
   │
   ▼
AUTHORIZED
   │
   ▼
CAPTURED
   │
   ├──────────────► REFUNDED
   │
   └──────────────► PARTIALLY_REFUNDED

4. Most important problem: idempotency

Suppose the client sends:

The server processes the payment, but the network fails before returning the response.

The client retries.

Without idempotency:
Request 1 → Charge $100 → timeout
Request 2 → Charge $100 → SUCCESS

Customer gets charged $200 ❌

With idempotency:
Request 1 → Idempotency Key abc123 → Charge $100
Request 2 → Idempotency Key abc123 → Return original result

The database should enforce uniqueness: UNIQUE(merchant_id, idempotency_key)

5. Handling provider timeouts

This is one of the most important interview scenarios.

Our Service
    │
    │ Charge $100
    ▼
Payment Provider
    │
    │ Successfully charges card
    ▼
Provider
    X  response lost
    │
    ▼
Our Service → TIMEOUT

We cannot assume failure.

The payment could be:
SUCCESS
FAILED
PENDING
UNKNOWN

For UNKNOWN:

Persist the transaction.
Don't blindly retry the charge.
Query the provider using the provider transaction ID/idempotency key.
Wait for webhook/reconciliation.
Eventually resolve the payment.

This prevents double charging.

For UNKNOWN:

Persist the transaction.
Don't blindly retry the charge.
Query the provider using the provider transaction ID/idempotency key.
Wait for webhook/reconciliation.
Eventually resolve the payment.

This prevents double charging.

6. Database design

A simplified relational model:
payments
---------
payment_id
merchant_id
customer_id
amount
currency
status
provider
provider_payment_id
idempotency_key
created_at
updated_at

payment_attempts
----------------
attempt_id
payment_id
provider
provider_reference
status
error_code
created_at

refunds
-------
refund_id
payment_id
amount
status
provider_reference
created_at

ledger_entries
--------------
entry_id
transaction_id
account_id
debit
credit
currency
created_at

Use a relational database for the transactional/payment data because consistency and constraints are critical.

7. Sync vs async path

The critical payment path should be short:
Client
  │
  ▼
Payment API
  │
  ├── Validate
  ├── Idempotency check
  ├── Create payment
  ├── Call PSP
  └── Return result

Non-critical operations should be asynchronous:
Payment successful
       │
       ▼
     Kafka
   ┌───┼────┬─────────┐
   ▼   ▼    ▼         ▼
Ledger Email Fraud  Analytics

8. Reliability

Important mechanisms:

Idempotency keys for APIs and provider calls.
Database transactions.
Unique constraints.
Outbox pattern for reliable event publishing.
Retry with exponential backoff.
Dead-letter queues.
Circuit breakers around payment providers.
Provider failover where appropriate.
Webhook deduplication.
Periodic payment reconciliation.

A particularly important pattern is:
DB Transaction
     │
     ├── Update payment
     └── Write outbox event
             │
             ▼
        Outbox Processor
             │
             ▼
           Kafka

9. Reconciliation

Never rely exclusively on your application's records.

Periodically:
Your DB
   │
   │ Compare
   ▼
PSP Settlement/Transaction Report

Find:
Our DB: SUCCESS
PSP:    FAILED

or
Our DB: PENDING
PSP:    SUCCESS

and correct/review the discrepancy.

For a serious payment system, reconciliation is a fundamental component, not an afterthought.

10. Security

For card payments, minimize handling of raw card data.

Prefer:
Client
  │
  │ Card details
  ▼
PSP / Tokenization
  │
  ▼
Payment Token
  │
  ▼
Your Backend

Also use:

TLS everywhere.
Encryption at rest.
KMS/HSM for sensitive keys.
Strict access control.
Audit logs.
Request authentication.
Webhook signature verification.
PCI-DSS-compliant architecture where applicable.

11. Scaling

Payment traffic can be horizontally scaled:
                 Load Balancer
                /      |      \
               ▼       ▼       ▼
           Payment   Payment   Payment
           Server    Server    Server
               \       |       /
                ▼      ▼      ▼
                 Primary DB
                     │
              Read Replicas

Use Kafka/event streaming for high-volume asynchronous workloads.

For the database, partition/shard based on an appropriate key such as merchant/account/transaction ID once scale requires it.

But don't sacrifice transactional correctness for premature scalability.

12. Key interview discussion points

If this is a system-design interview, I'd emphasize these five areas:

Idempotency — how do we guarantee a retry doesn't double-charge?
Consistency — what is the source of truth for money?
Failure handling — what happens when the PSP times out?
Reconciliation — how do we detect mismatches with the provider?
Ledger — how do we maintain an immutable, auditable financial record?