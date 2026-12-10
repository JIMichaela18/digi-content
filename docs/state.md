# Digital Content Billing and Subscription Platform: Architecture Decisions

Sections follow the topic numbers in `architecture-discovery.md`. Each lists the decision, why, trade-offs and rejected options where applicable.

---

## Topics 1-8: Domain, services, ownership, databases
- **Domain:** Customers, Plans, Subscriptions, Billing, Invoices, Payments, Notifications.
- **Services:** Customer, Subscription, Billing, Payment, Notification. A separate service exists only for a genuine bounded context or an independent scaling/deployment need.

| Service | Owns |
|---|---|
| Subscription | Plans, prices, billing intervals, subscription lifecycle, Saga state, API idempotency records |
| Billing | Invoices, invoice lines, amounts, billing status, historical financial facts |
| Payment | Payments, attempts, provider reference, payment status, external provider interaction |
| Notification | Notification records, delivery state and attempts, retries, deduplication, provider interaction, history |

- **Invoice** is a financial snapshot; Billing never queries the Subscription DB.
- **Payment** is its own bounded context. *Rejected:* combining it with Billing.
- **Pricing:** plans and prices stay in Subscription. *Rejected:* a Pricing Service in V1.
- **Notification** is outside the critical Saga. Durable state; cache is not the source of truth. Deduplication `UNIQUE(eventId, channel)`; `notificationId` is the provider idempotency key where supported.
- **Databases:** one per service. *Rejected:* shared DB or tables, cross-service SQL or FKs, direct DB access.

## Topics 9-11: Saga, compensation, payment UNKNOWN
- **Saga:** orchestration inside Subscription Service, state durable in the Subscription DB. *Rejected:* a separate Saga service.
- **Failures:** retry transient technical failures; compensate unrecoverable business failures (e.g. payment success + permanent activation failure -> refund). Compensation state is durable and retryable.
- **Payment outcomes:** SUCCESS / FAILED / UNKNOWN. UNKNOWN is resolved by provider reconciliation and idempotency. *Rejected:* auto-treating UNKNOWN as FAILED.
- **Subscription states (initial):** INACTIVE, PENDING_PAYMENT, ACTIVE. Final state machine: topic 23.

## Topic 12: Idempotency
Consolidated in topic 20.

## Topics 13-14: Command vs event, communication
- **Decision:** Client -> Gateway -> services over HTTP. Saga -> Billing/Payment via Kafka commands (CreateInvoiceCommand, ProcessPaymentCommand). Billing/Payment -> Saga via Kafka events. Subscription, Payment and Billing -> Notification via Kafka events.
- **Why:** a command requests an operation, an event states a fact that already happened. Kafka only where durable asynchronous communication adds value; HTTP where synchronous semantics are required.

## Topic 15: API Gateway
- **Decision:** controlled external entry point for routing, TLS, token validation, common policies, rate limiting, request filtering, correlation/trace propagation. No business logic; no direct exposure of internal services as a fallback.
- **Trade-off:** Gateway failure blocks new external requests while internal Kafka processing continues. Production needs Gateway redundancy.

## Topic 16: Security (partially decided)
- **Users:** OAuth2/OIDC IdP issues JWTs. Gateway validates signature, expiry, issuer, audience, claims; services also validate JWTs independently. Resource authorization belongs to the owning service.
- **Customer identity:** derived from the authenticated identity, never a client-supplied customerId. IdP identity and domain Customer ID are distinct.
- **Services:** OAuth2 Client Credentials represents the calling service, not the user. *Rejected:* forwarding user JWTs as service identity; putting user JWTs in events.
- **Kafka:** authentication/authorization is separate from event contents (details in topic 18).

## Topic 17: API contracts
- **Decision:** `POST /api/v1/subscriptions` (planId, paymentMethodId; headers Authorization, Idempotency-Key, Content-Type) returns `202 Accepted` + `Location`, subscriptionId, business status, plan snapshot, creation timestamp. Clients poll `GET /api/v1/subscriptions/{subscriptionId}`.
- **Why:** the operation is asynchronous. Internal Saga states, topics and orchestration are never exposed. A lost HTTP response does not imply the operation failed.
- **Versioning:** path versioning (`/api/v1`, `/v2`); new major version only for breaking changes; V1 and V2 may coexist; lifecycle ACTIVE -> DEPRECATED -> SUNSET -> REMOVED.
- **Models:** API DTOs are separate from domain models, JPA entities, Saga state and Kafka models.

## Topic 18: Kafka
**Topics, keys and ownership**

| Topic | Producer -> Consumers | Key |
|---|---|---|
| `billing.commands.create-invoice` | Subscription/Saga -> Billing | subscriptionId |
| `billing.events.invoice-created` | Billing -> Saga, Notification | |
| `payment.commands.process-payment` | Subscription/Saga -> Payment | subscriptionId |
| `payment.events` (Initiated, Succeeded, Failed, Refunded) | Payment -> Saga, Notification | paymentId |

- Topics follow business semantics, ordering and operational coupling; the producer owns its contract. *Rejected:* one-topic-per-message, integration-dump topics.
- Keys set partition placement and ordering scope; payload identifiers (e.g. subscriptionId in payment events) provide correlation across topics.
- One consumer group per logical consumer. `payment.events` has 3 partitions in V1. *Trade-off:* a hot payment can bottleneck on one partition; increasing partitions changes key mapping.

