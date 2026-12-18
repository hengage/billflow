# BillFlow Architecture

## 1. Purpose and scope

This document describes the architecture implemented in the BillFlow repository. It is intended for engineers who develop, operate, review, or extend the system.

BillFlow is a backend API for user authentication, wallet funding, payment processing, and subscription management. It supports NGN payments through Paystack and USD payments through Stripe, performs background work with Celery, and uses a transactional outbox to make notification delivery reliable.

This document is the source of truth for the implemented architecture. `BILLFLOW_SPEC.md` contains earlier product and design material and may describe capabilities that have not been implemented.

## 2. Architectural style

BillFlow is a **modular Django monolith**. One codebase and one relational database contain several domain-oriented Django apps. The domains have separate models, API views, services, and tasks, but they are deployed together.

The application combines:

- synchronous HTTP APIs for commands and queries;
- database transactions for consistency within a request;
- Redis-backed Celery queues for asynchronous work;
- idempotency keys with recovery points for safe retries of payment operations;
- a transactional outbox for reliable hand-off from database transactions to workers;
- adapters around external payment and email providers.

The principal design goal is safe financial processing. Idempotency, row locking, immutable transaction records, signed webhook validation, and recoverable background processing reduce duplicate or lost side effects.

## 3. Foundational patterns and references

Two reliability problems shape most of the design:

1. **A client or worker may repeat a request** after a timeout, crash, or network failure. Repeating it must not charge a user twice or lose progress.
2. **A database commit and a message publish cannot be made atomic.** A process can commit state and die before enqueuing the follow-up work, or enqueue work for a transaction that later rolls back.

BillFlow addresses these with patterns taken from the following sources.

### 3.1 Idempotency keys and atomic phases (Brandur Leach)

