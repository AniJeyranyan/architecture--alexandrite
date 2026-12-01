# Planning: Analysis, Problem Identification and Solution Search

## 1. Context in brief

| Area | Current state |
| --- | --- |
| Applications | Online store (Vue + Spring Boot), CRM (Vue + Spring Boot), MES (React + C#) |
| Integration | CRM ⇄ MES through RabbitMQ (built by Alexandrite's own team); Shop API and CRM API share one database (Shop DB) |
| Price calculation | Done inside MES API; 2–3 min on average, up to 30 min for complex models |
| B2B | Partners call the MES API directly; the order is created in the CRM from a MES message in the queue |
| Infrastructure | One VM per application, one managed PostgreSQL instance per database (reads and writes on the same node), no horizontal scaling |
| Delivery | Auto-deploy to dev after unit tests; manual deploy to release and prod; E2E tests are manual; release delays used to be up to a month and keep growing |
| Load | +100 orders every month (linear growth), plus a spike after the B2B API was opened |
| Production | Has spare capacity (can handle 2× the current volume), so it is **not** the bottleneck |

The key observation is that production can handle the load, yet orders are late or lost. **The problem lies in how orders move between systems (Shop → CRM → MES → CRM), not in manufacturing.**

---

## 2. Problems: existing and potential

### 2.1 Order flow and integration

| # | Problem | Type | Evidence / reasoning |
| --- | --- | --- | --- |
| P1 | **Orders get lost or stuck between systems.** The order lifecycle crosses three systems, with at least five hand-offs between them (`SUBMITTED` → `PRICE_CALCULATED` → `MANUFACTURING_APPROVED` → `MANUFACTURING_STARTED` → … → `CLOSED`). If any message is lost, the order silently stops moving. | Existing | Customers wait months instead of three weeks while production has spare capacity. Partners report every day that orders never arrived. |
| P2 | **No delivery guarantees in the RabbitMQ integration.** The integration was built in-house with no stated guarantees, so we have to assume none of the following: durable queues and persistent messages, publisher confirms, manual acks, retries, a dead-letter queue (DLQ), idempotent consumers. A consumer crash, a broker restart or a failed DB write can each lose a message. | Existing (likely root cause) | Complaints grew together with the message volume after the API launch, which is what message loss would look like. |
| P3 | **Database writes and message publishing are not atomic.** A service updates its database and then publishes to RabbitMQ in two separate steps. If it crashes between the two, the status changes in one system but the other system never learns about it. | Existing (likely) | This is the classic dual-write problem. There is no transactional outbox in the design. |
| P4 | **B2B orders exist in the CRM only if one specific message arrives.** For partners, the order is created in the CRM only from a MES → CRM message. If that message is lost, the order does not exist in the CRM at all, so it is never approved (`MANUFACTURING_APPROVED`) and never produced. | Existing | Partner complaints started immediately after the API launch and grow every day. |
| P5 | **Hidden coupling through the shared Shop DB.** CRM API and Shop API read and write the same database, and the store is not connected to the message bus. Changing the schema on one side breaks the other, and there are no events for status changes made by the store. | Existing / potential | The C4 diagram shows no CRM database and no Shop API → queue link. |
| P6 | **No clear owner and no single source of truth for order status.** Status lives in Shop DB, in MES DB and in RabbitMQ messages in flight, and nothing reconciles them. Sellers, operators and customers can see different statuses for the same order. | Existing | Sellers cannot answer the question "where is my order?" |
| P7 | **Manual approval in the CRM is a human bottleneck.** Every order waits in `PRICE_CALCULATED` until a seller approves it. Nothing tells sellers that orders are waiting and there is no timeout. With +100 orders per month plus B2B, the approval backlog grows. | Potential | `MANUFACTURING_APPROVED` is set in the CRM, which is operated by people. |
| P8 | **No error statuses or timeouts in the status model.** There is no `PRICE_CALCULATION_FAILED`, no "stuck" state and no SLA per status. A failed calculation or a lost message leaves the order in its last good status forever. `CLOSED` depends on a message from the shipping company; if that message never arrives, the order stays open and clutters the active lists. | Existing | The status list has only "happy path" statuses. |

### 2.2 Price calculation and the B2B API

| # | Problem | Type | Evidence / reasoning |
| --- | --- | --- | --- |
| P9 | **Price calculation is heavy and runs inside the same MES API process that serves operators and partners.** It takes 2–3 minutes on average and up to 30 minutes, on a single instance. CPU, memory, threads and DB connections are shared with the operator dashboard. | Existing | Operators complain that the MES home page is slow, and the problem got worse after the API launch. |
| P10 | **Calculation capacity is fixed and easily blocked.** It cannot grow beyond what one VM can do. For scale: one calculation slot at about 2.5 minutes per model handles only about 24 models per hour, and a single 30-minute model occupies a slot for as long as about 12 average models. Every partner price request costs a calculation, even when it never becomes an order, so calculation demand grows faster than the order count. During peaks the backlog piles up, and every order behind it waits. | Existing / potential | Load grows linearly, and B2B added a step increase on top. |
| P11 | **The partner API is probably synchronous for a long operation.** A 2–30 minute call cannot finish within normal HTTP, proxy or load balancer timeouts. Partners get timeouts and retry, which creates duplicate calculations, duplicate orders and even more load, and the original result is lost. | Existing (likely) | Partners say they "did not receive" their orders. |
| P12 | **No idempotency.** Partner requests have no idempotency key and queue consumers have no deduplication, so retries create duplicates. | Potential | Follows from P11 and P2. |
| P13 | **No rate limiting, quotas or prioritization.** One large partner can saturate the calculation capacity and push B2C orders back, and nothing in the API protects the system. | Existing (likely) | The company was "flooded with orders" right after the launch. |
| P14 | **Partners get no feedback.** They have no status endpoint and no webhook, so they cannot see where their order is, and every question becomes a complaint. | Existing | Daily complaints from partner representatives. |

### 2.3 MES dashboard performance

| # | Problem | Type | Evidence / reasoning |
| --- | --- | --- | --- |
| P15 | **The dashboard query does not scale.** The orders table grows forever (+100/month and more), nothing suggests that closed orders are archived, and `OFFSET`/`LIMIT` pagination plus `COUNT(*)` per status get slower as the table grows. There are likely no composite indexes on `(status, created_at)`. | Existing | The status filter and pagination did not help, which points to the database rather than the UI. |
| P16 | **Reads and writes compete on one database node.** The dashboard reads, the calculation writes and the status updates all hit a single PostgreSQL instance. | Existing | There is one read/write instance per database. |
| P17 | **Operators poll the dashboard aggressively.** Their pay depends on grabbing the newest orders first, so they refresh constantly, and every refresh runs the heavy query. Load grows with the number of operators, not with the number of orders. | Existing (likely) | "Whoever takes the order gets paid." |
| P18 | **Race condition when taking an order.** Two operators can take the same order at the same time. Without optimistic locking or an atomic `UPDATE … WHERE status = 'MANUFACTURING_APPROVED'`, both see success. This causes pay disputes and possibly duplicated work. | Potential | The business rule makes concurrency on new orders very likely. |

### 2.4 Infrastructure and reliability

| # | Problem | Type | Evidence / reasoning |
| --- | --- | --- | --- |
| P19 | **Single points of failure everywhere.** Each application runs on one VM, each database on one instance, and RabbitMQ is shown as a single node. Any failure stops the whole order flow, and in-flight messages may be lost. | Existing | Infrastructure description. |
| P20 | **No horizontal scaling.** The system cannot react to load growth. Vertical scaling of a single VM has a hard ceiling. | Existing / potential | One instance per application. |
| P21 | **No observability.** There are no metrics, centralized logs, tracing, business dashboards ("orders per status", "time in status") or alerts. Problems are discovered by customers, not by engineers. | Existing (likely) | Complaints are the only signal that something is wrong. |
| P22 | **Large 3D files go through the application backends.** Shop API receives the file and puts it into S3. Large uploads hold backend threads and memory. | Potential | "receives user generated or uploaded 3d file" on the C4 diagram. |

### 2.5 Delivery process and team

| # | Problem | Type | Evidence / reasoning |
| --- | --- | --- | --- |
| P23 | **Releases take a month or longer.** E2E testing is manual and done by one QA engineer, and high/highest bugs block the whole release. Fixes for the problems above reach production slowly. | Existing | Delays are growing. |
| P24 | **No integration or contract tests for the CRM ⇄ MES messages.** Only unit tests run in CI. A changed message format can break the order flow silently. | Existing (likely) | CI runs unit tests only. |
| P25 | **Manual deploys to release and prod** without a standard pipeline, rollback or canary. | Existing | CI/CD description. |
| P26 | **No load or performance testing.** Capacity limits (calculation throughput, dashboard queries) are found in production by customers and operators. | Potential | Only manual E2E tests are run before release. |
| P27 | **Bus factor of one on MES.** MES is the most critical and most loaded component. It is a purchased C# codebase maintained by one C# developer. The team lead is a former C# developer, but leading the team is their main job. Only one frontend engineer partly knows React. | Existing | Team composition. |
| P28 | **One DevOps engineer** for three applications, three environments, a migration to HA and the whole CI/CD pipeline. | Potential | Team composition. |

---

## 3. Initiatives

Each initiative lists the problems it addresses.

### I1. Reliable order flow: guaranteed delivery and end-to-end tracking (P1, P2, P3, P4, P6, P7, P8, P12)

*Guaranteed delivery:*
- Durable exchanges and queues, persistent messages, publisher confirms.
- Manual acknowledgements after a successful DB commit; retry with exponential backoff; a dead-letter queue (DLQ) with alerting and a replay tool.
- **Transactional outbox** in CRM API and MES API: write the status change and the event in one DB transaction, and have a relay publish the event to RabbitMQ.
- **Idempotent consumers:** a deduplication table keyed by `messageId` / `orderId + status`.
- Versioned message contracts (JSON Schema) with an `orderId` correlation ID in every message.

*Tracking:*
- An order status history table with a timestamp for every transition.
- A scheduled reconciliation job that compares statuses in Shop DB and MES DB and detects orders that are missing or have diverged.
- **An SLA per status** (for example: `SUBMITTED` → `PRICE_CALCULATED` within 1 hour, `PRICE_CALCULATED` → `MANUFACTURING_APPROVED` within 1 business day) with alerts to the product manager and sellers. This also makes the approval backlog in the CRM visible.
- Add error and technical statuses to the model (`PRICE_CALCULATION_FAILED`, and so on).
- **A one-time audit now:** find every order currently stuck and push it through manually. This is a quick win that directly returns money and customers.

### I2. Asynchronous, scalable price calculation (P9, P10, P11, P12, P13)
- Extract the price calculation from MES API into a separate **Price Calculation Worker** service. Reuse the existing C# calculation code; the company owns the MES source code.
- Calculation jobs go to a dedicated RabbitMQ queue. Workers scale horizontally (an instance group, later Kubernetes, with autoscaling by queue length).
- **Priority and fairness:** separate queues for B2C and B2B, a dedicated lane for "heavy" models (estimated by polygon count), and per-partner limits on queued jobs.
- The result is published as a `PriceCalculated` event, and MES and CRM consume it.
- **The partner contract becomes asynchronous:** `POST /orders` returns `202 Accepted` with an `orderId` immediately, accepts an `Idempotency-Key` header, and `GET /orders/{id}` returns the current status. No partner call waits 2–30 minutes anymore.
- Store the hash of each 3D model so identical models are not recalculated (a cache by model hash).

### I3. MES dashboard quick fixes and atomic order assignment (P15, P18)
- A composite index on `(status, created_at DESC)`.
- Keyset (cursor) pagination instead of `OFFSET`, with the newest orders first by default.
- Cached or approximate counters per status instead of `COUNT(*)` on every request.
- Archive or partition orders in `CLOSED` and `SHIPPED`; the dashboard needs only active orders.
- **Atomic order assignment:** `UPDATE orders SET operator_id = :op, status = 'MANUFACTURING_STARTED' WHERE id = :id AND status = 'MANUFACTURING_APPROVED'` (or optimistic locking with a version column), with a clear "already taken" response.

### I4. Partner API gateway and feedback (P4, P7, P13, P14)
- An **API Gateway** in front of the public API with rate limiting, per-partner quotas and versioning (`/v1`).
- **Webhooks** that notify partners on every status change.
- Create the B2B order in the CRM as soon as MES accepts the partner request (an `OrderCreated` event through the outbox), so the order is visible to sellers from the first second.
- Auto-approval rules for trusted partners, to remove the manual approval step for B2B orders.

### I5. MES dashboard scale-out and real-time updates (P16, P17)
- Serve dashboard reads from a **read replica** or a dedicated read model (CQRS-lite).
- **Push new orders** to operators over WebSocket/SSE instead of polling, which removes the "refresh storm" and lets every operator see a new order at the same moment.

### I6. Observability (P21, and the enabler for all other initiatives)
- Metrics (Prometheus/Grafana or Yandex Monitoring), centralized logs (OpenSearch/ELK), distributed tracing (OpenTelemetry) with `orderId` as the correlation ID.
- Business dashboards: orders per status, time in status, calculation queue length and wait time, DLQ size, partner API error rates.
- Alerts on SLA breaches, DLQ growth, queue lag, and errors and latency per service.

### I7. Stop integrating through a shared database; event-driven order flow (P5, P6)
- Shop API publishes order events (`OrderSubmitted`, `FileUploaded`) to the bus through an outbox.
- Give CRM its own database (or schema) and stop sharing tables with the store.
- Define a single owner for each part of the order state; for example, CRM is the system of record for the customer order and MES is the system of record for production.

### I8. High availability and horizontal scaling of infrastructure (P19, P20)
- At least 2 instances of each API behind a load balancer; stateless services.
- Managed PostgreSQL clusters with a replica and automatic failover.
- A 3-node RabbitMQ cluster with quorum queues.
- Containerization and a move to Yandex Managed Service for Kubernetes (instance groups with autoscaling as an intermediate step).
- Infrastructure as code (Terraform).

### I9. Faster, safer delivery: test automation and CI/CD (P23, P24, P25, P26)
- **Contract tests** for the RabbitMQ messages and the public API (for example, Pact or schema validation in CI).
- Integration tests with Testcontainers (PostgreSQL, RabbitMQ).
- Automate the critical E2E scenarios (Playwright). The QA engineer already wants to do this and has prototypes.
- Load tests (k6) for the calculation queue and the dashboard before each release.
- Automatic deploy to release after the automated tests pass; one-click deploy to prod with rollback; blue/green or canary releases later.
- Replace "the whole release waits for every high bug" with feature flags and smaller, more frequent releases.

### I10. Direct upload of 3D files to S3 (P22)
- Pre-signed URLs: the browser uploads straight to S3, and the backend receives only the object key.

### I11. Team and hiring (P27, P28)
- **Hire a second C# backend developer.** MES and the new calculation service are the most critical components, and the bus factor today is one.
- **Hire a second DevOps/SRE engineer.** HA, Kubernetes, observability and CI/CD are too much for one person, and production reliability needs on-call rotation.
- **Grow the current QA engineer into QA automation** and hire one more manual or automation QA engineer. That keeps release testing going while the automation is being built.
- Share React knowledge across the frontend team (the MES dashboard work in I3 and I5).

---

## 4. Prioritization

### 4.1 Approach

Each initiative is scored by:

1. **Business impact:** does it stop the loss of orders, contracts and money right now?
2. **Root cause vs. symptom:** fixing the cause first prevents rework.
3. **Effort and risk:** what this team (2 frontend, 2 Java and 1 C# developers, 1 QA, 1 DevOps) can deliver in six months.
4. **Dependencies:** what other initiatives need first.

The main business pain is **lost and late orders, which cost large contracts**. Everything that restores the order flow and makes it visible comes first. Next comes the calculation bottleneck, which limits throughput and slows down MES. Cheap fixes with high impact are pulled forward. Long-term structural changes come after the flow is stable.

### 4.2 Ordered list

| Priority | Initiative | Impact | Effort | Why here |
| --- | --- | --- | --- | --- |
| 1 | **I1** Reliable order flow: guaranteed delivery and tracking | Critical | M | Most likely root cause of lost orders, for both B2C and B2B. The audit recovers the orders stuck today, and the tracking turns silent losses into alerts. Without it, every other improvement still loses orders. |
| 2 | **I2** Asynchronous scalable price calculation | Critical | L | The calculation is the throughput bottleneck and the reason partner calls time out. It also slows down the operator dashboard. Without it the system cannot follow the growth. |
| 3 | **I3** MES dashboard quick fixes and atomic assignment | High | S | Days of work for a large, visible improvement for operators, whose pay depends on this page. The best impact-to-effort ratio on the list. |
| 4 | **I6** Observability | High | M | The enabler for everything else: without metrics we cannot prove SLAs or find the next bottleneck. Its order-flow part is already covered by I1. |
| 5 | **I4** Partner API gateway and feedback | High | M | Rate limits protect B2C from large partners; webhooks stop the "where is my order" complaints. It builds on the asynchronous contract from I2. |
| 6 | **I9** Test automation and CI/CD | High | M–L | Needed so the fixes above reach production quickly and safely. Runs in parallel: the QA engineer works on it, not the backend developers. |
| 7 | **I8** HA and horizontal scaling | Medium–High | L | Removes the single points of failure. The RabbitMQ cluster and the calculation workers come first, the rest follows. |
| 8 | **I5** Dashboard scale-out and real-time updates | Medium | M | After I2 and I3 most of the slowness is gone. The read replica and push updates handle further growth and make order distribution fair. |
| 9 | **I11** Hiring | Medium–High | — | Starts immediately because hiring takes 1–3 months, but delivers value only in the second half of the period. |
| 10 | **I7** Stop sharing the database; event-driven order flow | Medium | L | The right long-term structure, but risky to do while the flow is unstable. The outbox from I1 prepares it. |
| 11 | **I10** Direct S3 upload | Low | S | A nice optimization; not related to the current incidents. |

---

## 5. Target architecture in six months

The target assumes priorities 1–8 are delivered and the hires from I11 join during the period.

```
   Customer          Seller            Operator              API user (B2B partner)
      │                 │                  │                           │
      ▼                 ▼                  ▼                           ▼
 Internet Shop         CRM            MES (React)          API Gateway (rate limits,
    (Vue)             (Vue)          ▲ WebSocket/SSE:       quotas, /v1, webhooks out)
      │                 │            │ new orders pushed               │
      ▼                 ▼            │                                 │
  Shop API ×2       CRM API ×2      MES API ×2  ◄──────────────────────┘
      │                 │  ▲ outbox  │  ▲ outbox   partner API: 202 Accepted + status
      ▼                 ▼  │         ▼  │
 Shop DB (shared with  ┌─────────────────────────────────────────────────────────────┐
 CRM API; + replica)   │ RabbitMQ cluster: 3 nodes, quorum queues, retries, DLQ      │
                       │ order events (versioned, orderId) │ calc: b2c / b2b / heavy │
                       └───────────────────────────────────┴──────────────┬──────────┘
                                                                          ▼
                                                      Price Calculation Workers ×N (C#)
                                                      autoscaled by queue length,
                                                      cache by 3D model hash

 MES DB          — PostgreSQL primary + read replica for the dashboard; active orders only
 3D files        — S3
 Order tracking  — status history, reconciliation, SLA alerts for stuck orders
 Observability   — metrics, logs, traces by orderId, business dashboards, alerting
 CI/CD           — contract + integration + automated E2E + load tests; auto-deploy to release; one-click prod
```

Key properties of the target state:

1. **No order can disappear silently.** Every status change is written together with its event (outbox), delivered at least once, processed idempotently, and tracked against an SLA. Stuck orders raise an alert within hours, not complaints months later.
2. **Price calculation is decoupled and elastic.** It runs in separate workers, outside the MES API that operators use, and capacity grows by adding workers. B2C and B2B have separate lanes, so one partner cannot block everyone.
3. **Partners get an asynchronous, protected API** with immediate acknowledgement, status lookups, webhooks, idempotency and rate limits. Their orders exist in the CRM from the moment they are accepted.
4. **The MES dashboard is fast and fair.** It queries only active orders through proper indexes and keyset pagination on a read replica. New orders are pushed to operators in real time, and assignment is atomic.
5. **No single points of failure on the critical path:** at least 2 instances per API, clustered databases and RabbitMQ.
6. **Releases every sprint** instead of every month or more, thanks to contract, integration and automated E2E tests and automated deploys.

Deliberately **not** in the six-month target: a full move of every service to Kubernetes, and splitting the shared Shop/CRM database (I7). Both are valuable, but they are risky for a team of this size while the order flow is being stabilized. They are planned for the next period, and the outbox and versioned event contracts introduced now prepare for them.

---

## 6. If only three initiatives fit in the next six months

The choice is the top three of the priority list: **I1, I2 and I3**. Two of them are larger changes and one is a small local task.

### 1. I1 — Reliable order flow: guaranteed delivery and end-to-end tracking

**Why:** it attacks the most expensive problem, orders that silently disappear between the store, the CRM and the MES. This is what loses large contracts and drives both B2C and B2B complaints. Production has spare capacity, so every recovered order is revenue that is already there. The one-time audit gives results in the first weeks, and the tracking turns invisible failures into alerts, so we stop learning about problems from customers. All later work builds on reliable messaging; without it, a faster calculation would simply lose orders faster.

### 2. I2 — Asynchronous, scalable price calculation

**Why:** the 2–30 minute calculation is by far the slowest step in the flow and the throughput bottleneck. Load grows by +100 orders every month and B2B added a step increase on top. Running it inside MES API also degrades the operator dashboard. Moving it out:
- raises throughput linearly with the number of workers;
- removes the long synchronous partner calls that time out, cause retries and create duplicate or lost orders;
- protects B2C customers from being blocked by a single large partner;
- relieves the MES API and its database, which fixes a large part of the dashboard slowness without extra work.

It reuses the existing C# calculation code, so the risk is mainly in the infrastructure, not in the business logic.

### 3. I3 — MES dashboard quick fixes and atomic order assignment

**Why:** this is a small, local change. A few days of work by the C# developer and the frontend engineer who partly knows React deliver a large, visible improvement to the people who actually make the product. Operator pay depends on seeing new orders first, so a slow page means unfair pay and slower intake. Atomic assignment removes the risk of double assignment and pay disputes. Choosing a cheap, low-risk task as the third item keeps the C# developer focused on I2, which is the hard one.

### Why not the others

- **Observability (I6)** is essential, but its most valuable part, order-flow tracking and stuck-order alerts, is already part of I1.
- **Partner API gateway (I4)**: the most urgent partner pain, calls that time out and orders that get lost, is solved by I1 and I2. Rate limits and webhooks make the API better but are not what loses contracts today.
- **Test automation and CI/CD (I9)** is important to stop month-long releases, but it does not fix lost orders by itself. It will progress in parallel through the QA engineer's own initiative, without taking capacity from the backend developers.
- **HA (I8)** reduces the risk of a full outage, but outages are not what customers are complaining about today.
- **Dashboard scale-out (I5)** matters only after I2 and I3 have removed the main causes of the slowness.
- **Removing the shared database (I7)** is a structural improvement with high risk and effort. It should come after the order flow is stable and observable.
- **Hiring (I11)** should start immediately regardless of the top three: a second C# developer and a second DevOps/SRE engineer directly increase the capacity to deliver I1 and I2.
