## Advanced Payment System Interview Questions
# 1. Idempotency & duplicate payments
* How would you guarantee that a customer is never charged twice if the client retries the request?
* Where would you store the idempotency key?
* What happens if two requests with the same idempotency key arrive concurrently?
* What if the first request is still PROCESSING when the second request arrives?
* How long should an idempotency key remain valid?
* What happens if the same idempotency key is reused with a different amount?
* Can you make idempotency work across multiple payment providers?
* What happens if your DB commits the payment but crashes before calling the PSP?

Follow-up:
* Design an idempotency mechanism that works correctly across multiple application servers.

# 2. Payment provider failures
* The PSP times out. How do you know whether the customer was charged?
* Would you retry the payment after a timeout?
* What's the difference between:
    FAILED
    PENDING
    UNKNOWN
* How would you recover an UNKNOWN payment?
* What if the PSP returns success but your server crashes before persisting it?
* What if your DB says FAILED but the PSP says SUCCESS?
* How would you design automatic reconciliation?
* What if the PSP's webhook arrives before the synchronous API response?
* What if the webhook arrives multiple times?
* What if the webhook arrives before your payment record exists?

# 3. Distributed transactions
You have:
    Payment DB
       +
    PSP
       +
    Ledger DB

* How do you maintain consistency across all three?

* Would you use 2-phase commit?
* Why can't you simply put the PSP call inside a DB transaction?
* Explain how the Saga pattern could be used here.
* Where would you use the Outbox Pattern?
* What happens if:
    DB update → SUCCESS
    Kafka publish → FAIL
    What happens if:
    Kafka publish → SUCCESS
    DB commit → FAIL
* How would you make event processing at least once but still avoid duplicate financial transactions?

# 4. Payment state machine
* Design the complete payment state machine.

For example:

    CREATED
       ↓
    PROCESSING
       ↓
    AUTHORIZED
       ↓
    CAPTURED
       ↓
    REFUNDED

Then the interviewer may ask:

* Can CAPTURED → PROCESSING happen?
* Can FAILED → CAPTURED happen?
* What happens if two workers try to transition the same payment simultaneously?
* How do you enforce valid state transitions?
* Would you use optimistic locking or pessimistic locking?
* How would you handle a payment stuck in PROCESSING for 24 hours?

# 5. Ledger & financial correctness

This is where advanced interviews often become difficult.

* Why isn't the payments table sufficient as the source of truth?
* Explain double-entry bookkeeping in a payment system.
* Suppose customer A pays merchant B ₹1,000. What ledger entries are created?
* How do you represent a refund?
* How do you represent a partial refund?
* How do you handle transaction fees?
* How do you prevent a ledger from becoming inconsistent?
* Should ledger entries ever be updated or deleted?
* How would you calculate a merchant's balance from the ledger?
* How would you detect if the ledger has become corrupted?
* How would you handle currency conversion?

A good follow-up # Scenario:
* Customer pays ₹1,000. PSP charges ₹20 fee. Merchant should receive ₹980. Show the double-entry ledger entries.

# 6. Concurrency
* Two refund requests arrive simultaneously for a ₹1,000 payment:
    Refund #1 → ₹700
    Refund #2 → ₹700

How do you prevent the customer from receiving ₹1,400?

* What database constraints would you use?
Would you use:
SELECT ... FOR UPDATE

or optimistic locking?

* How would your solution work across multiple payment-service instances?
* Can Redis locks solve this problem?
* What happens if the Redis lock expires while the operation is still running?

# 7. Webhooks
* Why are webhooks necessary if we already have synchronous APIs?
* How do you authenticate a webhook?
* How do you prevent replay attacks?
* How do you deduplicate webhook events?
* Should webhook processing be synchronous?
* What if webhook processing fails 10 times?
* How would you design a dead-letter queue?
* What if webhook events arrive out of order?

Example:

Event A: PAYMENT_CAPTURED
Event B: PAYMENT_AUTHORIZED

B arrives after A.

* What should happen?

# 8. Exactly-once processing
* Does Kafka provide exactly-once payment processing?
* What's the difference between:
    at-most-once
    at-least-once
    exactly-once
* Why is exactly-once end-to-end processing difficult?
* How would you design an effectively-once payment workflow?
* If Kafka delivers the same PAYMENT_SUCCESS event 5 times, what happens?

A strong answer usually involves:

    Event ID
       +
    Idempotent consumer
       +
    Unique DB constraint
       +
    Transactional state transition