Source: [Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys). Related: [Stripe's engineering post on idempotency](https://stripe.com/blog/idempotency).

Core ideas adopted:

- **The client supplies the idempotency key.** The server cannot recognize a retry of a request it never saw, so a server-generated key does not provide idempotency.
- **Persist the key and the original request parameters.** A retry with the same key but different parameters is rejected as misuse.
- **Split a request into atomic phases.** Each phase is a short database transaction that commits a **recovery point**. A retry resumes from the last committed recovery point instead of starting over.
- **Never call a foreign service inside a transaction.** A provider call (a "foreign state mutation") cannot be rolled back and has unpredictable latency. Holding row locks across it causes lock contention and connection-pool exhaustion. The call runs between transactions.
- **Lock the key during processing.** A `locked_at` timestamp lets concurrent requests detect in-flight work. A lock older than a threshold is considered stale (the worker died) and may be taken over.
- **Store the terminal response.** Once the key reaches its final recovery point, retries replay the stored status and body without re-executing anything. Non-retryable failures are also terminal and are replayed.
- **Stage side effects.** Jobs triggered by the request are enqueued transactionally (see 3.2).

#### How BillFlow applies it

| Brandur concept                              | BillFlow implementation                                                                                                                                                                                              |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Idempotency key record                       | `IdempotencyKey` (`payments` app), unique on `(user, key, request_path)`. Stores `request_params`, `recovery_point`, `locked_at`, `response_code`, `response_body`.                                                  |
| Client-supplied key                          | `X-Idempotency-Key` header on payment initiation and wallet top-up.                                                                                                                                                  |
| Atomic phases and recovery points            | `apps/payments/services/processor.py` (`PaymentProcessor`): `started` -> `payment_created` -> `finished`.                                                                                                               |
| Foreign state mutation outside a transaction | The Paystack or Stripe call runs between the "create pending `Payment`" transaction and the "finalize" transaction.                                                                                                  |
| Concurrent request handling                  | The key is inserted inside a savepoint (nested `atomic`). On `IntegrityError` the row is locked with `select_for_update()` and inspected. The unique constraint, not application timing, serializes racing requests. |
| Stale lock recovery                          | `locked_at` older than the stale threshold allows a new request to resume from the stored recovery point.                                                                                                            |
| Parameter mismatch                           | A reused key with different `request_params` is rejected.                                                                                                                                                            |
| Terminal response replay                     | `finished` keys return the stored `response_body` and `response_code`. Permanent provider rejections are finalized and replayed as well. Transient provider failures leave the key resumable.                        |
| Namespacing                                  | `request_path` scopes a key to an endpoint so one UUID cannot collide across operations.                                                                                                                             |

The same shape is reused for subscription auto-renewal in `apps/subscriptions/services/auto_renewal.py` (`AutoRenewalProcessor`). Renewals have no client, so keys are server-derived per attempt (`renewal-<subscription_id>-v<attempt>`). The attempt counter records how many charges were tried, regardless of outcome. The final state of a renewal is confirmed by the provider webhook.

#### Deliberate differences from the reference

- Brandur's example uses a single HTTP request path. BillFlow also has asynchronous confirmation: the provider webhook completes the business effect (wallet credit, subscription activation or renewal). The idempotency key therefore tracks "this initiation attempt is complete," not "the money has settled."
- Wallet credits are additionally protected by a unique `WalletTransaction.reference`, so webhook redelivery cannot credit twice even if upstream deduplication fails.

### 3.2 Transactional outbox (microservices.io) and transactionally staged job drains (Brandur)

Sources:

- [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) (Chris Richardson)
- [Transactionally Staged Job Drains in Postgres](https://brandur.org/job-drain) (Brandur Leach)

#### The problem

A service must update its database and also trigger an external effect (publish a message, enqueue a job, send an email). Doing both without a distributed transaction creates failure windows:

- commit succeeds, publish fails: the effect is lost;
- publish succeeds, commit rolls back: the effect refers to state that never existed;
- enqueue happens before commit: a worker may run before the row is visible.

#### The pattern

1. In the **same local transaction** as the business change, insert a row into an **outbox table** describing the work to do. Either both are committed or neither is.
2. A separate **relay** reads committed outbox rows and publishes them to the queue or broker. microservices.io describes two relay styles: a _polling publisher_ that queries the table, and _transaction log tailing_ that reads the database log. Brandur's job-drain variant is a polling publisher that claims batches with `SELECT ... FOR UPDATE SKIP LOCKED` so multiple drainers do not collide.
3. The relay marks (or deletes) rows after publishing.

Resulting guarantees and costs:

- **Atomic staging:** work exists if and only if the business transaction committed.
- **At-least-once delivery:** the relay can crash after publishing and before marking the row, so a message may be published more than once. **Consumers must be idempotent** or deduplicate by message ID.
- **Added operational surface:** a relay, retention, stale-row recovery, and monitoring.

#### How BillFlow applies it

| Pattern element      | BillFlow implementation                                                                                                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Outbox table         | `Outbox` model in the `infra` app. Stores job type, payload, status, and timestamps.                                                                                                          |
| Atomic staging       | Business code inserts an outbox row inside the same `transaction.atomic()` as the domain change (for example, a payment confirmation and its notification).                                   |
| Polling publisher    | A Celery Beat job drains `PENDING` rows in batches, enqueues their IDs to the notification queue, and marks them `DRAINED`.                                                                   |
| Skip-locked claiming | Drainer claims batches with row locks and `SKIP LOCKED` so concurrent drainers never process the same row.                                                                                    |
| Consumer             | Notification workers load the row by ID, render the template, send through the configured email adapter (console or Brevo), and record the final state (`SENT` or failed with error details). |
| Stale-entry recovery | A scheduled recovery job re-queues rows that were never drained or never completed.                                                                                                           |

#### Deliberate differences from the reference

- Brandur's drain deletes rows once enqueued. BillFlow **retains rows with a status** so the outbox doubles as an audit trail for support and debugging. Retention and archival therefore need an explicit policy.
- The relay is a polling publisher. Log tailing (CDC) is not used, to avoid additional infrastructure.

#### Delivery semantics and open items

The pipeline is **at-least-once**. Two edge cases follow directly from that and are tracked as design follow-ups:

1. **Duplicate send window.** If a worker dies after the provider accepted the email but before the row is marked `SENT`, a Celery retry can send the email again. Mitigations under consideration: claim the row with a conditional status update (`PENDING -> SENDING`) before dispatch so only one worker proceeds, and pass a stable per-message idempotency key to the provider where supported. Provider idempotency is not portable across adapters, so the database claim is the primary control.
2. **Stuck `DRAINED` rows.** If a task is lost after the drainer enqueues and marks the row, recovery must also consider `DRAINED` rows whose `updated_at` is older than a threshold, not only `PENDING`. The recovery job should reset such rows so they are drained again.

Both are consequences of the same rule from the outbox pattern: the relay can only guarantee delivery at least once, so the consumer and the recovery job must be designed for repeats.

### 3.3 Pattern map

```mermaid
flowchart TB
    subgraph Request["Request path (Brandur: idempotency keys)"]
        K[Acquire / create IdempotencyKey]
        P1[Phase: create pending Payment]
        F[Foreign call to provider<br/>outside any transaction]
        P2[Phase: store terminal response]
        K --> P1 --> F --> P2
    end
    subgraph Async["Async path (microservices.io + Brandur job drain)"]
        W[Webhook / domain transaction]
        O[(Outbox row staged in same transaction)]
        D[Drainer: claim with SKIP LOCKED]
        Q[Celery queue]
        C[Idempotent consumer]
        W --> O --> D --> Q --> C
    end
    P2 -. stage side effects .-> O
```

## 4. System context

```mermaid
flowchart LR
    Client[Web or mobile client] -->|HTTPS / JSON| API[BillFlow API]
    Admin[Operations administrator] -->|HTTPS| API
    Paystack[Paystack] <-->|Payment API and webhooks| API
    Stripe[Stripe] <-->|Payment API and webhooks| API
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis)]
    Worker[Celery workers] --> DB
    Worker --> Redis
    Worker --> Email[Console or Brevo email provider]
    Beat[Celery Beat] --> Redis
```

| Actor or system | Responsibility                                                                                |
| --------------- | --------------------------------------------------------------------------------------------- |
| API client      | Registers and authenticates users, initiates payments, and manages wallets and subscriptions. |
| Administrator   | Manages operational data through Django Admin and creates plans through protected APIs.       |
| Paystack        | Processes NGN payments and returns signed payment events.                                     |
| Stripe          | Processes USD payments and returns signed payment events.                                     |
| Brevo           | Sends production email; the console adapter is used for local development.                    |

## 5. Runtime topology

The development topology in `docker-compose.yml` contains five services:

| Service       | Runtime responsibility                                            |
| ------------- | ----------------------------------------------------------------- |
| `web`         | Runs Django through Daphne on port 8000.                          |
| `postgres`    | Stores all application, audit, idempotency, and outbox data.      |
| `redis`       | Provides Django caching and the Celery broker/result backend.     |
| `celery`      | Consumes default, webhook, notification, and auto-renewal queues. |
| `celery-beat` | Publishes scheduled jobs using the database scheduler.            |

The `web`, `celery`, and `celery-beat` services are built from the same image and source tree. PostgreSQL and Redis data are persisted in named volumes.

```mermaid
flowchart TB
    subgraph Application image
        Web[Daphne / Django]
        Celery[Celery worker]
        Beat[Celery Beat]
    end
    Web --> Postgres[(PostgreSQL 15)]
    Web --> Redis[(Redis 7)]
    Celery --> Postgres
    Celery --> Redis
    Beat --> Postgres
    Beat --> Redis
```

## 6. Codebase boundaries

### Django project and shared packages

| Package        | Responsibility                                                                 |
| -------------- | ------------------------------------------------------------------------------ |
| `billflow`     | Settings, root URL routing, ASGI/WSGI entry points, Celery setup, and logging. |
| `api_response` | Consistent response envelopes, exception types, and HTTP error handlers.       |
| `utils`        | Cross-cutting helpers such as currency, paths, messages, and Celery utilities. |

### Domain apps

| App              | Owns                                                                                              | Depends on                                  |
| ---------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `users`          | Custom email-based user and role model.                                                           | Django authentication.                      |
| `authentication` | Registration, JWT login/logout/refresh, profile, Google OAuth, and password reset.                | `users`, Simple JWT, dj-rest-auth, allauth. |
| `wallets`        | One wallet per user, balance mutation, and immutable wallet transactions.                         | `users`, `payments`.                        |
| `payments`       | Payment intent, idempotency, provider adapters, webhook audit/processing, stored provider tokens. | `users`, Paystack, Stripe, Celery.          |
| `subscriptions`  | Plans, subscription lifecycle, renewal, cancellation, plan switching, and auto-renewal.           | `users`, `payments`, `wallets`, Celery.     |
| `notifications`  | User preferences, in-app notification records, templates, email adapters, and notification tasks. | `users`, `infra`, Celery, Brevo.            |
| `infra`          | Generic transactional outbox and drainer implementation.                                          | PostgreSQL, Celery.                         |

Dependencies should point from API/orchestration code toward domain services and provider adapters. Views validate transport input and delegate business rules to services rather than implementing provider-specific logic directly.

## 7. Request processing

The root router exposes APIs under `/api/` for authentication, notifications, wallets, payments, and subscriptions. OpenAPI JSON, Swagger UI, and ReDoc are generated by drf-spectacular.

```mermaid
flowchart LR
    Request --> Middleware
    Middleware --> JWT[JWT authentication]
    JWT --> View[DRF API view]
    View --> Serializer[Serializer validation]
    Serializer --> Service[Domain service]
    Service --> Model[Django ORM transaction]
    Model --> Response[Standard API envelope]
```

DRF uses JWT authentication and authenticated access by default. Public endpoints, such as registration, login, and payment webhooks, explicitly relax that default. Domain permissions add owner, customer, and administrator checks where required.

## 8. Core data model

```mermaid
erDiagram
    USER ||--|| WALLET : owns
    USER ||--o{ PAYMENT : initiates
    USER ||--o{ SUBSCRIPTION : holds
    USER ||--o{ STORED_PAYMENT_METHOD : stores
    USER ||--|| USER_NOTIFICATION_PREFERENCES : configures
    USER ||--o{ NOTIFICATION : receives
    WALLET ||--o{ WALLET_TRANSACTION : records
    PLAN ||--o{ SUBSCRIPTION : defines
    PAYMENT o|--o| SUBSCRIPTION : activates
    IDEMPOTENCY_KEY o|--o| PAYMENT : protects
```

Ownership and integrity rules:

- `User.email` is the login identifier and is unique.
- A user has one `Wallet`; a signal creates it when the user is created.
- `WalletTransaction` is an immutable ledger entry with a unique reference.
- `Payment` is the internal source of truth for a payment intent; provider references and safe card display metadata are attached to it.
- `IdempotencyKey` is unique per user, request path, and client key.
- `WebhookLog` stores the received payload before asynchronous processing and records permanent failures.
- `Subscription.amount_paid` snapshots the price at activation so later plan-price changes do not rewrite history.
- A subscription may reference the payment that activated it.
- `StoredPaymentMethod` contains provider tokens and display metadata, never raw card details.
- `Outbox` stores staged asynchronous jobs and their delivery state.

## 9. Critical flows

### 9.1 Payment initiation and idempotency

Implements the Brandur pattern from section 3.1.

Payment initiation requires an `X-Idempotency-Key`. The processor namespaces the key by user and request path, stores the original parameters, and advances through recovery points. A completed retry returns the saved response rather than creating another provider charge.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as PostgreSQL
    participant P as Payment provider
    C->>A: Initiate payment + idempotency key
    A->>D: tx1: lock/create idempotency record
    A->>D: tx2: create pending Payment, recovery point = payment_created
    A->>P: Foreign call (no open transaction)
    P-->>A: Checkout/payment response
    A->>D: tx3: save response, recovery point = finished
    A-->>C: Provider checkout data
```

Failure behavior by recovery point:

| Crash or failure point                        | Retry behavior                                                                                                                                                                |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Before tx1 commits                            | Key does not exist; request starts fresh.                                                                                                                                     |
| After tx1, before tx2                         | Resumes at `started`; creates the `Payment`.                                                                                                                                  |
| After tx2, before or during the provider call | Resumes at `payment_created`; calls the provider again using the same internal payment reference. Reconciliation can verify provider-side state for stuck `pending` payments. |
| Provider transient failure                    | Key stays resumable; client retries with the same key.                                                                                                                        |
| Provider permanent rejection                  | Key is finalized with the error response and replayed on retry.                                                                                                               |
| After tx3                                     | Retry returns the stored response immediately.                                                                                                                                |

The capacity limiter protects provider calls from exceeding configured concurrency and returns a retryable response when the system is saturated.

### 9.2 Webhook processing

Webhook endpoints are public because providers call them, but requests are authenticated cryptographically using the provider signature. The endpoint verifies the signature, persists a `WebhookLog` (audit and replay source), enqueues processing, and acknowledges quickly so provider timeouts do not trigger redelivery. Workers update the payment and execute purpose-specific effects, such as crediting a wallet or activating or renewing a subscription.

```mermaid
sequenceDiagram
    participant P as Provider
    participant A as Webhook API
    participant D as PostgreSQL
    participant Q as Celery
    participant W as Worker
    P->>A: Signed webhook
    A->>A: Verify signature
    A->>D: Persist WebhookLog
    A->>Q: Enqueue processing (after commit)
    A-->>P: Acknowledge
    Q->>W: Deliver job
    W->>D: Lock and update payment/domain state
    W->>D: Mark webhook processed
```

`WebhookLog` plays the same role as an outbox: the durable record of "work that must happen" outlives the queue message. A reconciliation task finds logs that were saved but not processed and re-enqueues them. Worker retries use exponential backoff with jitter. Logs whose retries are exhausted are marked permanently failed and excluded from reconciliation for manual review.

Processing is idempotent: payment status is checked under a row lock, and wallet credits use a unique reference.

### 9.3 Wallet mutation

Wallet balance changes are performed by `WalletService`. Mutations run inside database transactions and lock the wallet row with `select_for_update()` to serialize concurrent credits and deductions. Every successful mutation creates a uniquely referenced `WalletTransaction`.

Cached wallet balances are suitable for display only. Balance checks for a debit must use the locked database row.

### 9.4 Subscription lifecycle

Subscriptions can be purchased through a wallet or a direct provider payment. The service layer owns activation, renewal, cancellation, and plan-switching rules. Scheduled tasks dispatch expiry and auto-renewal work in batches by selecting IDs only, then fan out one task per subscription. Per-subscription tasks lock the row with `skip_locked` so workers never block each other.

```mermaid
stateDiagram-v2
    [*] --> Active: payment confirmed or wallet deducted
    Active --> Renewed: successful renewal
    Renewed --> Active: new service period
    Active --> Cancelled: user cancellation
    Active --> Expired: service period ends
    Cancelled --> Expired: service period ends
```

Auto-renewal (`AutoRenewalProcessor`) charges a stored provider token using the same phased, resumable structure as payment initiation. If a previous attempt already produced a successful renewal payment whose subscription update failed, the processor completes the renewal from that payment rather than charging again. Renewal creates a new `Subscription` row and marks the old one `RENEWED`, preserving history.

### 9.5 Reliable notifications

Applies the transactional outbox from section 3.2.

Business operations stage notification work in the `Outbox` inside the same database transaction as the domain change. A scheduled drainer claims pending rows, sends their IDs to the notification queue, and marks them drained. Notification workers render a template, use the configured email adapter, create notification records as applicable, and update the outbox state.

```mermaid
flowchart LR
    Tx[Domain transaction] -->|insert in same tx| Outbox[(Outbox: PENDING)]
    Drainer[Scheduled drainer] -->|claim batch, SKIP LOCKED| Outbox
    Drainer -->|mark DRAINED| Outbox
    Drainer --> Queue[Notification queue]
    Queue --> Worker[Notification worker]
    Worker --> Provider[Console or Brevo]
    Worker -->|SENT or FAILED| Outbox
    Recovery[Stale-entry recovery] --> Outbox
```

This is an at-least-once pipeline. Consumers and external effects must be idempotent. See section 3.2 for the open items on duplicate sends and stale `DRAINED` rows.

## 10. Caching and queues

Redis is shared by Django caching, the Celery broker, and the Celery result backend. The implementation caches wallet and subscription reads and invalidates relevant keys from model signals. Plan-list cache keys vary by currency and are invalidated when plans change.

Celery routes work to purpose-specific queues, including webhooks, notifications, and subscription auto-renewals. Workers acknowledge tasks late and reject work when a worker is lost, favoring redelivery over silent loss. Celery Beat schedules webhook reconciliation, outbox draining and recovery, subscription expiry dispatch, and auto-renewal dispatch.

Redis is not the source of truth for any durable obligation. Anything that must not be lost (payments, webhook events, notification jobs) is recorded in PostgreSQL first and re-driven by a reconciliation or recovery job if the queue loses it.

## 11. Security and compliance boundaries

- Authentication uses short-lived JWT access tokens with refresh tokens; logout blacklists refresh tokens.
- Password handling is delegated to Django's authentication framework.
- Google OAuth is handled through django-allauth and dj-rest-auth.
- API authorization defaults to authenticated access and applies role and ownership permissions to domain resources.
- Webhook handlers verify Paystack or Stripe signatures before trusting a payload.
- Raw card numbers and CVVs must never enter BillFlow. Only provider-issued tokens, last four digits, brand, expiry display fields, and fingerprints/signatures are stored.
- Secrets and provider credentials are supplied through environment variables and must not be committed.
- Financial mutations use atomic database transactions and row locks.
- Idempotency protects client retries; immutable wallet transactions and webhook logs provide audit evidence.

Production deployments should additionally enforce TLS at the ingress, restrictive CORS and trusted-host configuration, secret rotation, encrypted backups, least-privilege database credentials, and retention rules for webhook payloads and personal data.

## 12. Failure handling and consistency

BillFlow provides strong consistency for changes contained in one PostgreSQL transaction. Calls to payment and email providers cannot participate in that transaction, so the system uses resumable, idempotent processing (section 3.1) and the outbox pattern (section 3.2) to achieve eventual consistency across boundaries.

| Failure                               | Mechanism                                                                      |
| ------------------------------------- | ------------------------------------------------------------------------------ |
| Client retries payment initiation     | Stored idempotency key and replayed response.                                  |
| Concurrent identical requests         | Unique constraint on the key, `select_for_update()`, and `locked_at` check.    |
| Concurrent wallet mutation            | Row-level lock and atomic transaction.                                         |
| API process stops after provider call | Recovery points let a retry resume.                                            |
| Webhook delivered more than once      | Payment status check under lock and unique wallet transaction reference.       |
| Webhook worker fails transiently      | Celery retry with backoff and jitter.                                          |
| Webhook stored but not completed      | Reconciliation scans unprocessed logs.                                         |
| Webhook retries exhausted             | Log marked permanently failed for manual review; excluded from reconciliation. |
| Notification queue hand-off fails     | Outbox row remains `PENDING` and is drained again.                             |
| Task lost after drain                 | Stale-entry recovery (extended to `DRAINED` rows; see 3.2).                    |
| Notification worker exhausts retries  | Outbox records failed state and error details.                                 |
| Worker dies mid-renewal               | Stale lock takeover and resume from recovery point.                            |

## 13. Observability and operations

Operational evidence is available from structured application logs, Django Admin, and the `Payment`, `IdempotencyKey`, `WebhookLog`, `WalletTransaction`, `Notification`, and `Outbox` records. Swagger and ReDoc expose the live HTTP contract.

Recommended production signals:

- request rate, latency, and error rate by endpoint;
- payment success/failure counts by provider and purpose;
- idempotency keys stuck in a non-final recovery point beyond the stale threshold;
- webhook signature failures, processing latency, retries, and permanently failed logs;
- Celery queue depth, task latency, retry count, and worker availability;
- outbox rows by status and age (pending, drained, failed);
- wallet reconciliation discrepancies;
- subscription renewal and expiry outcomes;
- PostgreSQL connection saturation, locks, storage, and slow queries;
- Redis availability, memory usage, and eviction rate.

Alerts should focus on user-impacting symptoms and unrecoverable backlogs rather than individual transient retries.

## 14. Deployment and change management

BillFlow is a portfolio project and is expected to run as a small demonstration deployment rather than a consumer-facing production service. The Docker Compose topology is sufficient for local development and can also guide a minimal hosted setup. High availability, zero-downtime releases, autoscaling, and a full observability platform are outside the current scope.

For a demo deployment:

1. Use non-secret configuration in the repository and supply real credentials through the hosting environment.
2. Disable Django debug mode and configure the allowed host.
3. Run database migrations and collect static assets when deploying a new version.
4. Configure payment providers in test or sandbox mode, including their webhook URLs and signing secrets.
5. Run the web process and, when asynchronous demonstrations are needed, one Celery worker and one scheduler.

## 15. Known boundaries and evolution

Not present as implemented Django apps in the current tree:

- a `rates` app for exchange-rate retrieval;
- a `websockets` app and payment-status consumers;
- a configured Channels layer for real-time delivery.

Treat them as possible future architecture, not current runtime behavior.

Planned or recommended hardening:

- separate Redis instances for cache (no persistence) and broker (AOF + RDB), since persistence is configured per instance;
- reconciliation job that verifies stuck `pending` payments against provider verify endpoints;
- outbox retention and archival policy;
- database-backed financial reconciliation, provider-specific webhook deduplication guarantees, metrics and tracing, data-retention policy, disaster-recovery objectives, and automated architecture tests for domain dependency rules.

## 16. Architectural decision summary

| Decision                                                            | Rationale                                                                         | Trade-off                                                                      |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Modular monolith                                                    | Simple deployment and atomic cross-domain transactions while the product evolves. | Domain coupling must be controlled inside one codebase.                        |
| PostgreSQL as source of truth                                       | Transactions, constraints, and row locks suit financial state.                    | Scaling writes requires careful schema and query design.                       |
| Client-supplied idempotency keys with recovery points (Brandur)     | Safe retries after any partial failure; no double charges.                        | Requires durable intermediate state and careful phase design.                  |
| Foreign calls outside transactions                                  | Avoids holding locks across network calls.                                        | Needs reconciliation for the gap between provider and local state.             |
| Transactional outbox, polling publisher (microservices.io, Brandur) | No lost or phantom jobs between commit and enqueue.                               | At-least-once delivery; adds drainer, recovery, and status management.         |
| Outbox rows retained with status                                    | Audit trail for support and debugging.                                            | Needs retention policy and stale-state recovery for every intermediate status. |
| Redis and Celery for background work                                | Mature asynchronous execution and scheduling in the Django ecosystem.             | Delivery is at least once, so task idempotency is required.                    |
| Payment-provider adapters                                           | Keeps domain orchestration independent of Paystack and Stripe APIs.               | Provider differences still require explicit normalization.                     |
| Stored provider tokens only                                         | Supports recurring payments without storing raw card data.                        | Availability and behavior depend on external providers.                        |

## 17. Repository map

```text
billflow/
|-- billflow/               # Project configuration and runtime entry points
|-- apps/
|   |-- authentication/     # Identity API flows
|   |-- users/              # User domain
|   |-- wallets/            # Wallet domain and ledger
|   |-- payments/           # Payments, providers, webhooks, idempotency
|   |-- subscriptions/      # Plans and subscription lifecycle
|   |-- notifications/      # Preferences, templates, and delivery
|   `-- infra/              # Transactional outbox
|-- api_response/           # Shared API response contract
|-- utils/                  # Cross-cutting helpers
|-- docker-compose.yml      # Local runtime topology
|-- Dockerfile              # Shared application image
`-- manage.py               # Django management entry point
```

## 18. Maintenance rule

Update this document in the same pull request when a change introduces a new runtime service, external dependency, domain boundary, critical data flow, persistence technology, queue, authentication mechanism, or material consistency or security decision.

## 19. References

- Brandur Leach, [Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys)
- Brandur Leach, [Transactionally Staged Job Drains in Postgres](https://brandur.org/job-drain)
- Chris Richardson, [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- Stripe, [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)
- AWS Architecture Blog, [Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- Django, [Database transactions](https://docs.djangoproject.com/en/5.2/topics/db/transactions/) and [`select_for_update`](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#select-for-update)
- Celery, [Tasks: retrying and acknowledgement](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