**Ordering**
- Kafka orders only within a partition, not globally or across topics.
- Payment assigns a per-payment sequence number in the same transaction as the state change and Outbox row. Consumers use sequence numbers for stale events, idempotency for duplicates, state machines for illegal transitions.
- Duplicate or stale events are ignored; illegal transitions are durably recorded and alerted. Notification skips stale events and never blocks. Consumers never wait indefinitely for a missing event. Saga does not depend on PaymentInitiated.

**Delivery and offsets**
- At-least-once. Kafka, Outbox and offsets do not give business exactly-once; idempotency and DB constraints do. *Rejected:* claiming exactly-once; distributed two-phase commit.
- Offsets are committed only after the business transaction commits or a duplicate is durably verified. Database and offset commits are not atomic; redelivery must be safe.

**Schema evolution and contracts**
- Schema Registry in V1 with compatibility policies, plus producer/consumer validation and automated tests. Breaking changes are versioned; V2-compatible consumers deploy first; V1 is retired only after safe migration.
- *Trade-off:* registry approval does not guarantee runtime or business correctness; dual-version support adds temporary complexity.

**Retention, replay and dead letters**
- Retention is bounded, sized for outages, recovery and replay; authoritative state lives in service databases; consumer lag is monitored.
- Replay is controlled and protected by idempotency, DB constraints and Saga transition validation. A separate consumer group gives offset isolation, not business-effect isolation.
- Failures get bounded retries, then a dead-letter topic, with durable tracking, alerting and scoped, authorized replay. Uncertain payments are reconciled with the provider before retry.
- *Trade-off:* longer retention costs storage, shorter retention complicates recovery; replay and DLQ add operational complexity.

**Security**
- Each connecting service is authenticated and authorized per topic operation, with unique credentials, credential isolation and least privilege. *Trade-off:* credential management and permission administration add operational complexity.

**Justification**
- Kafka is adopted selectively for durable asynchronous communication, independent processing and Saga coordination, at the cost of infrastructure, monitoring, security and recovery overhead. *Rejected:* multiple brokers in V1.

## Topic 19: Transactional Outbox
- **Decision:** each producer writes business state and an Outbox row in one local transaction; a publisher sends rows to Kafka afterwards (at-least-once).
- **Why:** a DB commit and a Kafka publish cannot be atomic; this prevents lost commands without distributed transactions.
- **Row contents:** id, destination, payload, status, timestamps, retry count, next retry time, last error, correlation ID, claim owner / lease expiry / claim version.
- **Publisher:** scheduled batch polling; `PUBLISHED` only after Kafka ack; exponential backoff for transient failures; permanent failures (e.g. invalid payload) separated.
- **Concurrency:** `SKIP LOCKED` row locks, short claim transactions, no locks held during Kafka send, lease expiry, claim-version fencing. *Trade-off:* fencing cannot stop a stale duplicate send; consumers rely on idempotency and sequence checks.
- **Ordering:** per-subscription command sequence; later commands wait for earlier ones; independent subscriptions proceed concurrently.
- **Kafka down:** DB stays authoritative, subscription stays `PENDING_PAYMENT`, Outbox drains on recovery.
- **Exhausted commands:** durable exceptional state, original commandId kept, never silently skipped.
- **Cleanup:** only `PUBLISHED` rows after retention, in independent batches.
- **Milestones:** `PERSISTED` (state + Outbox committed), `PUBLISHED` (Kafka acked), `PROCESSED` (consumer transaction committed or duplicate verified). Producer durability: `acks=all`, replication, min in-sync replicas, idempotence.
- **Monitored:** backlog, oldest pending age, retries, failure rate, latency, expired claims, exhausted commands, blocked subscriptions.

## Topic 20: Idempotency design
- **API:** unique (customerId, idempotencyKey), request hash stored separately. Same key + payload returns the existing operation; same key + different payload returns `409`. Idempotency record, subscription and initial Outbox row commit in one transaction. Concurrent duplicates are coordinated by DB uniqueness and bounded waiting.
- **Consumers:** each owns an Inbox/dedup table in its own DB, committed atomically with the business change. Offsets are never idempotency keys.
- **Billing:** `UNIQUE(commandId)` and `UNIQUE(subscriptionId, billingPeriod)`. On conflict, verify the existing record; never assume a duplicate.
- **Payment provider:** stable idempotency key per logical attempt; reused on retry, regenerated only after confirmed failure. *Rejected:* blind retry or automatic refund of uncertain payments.
- **UNKNOWN:** Payment owns reconciliation; Saga stays `PENDING_PAYMENT` until a confirmed outcome.
- **Stale events:** Saga ignores duplicate/stale events and defers sequence gaps and illegal transitions for investigation and reconciliation. Sequence ordering never overrides business-state validation.
- **Retention:** per service; dedup expiry never removes business-level uniqueness; replayed old commands are verified against existing invoice facts.
- **Crash recovery:** if offset management is unsafe, pause the partition; never commit past an unprocessed message.
- **Identities:** `idempotencyKey`, `commandId`, `eventId`, `paymentId`, `sequenceNumber` are distinct; the same commandId/eventId is reused when republishing the same logical message.

---

## Open design areas
- Schema Evolution: registry selection, serialization format, compatibility mode, optional fields/defaults, CI checks, rollout.
- Replay, dead letters and failure recovery: expired-event recovery, replay completion criteria, unresolved workflow recovery.
- Retry, timeouts, missing events: retry policies, backoff, delayed or missing events, workflow deadlines.
- Saga state machine and cross-topic correlation: workflow identity, out-of-order events, legal transitions, payment retries, compensation, refund recovery, safe activation.
- Eventual consistency and cross-service recovery.
- Retention and cleanup configuration; platform and version verification (Docker Compose setup, exact Spring Boot version, Java 27 compatibility): implementation stage.