# 9. Database design
* Why would you choose PostgreSQL/MySQL over Cassandra for payment transactions?
* Which tables require strong consistency?
* Which data can eventually be consistent?
* How would you partition the payment table at 10 billion transactions?
* What would you use as the partition key?
* How would you generate globally unique transaction IDs?
* Would you use UUID, Snowflake IDs, or database sequences?
* How would you prevent hot partitions?
* How would you perform schema migrations on a payment database without downtime?

# 10. High availability & disaster recovery
* Your primary payment DB goes down during a transaction. What happens?
* How would you design multi-region payment processing?
* Would you use active-active or active-passive?
* What happens if both regions process the same payment?
* How would you prevent duplicate payments during a regional failover?
* What's your RPO/RTO requirement?
* How would you recover after losing an entire database region?
* How would you verify that recovered financial data is correct?

# 11. Multi-PSP architecture

Suppose you support:

PSP A
PSP B
PSP C
* How would you decide which PSP receives a payment?
* Would you fail over automatically from PSP A to PSP B?
* Why can blindly retrying on another PSP be dangerous?
* How would you handle PSP-specific error codes?
* How do you normalize different PSP APIs?
* What if PSP A says SUCCESS and PSP B says SUCCESS because of a retry?
* How would you maintain provider-specific idempotency?
* How would you route based on:
    country
    currency
    payment method
    success rate
    latency
    cost
    PSP availability

# 12. Fraud & risk
* Where does the fraud service sit in the payment flow?
* Should fraud checking be synchronous or asynchronous?
* What happens if the fraud service is unavailable?
* How would you build a real-time fraud scoring system?
* What signals might you use?

For example:
    IP
    Device
    Velocity
    Amount
    Merchant
    Location
    Historical behavior
    Payment instrument

* How would you prevent fraud checks from adding 500 ms to every payment?
* How would you handle false positives?

# 13. Security
* Why shouldn't your backend store raw card numbers?
* What is tokenization?
* What parts of the system fall under PCI-DSS scope?
* How would you secure PSP credentials?
* Where would you store encryption keys?
* How do you prevent webhook spoofing?
* How would you detect suspicious API activity?
* How would you protect payment APIs against replay attacks?

# 14. Scaling # Scenario

The interviewer may suddenly say:
Your system currently processes 1,000 TPS, but tomorrow you expect 100,000 TPS. What changes?

You should discuss:

                    Load Balancer
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
           Payment    Payment    Payment
           Service    Service    Service
              │          │          │
              └──────────┼──────────┘
                         ▼
                    Partitioned DB
                         │
                         ▼
                       Kafka
                  ┌──────┼──────┐
                  ▼      ▼      ▼
                Ledger Fraud Analytics

Then expect questions about:

*   DB bottlenecks
*   connection pools
*   Kafka partitions
*   hot keys
*   caching
*   backpressure
*   rate limiting
*   PSP limits
*   database sharding
*   asynchronous processing

# 15. Very difficult # Scenario questions

* These are excellent Staff/Principal-level interview questions.

# Scenario 1 — Timeout
* You send a ₹10,000 payment to the PSP. The PSP charges the customer successfully, but your API times out. Your database has PROCESSING. What happens next?

# Scenario 2 — Duplicate request
* Two identical requests arrive at exactly the same millisecond on different servers. How do you guarantee only one payment is created?

# Scenario 3 — Duplicate refund
* A merchant sends two refund requests for ₹500 against a ₹500 payment. Both requests reach different servers simultaneously. Design the solution.

# Scenario 4 — Out-of-order events
* You receive:
    PAYMENT_CAPTURED
    PAYMENT_AUTHORIZED
    PAYMENT_CREATED

    in that order. How does your system process them safely?

# Scenario 5 — Database failure
* PSP returns SUCCESS, but your database crashes before you save the result. How do you recover?

# Scenario 6 — Kafka failure
* Payment is successfully captured, DB is updated, but Kafka is unavailable. How do you ensure downstream services eventually receive the event?

# Scenario 7 — PSP inconsistency
* Your database says:

    payment_id = 123
    status = FAILED

    but the PSP dashboard says:

    SUCCESS

    Which one is correct, and how do you resolve it?

# Scenario 8 — Multi-region
* A user submits a payment in India. Region A becomes unavailable immediately after sending the payment to the PSP. Region B receives the retry. How do you prevent a double charge?

# Scenario 9 — Ledger mismatch
* Your payment table says ₹10 crore was collected today, but the ledger says ₹9.99 crore. How would you detect, investigate, and repair the discrepancy?

# Scenario 10 — PSP outage
* PSP A has a 30% failure rate. Should you automatically send failed transactions to PSP B?
The expected discussion is not simply "yes." You need to distinguish failures where the PSP definitely didn't process the payment from UNKNOWN outcomes where retrying could double-charge the customer.