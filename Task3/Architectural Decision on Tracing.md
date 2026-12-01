# Architectural Decision on Tracing

| | |
| --- | --- |
| **Status** | Proposed |
| **Context** | Orders get stuck in an unclear state between the Online store, CRM and MES, and messages between CRM and MES can be lost. Nobody can say what happened to a specific order or where it is now. |
| **Decision** | Distributed tracing with **OpenTelemetry** in Shop API, CRM API and MES API. Trace context is passed through HTTP, RabbitMQ message headers and the shared Shop DB, and every order-related span carries `order.id`. Spans go to an **OpenTelemetry Collector** and are stored in **Grafana Tempo** on Yandex Object Storage. They are viewed in **Grafana**, the same tool as the monitoring in Task 2, behind corporate SSO. An **Order Flow Monitor** builds order-flow metrics and alerts from the trace data (Section 4.8). |
| **Related** | Task 1: P1–P8, P21; initiatives I1 (reliable order flow) and I6 (observability). Task 2: monitoring and alerting stack, severity levels. |

Diagrams (draw.io, open with [diagrams.net](https://app.diagrams.net); a PNG of each is next to it):

| # | Diagram | What it shows |
| --- | --- | --- |
| 1 | [Tracing coverage](diagrams/c4-tracing-1-coverage.drawio) ([PNG](diagrams/c4-tracing-1-coverage.png)) | Systems covered by tracing (orange) and the points where an order can break or get stuck (numbers 1–10) |
| 2 | [Proposed tracing solution](diagrams/c4-tracing-2-solution.drawio) ([PNG](diagrams/c4-tracing-2-solution.png)) | New components and relationships in **red** |
| 3 | [Order-flow monitoring and alerting](diagrams/c4-tracing-3-monitoring-alerting.drawio) ([PNG](diagrams/c4-tracing-3-monitoring-alerting.png)) | Diagram 2 plus the additional task: new components and relationships in **green** |

---

## 1. Analysis: where an order can break or get stuck

### 1.1 How an order moves through the system

From the C4 diagram and the order status model:

- **B2C order.** Customer → Internet Shop → Shop API, which writes `INITIATED`, `FILE_UPLOADED` and `SUBMITTED` to Shop DB and puts the 3D file in S3.
  - CRM API reads the order from the **shared Shop DB**. There is no event: on the diagram, Shop API has no link to RabbitMQ, so the hand-over can only go through the database. The exact pick-up mechanism (polling, or a seller opening the order) isn't described, so we assume it.
  - CRM API sends the order to MES through RabbitMQ (CRM API ⇄ RabbitMQ ⇄ MES API is the only path between the two). MES API reads the model from S3 and calculates the price (2–3 min on average, up to 30 min). It then writes `PRICE_CALCULATED` and publishes it back.
  - A seller approves the order in the CRM (`MANUFACTURING_APPROVED`), and the approval goes to MES through RabbitMQ.
  - An operator takes the order and moves it through `MANUFACTURING_STARTED` → `MANUFACTURING_COMPLETED` → `PACKAGING` → `SHIPPED`. Each change goes to CRM through RabbitMQ.
  - CRM sets `CLOSED` after a message from the shipping company, or manually.
- **B2B order.** A partner (API user) calls the **MES API directly** for a price calculation.
  - The order is created in the CRM **only** when the CRM API receives a message from MES through the queue.
  - After that it follows the same approval and manufacturing path.

The order crosses **three applications, two databases and one message broker**, with at least **five asynchronous hand-offs**. It lives for **weeks**: three weeks are promised, and some orders take months. Some steps wait for people: seller approval and operator actions.

### 1.2 Points where an order can break or get stuck

The numbers match the orange markers on [diagram 1](diagrams/c4-tracing-1-coverage.drawio).

| # | Point on the diagram | Status / step | What can go wrong | What tracing must show |
| --- | --- | --- | --- | --- |
| 1 | Internet Shop → Shop API → S3 / Shop DB | `INITIATED`, `FILE_UPLOADED`, `SUBMITTED` | A large 3D upload fails or times out; the S3 write succeeds but the DB write fails, or the other way round; "Place order" returns an error | The HTTP request, S3 `PutObject`, the DB update and their result and duration |
| 2 | Shop DB → CRM API (shared DB, no event) | `SUBMITTED` → order taken by CRM | CRM never picks the order up (polling bug, schema change in the shared table, filter mismatch); nothing records the hand-over | The `SUBMITTED` write in Shop API and the pick-up in CRM API, linked to each other; the time between them |
| 3 | CRM API ⇄ RabbitMQ | Order sent to MES; `PRICE_CALCULATED` and manufacturing statuses received | The DB is updated but the message is not published (dual write, P3); a publish fails without a publisher confirm; a consumer fails and the message is dropped or redelivered forever | Publish span (exchange, routing key, message ID, result) and consume span (ack/nack, retry count), both with `order.id` |
| 4 | RabbitMQ ⇄ MES API | Order received by MES; statuses sent back | The same as #3 on the MES side; the message format does not match (no contract tests, P24) | The same as #3; deserialisation and validation errors as span errors |
| 5 | MES API price calculation (reads S3) | `SUBMITTED` → `PRICE_CALCULATED` | The calculation crashes or hangs (up to 30 min); the 3D file is missing in S3; the result is not saved or not published; it waits for capacity behind other jobs | Calculation span with duration, wait time before start, polygon-count bucket, result; S3 `GetObject`; the result publish |
| 6 | MES API ⇄ MES DB | All MES statuses; operator assignment; dashboard | A status write fails; two operators take the same order (P18); slow dashboard queries hide new orders from operators | SQL spans (operation, table, rows affected, duration); assignment result ("already taken") |
| 7 | API user → MES API → RabbitMQ → CRM API | B2B request → order created in CRM | The partner call times out (2–30 min synchronous, P11); the partner retries and creates duplicates (P12); the MES → CRM "order created" message is lost, so the order **does not exist in the CRM at all** (P4) | The partner request (partner ID, idempotency key, result), the publish from MES, and the order creation in CRM API, all in one trace |
| 8 | Seller in CRM → CRM API → RabbitMQ | `PRICE_CALCULATED` → `MANUFACTURING_APPROVED` | Sellers don't see the order or approve it late (P7); the approval is saved but not published to MES | The approval request, DB write and publish; the waiting time comes from the link to the previous step |
| 9 | Shipping company / seller → CRM API | `SHIPPED` → `CLOSED` | The message from the shipping company never arrives, so the order stays open forever (P8) | The inbound message or manual close with `order.id` |
| 10 | Operator in MES → MES API → RabbitMQ | `MANUFACTURING_STARTED` … `SHIPPED` | A status is changed in MES but never reaches CRM and Shop, so customers and sellers see an old status (P6) | The operator action, MES DB write and publish, and the consume in CRM API |

### 1.3 Systems to cover

| System (container) | Cover? | How | Priority |
| --- | --- | --- | --- |
| **MES API** (C#) | Yes | OpenTelemetry .NET SDK: HTTP (operators and B2B partners), RabbitMQ publish/consume, PostgreSQL (MES DB), S3, and a manual span for the price calculation | 1. It sits on every hand-off and the B2B path, and its problems cost the most (P4, P9–P11) |
| **CRM API** (Spring Boot) | Yes | OpenTelemetry Java agent: HTTP, RabbitMQ, JDBC (Shop DB), S3; manual attributes for `order.id` and statuses | 1. The other side of every CRM ⇄ MES hand-off |
| **Shop API** (Spring Boot) | Yes | OpenTelemetry Java agent: HTTP, JDBC, S3; saves the trace context with the order | 2. Start of the B2C path |
| **RabbitMQ** | Yes, from the client side | The broker itself does not create spans. Context travels in AMQP message headers; publish and consume spans come from CRM API and MES API | 1 (as part of CRM API / MES API) |
| **Shop DB, MES DB** (PostgreSQL) | Yes, from the client side | JDBC / Npgsql spans in the services. The managed database itself is not instrumented | 1–2 |
| **3D files storage** (S3) | Yes, from the client side | AWS SDK spans in the services | 2 |
| **Internet Shop, CRM, MES** (frontends) | Not now | The trace starts at the backend. Browser tracing is a later phase (Section 5) | 3 |
| **External:** B2B partner systems, shipping company | No | Outside our control. We trace from the point where their call or message enters our system | — |

### 1.4 What this means for the design

1. **An order cannot be a single trace.** An order lives for weeks and waits for people. Trace backends, and the people reading them, work with traces of seconds to minutes; a 30-minute price calculation is already a long trace. So:
   - Every **step** of the order is its own trace: an HTTP request, a message hand-off or a calculation.
   - All steps of one order are tied together by the business key **`order.id`**, which every order-related span carries.
   - Each step adds **span links** to the previous step's trace.
   - "What happened to order X" is a search by `order.id`, and the results line up into an order timeline.
2. **Asynchronous hand-offs are where orders disappear.** Trace context must be carried **inside the message** (RabbitMQ headers) and **inside the shared database** (the Shop DB → CRM hand-off has no message at all). Otherwise every hand-off breaks the trace exactly where we need it.
3. **"Where is it now" needs the last step.** For a working order, the newest step trace shows its current position. For a broken one, it shows a step that never finished: a publish with no consume, or a status written but never published.

---

## 2. Data that goes into traces

Attribute names follow the OpenTelemetry semantic conventions where they exist. Business attributes use the `order.*`, `partner.*` and `calc.*` namespaces.

### 2.1 On every span

| Data | Example | Why |
| --- | --- | --- |
| `trace_id`, `span_id`, `parent_span_id`, span links | — | Build the call tree and link the steps of one order |
| Span name, kind (server, client, producer, consumer, internal) | `POST /orders/{id}/submit`, `order.events publish` | What happened, and on which side |
| Start time, end time, duration | — | Where time is spent and where the order waits |
| Status (OK / ERROR), exception type, sanitised message, stack trace | `TimeoutException` | Where and why it broke |
| `service.name`, `service.version`, `deployment.environment`, `host.name` | `mes-api`, `2.14.0`, `prod` | Which service, release and environment; catches "broke after the release" |

### 2.2 HTTP (Shop API, CRM API, MES API, B2B partner calls)

- `http.request.method`, `http.route` (a template, never the raw URL with IDs), `http.response.status_code`.
- Request and response body size: 3D uploads and partner payloads.
- `client.type`: `b2c-web`, `crm-web`, `mes-web`, `b2b-api`.
- For B2B calls: `partner.id`, `idempotency.key` (once Task 1 I4 adds it) and `partner.order_ref` (the partner's own order reference).

### 2.3 RabbitMQ (publish and consume)

- `messaging.system` = `rabbitmq`, `messaging.operation.type` (`send`, `receive`, `process`), `messaging.destination.name` (exchange), `messaging.rabbitmq.destination.routing_key` and the queue name.
- `messaging.message.id`: the key that pairs a publish with its consume (Section 4.8).
- `messaging.message.conversation_id` = `order.id`.
- Event type and contract version: `OrderSubmitted v1`, `PriceCalculated v2`.
- Outcome: publisher confirm received or not; ack / nack / reject on the consumer.
- Delivery details: the `redelivered` flag, retry count (from the `x-death` header), and whether the message went to the DLQ.
- Queue wait time: consume start minus publish time.

### 2.4 Databases (Shop DB, MES DB)

- `db.system` = `postgresql`, `db.operation` (`SELECT`, `UPDATE`, …), `db.collection.name` (table).
- `db.query.text` **sanitised**: placeholders only, no parameter values.
- Rows affected for status updates. `0` rows on an assignment means "already taken" (P18); `0` rows on a status update means the order was not in the expected status.
- Connection-pool wait time.

### 2.5 S3 (3D files)

- Operation (`PutObject`, `GetObject`), bucket, object size, result.
- An object key that contains only internal IDs. The original file name may contain personal data and is not recorded.

### 2.6 Business attributes of the order (the most important part)

| Attribute | Example | Why |
| --- | --- | --- |
| `order.id` | `A-104233` | The key used to find every step of an order. Set on every span that touches an order |
| `mes.order.id` | `77812` | MES's own ID, if it differs from the CRM/store ID, so the two can be matched |
| `order.source` | `b2c` / `b2b` | B2C and B2B follow different paths |
| `order.event` | `status_changed`, `message_published`, `message_consumed`, `calc_started`, `calc_finished`, `dlq_published`, `partner_request_accepted` | A bounded list of milestones. Used by the order-flow monitor (Section 4.8) |
| `order.status.from`, `order.status.to` | `PRICE_CALCULATED` → `MANUFACTURING_APPROVED` | Which transition happened, and where it stopped |
| `partner.id` | `partner-017` | Partners are a bounded set; answers "partner X says they didn't get the order" |
| `calc.model.size_bucket`, `calc.polygons_bucket` | `L`, `1M-5M` | Explains a long calculation without storing the model |
| `calc.queue_wait_ms`, `calc.result` | `95000`, `failed` | Whether the order waited for capacity or the calculation failed |
| `actor.type`, `actor.id` | `operator`, `op-031` (internal ID) | Who moved the order: a person, a partner or the system. Internal IDs only |

**Span events:** status transitions, retries, "already taken" on assignment, and publishing to the DLQ.

### 2.7 What must NOT go into traces

| Data | Why not |
| --- | --- |
| Customer names, emails, phone numbers, addresses, payment data | Personal data. It isn't needed to trace an order, and it would make the tracing system subject to personal-data law (152-FZ) |
| `Authorization` and `Cookie` headers, API keys, partner tokens, passwords | Secrets. Anyone who can read the traces could steal access |
| Request and response bodies, 3D model contents | Size, and intellectual property of customers and partners |
| SQL parameter values | Can contain personal data |
| Prices and contract terms of B2B partners | Commercially sensitive. Not needed to find where the order is |

These rules are enforced **twice**:
- In the code, through an allowlist of attributes.
- In the Collector, which deletes or masks known sensitive attributes and patterns such as emails and tokens (Section 4.4).

---

## 3. Motivation

### 3.1 Why we need tracing

- **Nobody can answer "where is my order?"** The order status lives in Shop DB, MES DB and in messages in flight (P6).
  - A sales manager who gets a complaint has to ask developers.
  - Developers dig through three databases and the logs of three services by hand, if those logs still exist.
- **Orders disappear between systems, and nothing records it.**
  - A lost RabbitMQ message or a missed publish after a DB write (P2, P3) leaves no trace anywhere. The order just stops moving.
  - For B2B, a lost message means the order never appears in the CRM (P4).
  - The company learns about it from customers months later, or from partners the next day. Several large contracts have already been lost.
- **Metrics (Task 2) tell us *that* something is wrong, not *which order* and *where*.**
  - Metrics are aggregated by design; Task 2 forbids order IDs as labels.
  - A trace is the per-order view: the exact service, hand-off, message and SQL statement where this order stopped, and how long each step took.
- **The improvements from Task 1 need proof.** The outbox, retries, DLQ, asynchronous calculation and partner API (I1, I2, I4) change how orders move. Tracing shows whether they work for real orders.

### 3.2 What tracing gives the company

| For whom | What they get |
| --- | --- |
| Sales managers, sellers | An answer to "where is order X?" in minutes, from the support team or a dashboard, instead of days. Customers and partners get a real answer, not "we'll check". |
| B2B partners and the business | Partner orders that never reached the CRM are found and fixed **before** the partner calls. Fewer lost contracts. |
| Developers, support | The exact place and cause of a failure for a specific order, so root-cause analysis takes hours instead of days and fixes target the real cause. |
| Product manager | Facts about where orders wait (calculation capacity, seller approval, operators) to prioritise work and hiring. |
| QA | In the release environment, an E2E test run shows the full path of a test order, so a failed scenario is pinned to a service quickly. |

### 3.3 Metrics the solution will affect

The current values are not measured today; that is part of the problem. A baseline is taken during the first month after rollout, and the targets are hypotheses to check against it.

| # | Metric | Type | Today (estimated) | Target after tracing (+ Section 4.8) | How it is measured |
| --- | --- | --- | --- | --- | --- |
| 1 | **Time to answer "where is order X?"** | Business | Hours to days (manual search in 3 systems) | Under 5 minutes | Time from the complaint ticket to the answer, in the support tracker |
| 2 | **Share of orders delivered on time** (within the promised 3 weeks) | Business | Unknown; complaints show it is falling | Up by fixing the causes found through tracing; stuck orders are found within hours | `SHIPPED` time minus `SUBMITTED` time, from order milestones in Order Flow DB (Section 4.8), later from the status history (Task 1 I1) |
| 3 | **Complaints about overdue or "not received" orders** (B2C + B2B, per week) | Business | Daily complaints from partners | Down, especially "partner order never arrived" | Complaint tickets by category |
| 4 | **MTTD: time to detect a stuck or lost order** | Technical | Weeks (found when the customer complains) | Under 1 hour for lost messages and broken hand-offs (Section 4.8) | Time from the failing step (span time) to the alert or ticket |
| 5 | **MTTR / time to find the root cause** of an order incident | Technical | Days | Under 1 hour to find the failing service and step | Incident tickets: opened → root cause found |

As a side effect, **lost or unprocessed messages per 1,000 orders** becomes measurable for the first time. It is expected to drop to zero once Task 1 I1 is delivered, and tracing is how we prove it.

---

## 4. Proposed solution

### 4.1 Overview

Diagram: **[Proposed tracing solution — C4 containers, new elements in red](diagrams/c4-tracing-2-solution.drawio)** ([PNG](diagrams/c4-tracing-2-solution.png)).

![Proposed tracing solution](diagrams/c4-tracing-2-solution.png)

| Component | New / changed | Technology | Role |
| --- | --- | --- | --- |
| Shop API, CRM API | **Changed** | OpenTelemetry Java agent + OpenTelemetry API for business attributes | Create spans, propagate context, add `order.id` |
| MES API | **Changed** | OpenTelemetry .NET SDK (instrumentation for ASP.NET Core, HttpClient, Npgsql, AWS SDK, RabbitMQ) | The same, plus a manual span for the price calculation |
| RabbitMQ messages | **Changed** (contract) | W3C Trace Context (`traceparent`, `tracestate`) + `x-order-id` in AMQP headers | Keeps the trace across the queue |
| Shop DB `orders` table | **Changed** (schema) | A new column `trace_context` | Keeps the trace across the shared-DB hand-off (point 2) |
| OpenTelemetry Collector | **New** | `otelcol-contrib` in gateway mode, on its own VM in the private network | Receives spans, removes sensitive data, samples, exports |
| Grafana Tempo | **New** | Tempo, single-binary mode on its own VM at the start | Stores traces; search by `order.id` with TraceQL |
| Traces bucket | **New** | Yandex Object Storage (S3-compatible), private, encrypted | Long-term trace storage; the cheapest option and nothing to operate |
| Grafana | **New on this diagram** (shared with Task 2) | Grafana with a Tempo data source | UI: search by `order.id`, order journey, service map |
| Corporate SSO | **New on this diagram** | Identity provider with OIDC | Login for Grafana (Section 6) |

**Why OpenTelemetry.** It is the vendor-neutral standard, and one SDK covers Java and C#.
- The Java agent instruments Spring MVC, JDBC, the RabbitMQ client and the AWS SDK **without code changes**.
- The Collector lets us change the storage later without touching the services.
- It also fits the Task 2 plan: Micrometer and OpenTelemetry metrics, and logs with trace IDs.

**Why Tempo and not Jaeger.**
- Tempo needs only object storage. Jaeger in production needs Elasticsearch/OpenSearch or Cassandra, and the company has **one DevOps engineer**.
- Tempo plugs into the Grafana chosen in Task 2, so there is one UI for metrics, traces and logs.
- TraceQL can search by any span attribute: `{ span.order.id = "A-104233" }`.

Jaeger stays a valid fallback, because the services only speak OTLP.

### 4.2 Trace model for a long-lived order

```
order A-104233 (B2C)                                        time ─────────────────────────────►

 trace 1  Shop API: POST /orders/{id}/submit ── UPDATE orders (SUBMITTED, trace_context saved)
              ▲ link
 trace 2  CRM API: pick up SUBMITTED ── publish OrderSubmitted ──► MES API: consume ── INSERT ── enqueue calc
              ▲ link                     (traceparent in AMQP headers)
 trace 3  MES API: price calculation (S3 GetObject, 4 min) ── UPDATE ── publish PriceCalculated ──► CRM API: consume ── UPDATE (PRICE_CALCULATED)
              ▲ link
 trace 4  CRM API: POST /orders/{id}/approve (seller) ── UPDATE ── publish ──► MES API: consume ── UPDATE (MANUFACTURING_APPROVED)
              ▲ link
 trace 5…  MES API: operator actions (STARTED … SHIPPED) ── publish ──► CRM API: consume …
 trace N  CRM API: shipping message / manual close ── UPDATE (CLOSED)

 every order-related span: order.id = A-104233, order.event, order.status.from / to
```

Rules:

1. **One trace per step.** A step is everything caused by one trigger: a user request, a partner request, a calculation job or a scheduled job. Hand-offs through RabbitMQ stay **inside** the step's trace (parent-child through `traceparent`), so a lost message shows up as a trace that ends with a publish and no consume.
2. **Steps are linked.**
   - Each system stores the context of the last step for the order: `trace_context` in Shop DB, and the same column in MES DB.
   - A step started by a person or a timer, such as seller approval or operator actions, adds a **span link** to it.
   - In Grafana, every step can be opened from the previous one.
3. **`order.id` everywhere.**
   - Services set it on the server and consumer spans as soon as they know the order.
   - Producers put it in the `x-order-id` message header, next to `traceparent`, so consumers can set it before they parse the body.
   - For B2B, MES generates the order ID when it accepts the partner request, so the very first span already has it.
   - `order.id` goes only on spans that act on **one** order. List queries such as the MES dashboard don't get it; otherwise they would be kept at 100% by sampling (4.4) and flood the order search.
4. **The shared-DB hand-off (point 2).**
   - Shop API writes `trace_context` (the W3C `traceparent` string) in the **same transaction** as `SUBMITTED`.
   - When CRM API picks up the order, it starts a new step trace with a span link to that context.
   - After Task 1 I7 (events instead of the shared DB), this becomes a normal message hand-off.
5. **The price calculation** is one long internal span inside the MES step trace. It carries `calc.queue_wait_ms`, `calc.result` and the size buckets. Once Task 1 I2 moves the calculation to workers, the job message carries `traceparent` like any other message.

### 4.3 Instrumentation per service

| Service | What the team does | Who | Effort (estimate) |
| --- | --- | --- | --- |
| **CRM API, Shop API** | Add `-javaagent:opentelemetry-javaagent.jar` and `OTEL_*` environment variables (service name, environment, Collector endpoint, TLS). Check the RabbitMQ (Spring AMQP / amqp-client) and JDBC instrumentation. Add `order.id`, `order.event` and `order.status.*` through the OpenTelemetry API in the order services, the listeners and the status-update code. Add the `trace_context` column and the span link on pick-up. Add `x-order-id` to published messages. | 2 Java engineers | 1–1.5 sprints |
| **MES API** | Add the OpenTelemetry .NET SDK and instrumentation for ASP.NET Core, HttpClient, Npgsql and the AWS SDK. For RabbitMQ: use the client's built-in instrumentation if the MES uses RabbitMQ.Client 7 or newer; otherwise inject and extract `traceparent` in the message headers with the OpenTelemetry propagator API (a small wrapper around publish and consume). Add a manual span for the price calculation and the business attributes. Add the same `trace_context` column in MES DB. | C# developer, with the team lead as reviewer | 1.5–2 sprints (purchased code, Section 5) |
| **All services** | Write `trace_id` into every log line, for the Task 2 Phase 6 logs. Return `trace_id` in error responses, so a partner or a seller can quote it to support. | All | Part of the above |
| **Infrastructure** | Collector, Tempo and the bucket as code (Terraform); the Grafana data source; SSO and roles (Section 6); per-service ingest tokens | DevOps engineer | 1 sprint |
| **QA** | Add an E2E check in the release environment: create an order, then find its full journey in Grafana by `order.id`. | QA engineer | 0.5 sprint |

### 4.4 Collector pipeline

```
services ──OTLP/gRPC+TLS──► [receiver: otlp, auth: bearer token per service]
                               │
                               ├─ processors: memory_limiter → resource (env) → redaction / attributes
                               │              (delete Authorization, Cookie, emails, tokens; truncate long strings)
                               │
                               ├─► pipeline "traces/store":  tail_sampling → batch → otlp exporter → Tempo
                               │
                               ├─► pipeline "traces/orders": filter (spans with order.event) → otlphttp → Order Flow Monitor   (4.8)
                               │
                               └─► connectors spanmetrics + servicegraph → prometheusremotewrite → Metrics storage              (4.8)
```

**Sampling** is **tail-based**: the decision is made after the whole trace has arrived. Order traces are rare and valuable; browsing and dashboard polling are frequent and cheap to lose.

| Kept | Rate |
| --- | --- |
| Traces with any span carrying `order.id` (every step of every order) | **100%** |
| Traces with an error, or slower than the per-route threshold | **100%** |
| B2B partner traffic (`client.type = b2b-api`) | **100%** |
| Everything else: catalogue browsing, MES dashboard reads | **10%** (tunable) |
| Health checks, metrics scrapes | **0%** (dropped) |

Tail sampling holds a trace for a short `decision_wait` (about 30 s) before deciding. A step with a 30-minute calculation sends its last spans long after that, so a **decision cache** is enabled: late spans of an already-decided trace follow the first decision. Order spans are kept in any case, because they carry `order.id`.

Tail sampling needs every span of a trace on the same Collector. At the start there is one Collector VM per environment. When a second one is needed for availability (Task 1 I8), add a load-balancing layer that routes by trace ID.

### 4.5 Storage, retention and environments

| | prod | release | dev |
| --- | --- | --- | --- |
| Collector + Tempo | Own VMs | Shared non-prod VMs, separate Tempo tenant | Shared non-prod VMs, separate Tempo tenant |
| Retention | **90 days.** Covers the 3-week promise plus long-running complaints. History older than that comes from the order status history (Task 1 I1). | 14 days | 7 days |
| Sampling | As in 4.4 | 100% (QA needs every test order) | 100% |

**Storage size**, an assumption since the exact order volume isn't given:
- An order produces about 12 step traces of about 20 spans, at roughly 1.5 KB per span before compression.
- At 10,000 orders a month that is about 3.6 GB a month of order traces.
- Sampled general traffic adds a few more GB.

On object storage this costs little. The main cost of tracing is the team's time (Section 5), not storage.

### 4.6 How the team uses it: "where is order A-104233?"

1. The sales manager forwards the complaint. Support opens the **Order journey** dashboard in Grafana and enters the order ID.
2. The dashboard runs `{ span.order.id = "A-104233" && span.order.event != nil }` in Tempo. It shows every milestone in time order: service, status from/to, result and duration, each with a link to its trace.
3. The last milestone shows where the order is. For example: *"MES API published `PriceCalculated` 3 days ago, but CRM API has no `message_consumed` for that message ID."* The message was lost or is sitting in the DLQ. The span shows the exchange, routing key and message ID needed to find and replay it.
4. If the last step failed, the trace shows the failing span, its exception and the exact SQL operation or HTTP call. Logs for the same `trace_id` add the detail.
5. B2B partners quote the `trace_id` or their own `partner.order_ref` from the API response. Support searches by either.

### 4.7 Rollout plan

| Phase | Content | Done when |
| --- | --- | --- |
| 0 | Agree the attribute list (Section 2), the `order.id` format, and the header contract (`traceparent`, `x-order-id`). Set up SSO groups and roles (Section 6). | Document approved by the team lead and DevOps |
| 1 | DevOps: Collector, Tempo, bucket and the Grafana data source in non-prod, then prod (Terraform / IaC) | A test span is visible in Grafana |
| 2 | **CRM API + MES API**: RabbitMQ propagation, `order.id`, the B2B path (points 3, 4, 7) | One B2B order can be followed from the partner call to the CRM in one trace |
| 3 | Shop API + the shared-DB hand-off (points 1, 2); the price calculation span (point 5) | One B2C order can be followed from "Place order" to `PRICE_CALCULATED` |
| 4 | Human steps and the last statuses (points 6, 8–10), step linking, the Order journey dashboard, `trace_id` in logs | Support answers "where is order X?" without developers |
| 5 | The additional task: Order Flow Monitor and alerting (Section 4.8) | Alerts for lost messages and stuck orders are active in prod |

Phases 2–4 run in parallel with Task 1 I1 (outbox, DLQ). Tracing first shows how often and where messages are lost, then confirms that I1 fixed it.

### 4.8 Additional task: automatic monitoring of the order flow and alerting from trace data

Diagram: **[Order-flow monitoring and alerting — tracing in red, additions in green](diagrams/c4-tracing-3-monitoring-alerting.drawio)** ([PNG](diagrams/c4-tracing-3-monitoring-alerting.png)).

![Order-flow monitoring and alerting](diagrams/c4-tracing-3-monitoring-alerting.png)

Reading traces by hand answers "where is order X". Automatic monitoring answers the questions nobody asks: **which orders are stuck or lost right now**. It raises them before the customer complains.

#### Components (green on diagram 3)

| Component | Technology | Role |
| --- | --- | --- |
| **Span metrics + service graph** (in the Collector) | `spanmetrics` and `servicegraph` connectors → remote write | Request rate, errors and duration per service, span name and `order.event`. Edges between services, including producer → consumer edges through RabbitMQ and calls to databases, with request and failure counts. Computed **before sampling**, so the numbers are exact. |
| **Order Flow Monitor** (new service) | Java / Spring Boot (the team has two Java engineers); receives OTLP/HTTP from the `traces/orders` pipeline | Turns milestone spans into the current state of each order, checks the rules below on a schedule, and exposes the results as metrics |
| **Order Flow DB** (new) | PostgreSQL (small managed instance) | Per order: status, since when, next expected step and its deadline, last trace ID. Per message: published at, consumed at, queue, trace ID |
| **Metrics storage** | Prometheus-compatible (Task 2) | Stores span metrics and monitor metrics; evaluates alert rules |
| **Alertmanager** | Task 2 | Routes by severity (Task 2 §5.1), groups, deduplicates and inhibits |
| **Notification channels** | On-call phone and messenger, email, task tracker | Delivery to people |
| **Grafana** | Task 2 / Section 4.1 | "Order flow" dashboard: funnel, stuck-order list with a trace link per order, service map |

#### Detection rules in the Order Flow Monitor

The monitor processes only milestone spans (`order.event` set). It handles them idempotently by span ID and tolerates out-of-order arrival. It checks deadlines every minute.

| Rule | Logic | Catches |
| --- | --- | --- |
| **R1. Message not consumed** | A `message_published` with `messaging.message.id` M has no `message_consumed` for M within the queue's threshold (default 15 min; for price calculation requests, extended by the current calculation backlog from the Task 2 metrics, so a long queue is not reported as a loss) | Lost messages, a stopped consumer, a message stuck in the DLQ (points 3, 4, 7, 10) |
| **R2. Status change not published** | A `status_changed` that must be sent to another system (for example `PRICE_CALCULATED` in MES) has no `message_published` for the same order within 5 min | The dual-write gap (P3) until the outbox (I1) is live; after that, outbox relay failures |
| **R3. B2B order missing in CRM** | A `partner_request_accepted` in MES API has no order creation in CRM API within 45 min. The source doesn't say whether MES sends the message before or after the calculation, so the limit is the longest calculation (30 min) plus 15 min. It can be shortened once the message timing is confirmed. | P4, the most expensive failure today |
| **R4. Shared-DB hand-off not picked up** | `SUBMITTED` in Shop API with no CRM pick-up span within 15 min | Point 2 |
| **R5. Order over its SLA in a status** | Time in the current status is over the SLA for that status (Task 1 I1: for example `SUBMITTED` → `PRICE_CALCULATED` 1 h; `PRICE_CALCULATED` → `MANUFACTURING_APPROVED` 1 business day; agreed with the product manager for the manufacturing statuses) | Slow human steps (P7), lack of calculation capacity, orders that will miss 3 weeks |
| **R6. Order processing errors** | An order span with status ERROR, a retry count over 3, or `dlq_published` | Failing consumers and failing calculations (P8) |

#### Metrics the monitor exposes

Labels are bounded, as the Task 2 rule requires. Order IDs are **not** labels; the list of affected orders is in Order Flow DB and on the dashboard.

| Metric | Labels |
| --- | --- |
| `order_flow_messages_unconsumed` (gauge) | `queue`, `event_type`, `source` |
| `order_flow_status_changes_unpublished` (gauge) | `service`, `status` |
| `order_flow_b2b_orders_missing_in_crm` (gauge) | — |
| `order_flow_orders_over_sla` (gauge) | `status`, `source` |
| `order_flow_oldest_over_sla_seconds` (gauge) | `status` |
| `order_flow_handoff_seconds` (histogram: publish → consume, status → publish) | `from_service`, `to_service`, `event_type` |
| `order_flow_spans_received_total` (counter): ingestion health | `service` |

#### Alert rules

Severities and reactions are the ones from Task 2 §5.1.

| Alert | Condition | Severity | Who gets it |
| --- | --- | --- | --- |
| `OrderMessageNotConsumed` | `order_flow_messages_unconsumed > 0` for 5 min | **Critical** | On-call engineer (page). The link opens the stuck-order list, where each message has its trace and can be replayed. |
| `OrderStatusChangeNotPublished` | `order_flow_status_changes_unpublished > 0` for 5 min | **Critical** | On-call engineer |
| `PartnerOrderMissingInCRM` | `order_flow_b2b_orders_missing_in_crm > 0` for 5 min | **Critical + Business** | On-call engineer; the product manager and the sales manager for the partner |
| `OrdersOverSLA` | `order_flow_orders_over_sla > 0`, per status | **Business** | Product manager and sales managers. For `PRICE_CALCULATED`, also the sellers' channel. A daily digest plus a real-time notice for B2B. |
| `OrderProcessingErrors` | Error ratio of order spans per service (span metrics) > 2% for 10 min → Warning; > 10% → Critical | Warning / Critical | Team channel and ticket / on-call |
| `OrderHandoffSlow` | p95 of `order_flow_handoff_seconds` > 5 min for 15 min | **Warning** | Ticket for the team |
| `TracingPipelineDegraded` | For 10 min, any of: span metrics for a service are zero while its Task 2 HTTP metrics show traffic; the Collector's own metrics show refused or failed spans; `order_flow_spans_received_total` stops growing while orders are being created (`orders_created_total` from Task 2) | **Warning** | DevOps. **Inhibits** R1–R4 alerts, which would be false while spans are missing. |

#### Protection against false alarms

Tracing is best-effort: spans can be dropped under load or while the Collector restarts. A missing consume span is not proof that the message was lost. So:
- `TracingPipelineDegraded` inhibits the trace-based Critical alerts while ingestion is broken.
- Before paging, the on-call runbook checks the real status in the system of record. Later, the Task 1 I1 reconciliation job does this automatically.
- Thresholds start conservative and are tuned after 2–4 weeks on the release environment and the prod baseline, as in Task 2 §4.
- Order Flow DB keeps state only for active orders plus 90 days. It is a monitoring store, **not** a source of truth for statuses.

#### How this fits with Task 2

Task 2 counts orders per status from the application databases. The trace-based monitor adds what database metrics cannot see:
- **hand-offs between systems:** published but not consumed, changed but not published;
- **the exact step and trace** for each affected order.

Once Task 1 I1 adds the status history, SLA alerts (R5) can come from either source. The dashboard shows both, and the team keeps the one that proves more reliable, to avoid duplicate alerts.

---

## 5. Trade-offs

| # | Case | Why tracing doesn't help, isn't possible yet, or is too expensive | What we do instead |
| --- | --- | --- | --- |
| 1 | **Long human waits** (seller approval, operator queue, weeks in production) | A trace covers a technical step, not a three-week life cycle. Tracing shows that an order is *waiting*, not *why a person hasn't acted*. | Per-order step linking plus SLA rules (R5). The status history and business metrics (Task 1 I1, Task 2) are the long-term view. |
| 2 | **MES is purchased code** | Changing it costs more than changing our own Java services. One C# developer (bus factor of one, P27). Our patches may conflict with vendor updates. If MES runs on old .NET Framework or an old RabbitMQ client, built-in instrumentation may be missing and context propagation must be written by hand. | Start with zero-code OpenTelemetry .NET auto-instrumentation where possible. Keep our changes in one thin wrapper (publish, consume, calculation span). If the vendor supports the code, ask them to add OTLP export. |
| 3 | **Inside the price calculation** | One span of up to 30 minutes says *how long*, not *why* (geometry, CPU, memory). Spans inside the calculation loop would create millions of spans. | Calculation metrics (Task 2) and a profiler on demand. Tracing records only size buckets, queue wait and the result. |
| 4 | **Inside RabbitMQ and the managed PostgreSQL** | The broker and the cloud database don't produce our spans. A message lost *inside* the broker (non-durable queue, restart) shows up as "published, never consumed", but tracing can't say why. | Broker and database metrics and logs (Task 2). The real fix is in Task 1 I1: durable queues, confirms, DLQ. |
| 5 | **External systems:** B2B partners, the shipping company | We can't instrument their side. A partner's "we sent it" can't be checked inside their system. Their incoming `traceparent` is not trusted (Section 6). | Trace from our boundary. Record `partner.order_ref` and the idempotency key. Return our `trace_id` to partners for support. |
| 6 | **Frontends** (Internet Shop, CRM, MES in the browser) | Browser tracing needs a public ingest endpoint, protection from abuse, and filtering of personal data. It adds a lot of volume (Three.js editor, dashboard polling). The value for finding stuck orders is low: orders get stuck after "Place order". | Not now. Yandex Metrica covers B2C funnels. Browser tracing for the MES dashboard can follow Task 1 I5, through a separate rate-limited endpoint. |
| 7 | **Traces are sampled and best-effort** | 90% of non-order traffic is dropped, so a rare non-order problem may have no trace. Spans can be lost under backpressure. Traces are not an audit log. | 100% for order, error, slow and B2B traces. Order status history (Task 1 I1) is the source of truth. `TracingPipelineDegraded` inhibits trace-based alerts. |
| 8 | **Older history** | Keeping all traces for a year would cost storage and make queries slower, for little value. | 90 days in prod. Older questions are answered from the status history. |
| 9 | **The shared Shop DB hand-off** | Context through a DB column is a workaround: it needs a schema change in a table that two services share (P5), and it gives a span link, not one continuous trace. | Accept it until Task 1 I7 replaces the shared DB with events. |
| 10 | **Overhead and team time** | The Java agent adds startup time and a few percent of CPU. Tail sampling needs Collector memory. About 3–4 sprints of work across the team while the order flow is also being fixed (Task 1). | Rollout by risk: the B2B and CRM ⇄ MES path first (phase 2). Measure overhead in release before prod. |

---

## 6. Security

Traces show how the system works inside, which orders exist, which partners send them, and in which order the services call each other. So the tracing system gets the same protection as production data.

### 6.1 Access inside the company

| Measure | Details |
| --- | --- |
| **Authentication only through corporate SSO** | Grafana uses OIDC with the corporate identity provider. Local Grafana logins and anonymous access are disabled. Only employees with an active account can log in. MFA is required. |
| **Automatic offboarding** | Access depends on the SSO account and group. When an employee leaves or changes role, disabling the account or removing the group removes access, with no manual Grafana clean-up. |
| **Role-based access** | Grafana roles are mapped from SSO groups (table below). Production traces live in a separate Grafana organisation, connected to a separate Tempo tenant. Only members of the allowed groups are added to it. |
| **Least privilege for services** | Only Grafana's service account can query Tempo. Only Tempo's service account can read and write the bucket. People get no direct access to Tempo or the bucket. |
| **No prod data in lower environments** | Prod traces are never copied to dev or release. |

| Role (SSO group) | prod traces | dev / release traces | Dashboards and alerts |
| --- | --- | --- | --- |
| **Support** (product manager, on-duty engineers) | Search and view | Search and view | View |
| **Developer** (Java, C#, frontend, team lead) | Search and view | Full (Explore, edit) | Edit in non-prod |
| **QA** | — | Search and view | View |
| **Sales managers** | Only the **Order journey** dashboard (view): status, time and step, without raw span details | — | View |
| **Observability admin** (DevOps) | Full; changes to data sources, retention and access | Full | Full |

### 6.2 Network

- The Collector, Tempo, the Order Flow Monitor and Grafana run in a **private subnet** of the Yandex Cloud VPC, with no public IP addresses.
- Security groups:
  - The Collector's OTLP port accepts connections only from the application VMs' security group, per environment.
  - Tempo's query API accepts only Grafana.
  - The Order Flow Monitor accepts only the Collector and metrics storage.
- Grafana is reached only through the **corporate VPN**, or through a reverse proxy that requires SSO. It is never exposed directly to the internet.
- Public access to the traces bucket is blocked. A bucket policy allows access only to Tempo's service account, and where Object Storage supports it, only from the company's cloud network.

### 6.3 Ingest: who may send spans

- **TLS** on every hop: service → Collector, Collector → Tempo / Monitor, Tempo → bucket, Grafana → Tempo.
- Each service authenticates to the Collector with its own **token**, stored in the cloud secret store (Lockbox) and rotated, or with mTLS. Spans without a valid token are rejected, so nobody can inject fake spans that hide a problem or set off false alerts.
- The Collector's `memory_limiter` and receiver message-size limits protect it from a flood of spans from a misbehaving service. When it is overloaded it refuses data instead of crashing, and `TracingPipelineDegraded` fires (4.8).

### 6.4 Protecting the data in traces

- The **allowlist** of attributes from Section 2 is enforced in code and checked in review.
- The Collector's **redaction processor** is a second line of defence. It deletes `Authorization`, `Cookie` and API-key attributes, masks emails, phone numbers and tokens with patterns, and truncates long values.
- SQL is recorded only with placeholders.
- **Encryption at rest:** server-side encryption with a KMS key on the traces bucket, and encrypted storage for the managed Order Flow DB.
- **Retention is enforced** by a bucket lifecycle rule and Tempo retention (Section 4.5). Data older than 90 days is deleted automatically.
- Traces hold no customer personal data, which keeps the tracing system's personal-data footprint (152-FZ) minimal. The only people-related values are internal pseudonymous IDs of operators and sellers (`actor.id`). They are visible only to the roles in 6.1. This is re-checked whenever the attribute list changes.

### 6.5 Outside the company

| Boundary | Measure |
| --- | --- |
| **B2B partners → MES API** | Partners **get no access** to the tracing system. MES API does **not** trust an incoming `traceparent` or `baggage`. A middleware in MES API, later the API gateway from Task 1 I4, removes these headers from partner requests before the instrumentation reads them. MES then starts a new trace and keeps the partner's trace ID only as an attribute. This stops partners forcing sampling or linking into our traces. The response returns our `trace_id`, which reveals nothing by itself. |
| **Our calls and webhooks to partners** (after Task 1 I4) | Outgoing requests carry no internal `baggage` or business attributes in headers. |
| **Customers' browsers** | No public trace ingest endpoint exists (Section 5, #6). If one is added later: a separate endpoint with CORS limited to our domains, rate limits, size limits and an attribute allowlist. |
| **The cloud provider** | Managed services and the bucket are in the company's cloud account, with access through IAM roles. Cloud audit logs record who changed access to the bucket and VMs. |

### 6.6 Audit and process

- Logins to Grafana and access to production traces are recorded in the SSO log and the reverse-proxy log, and kept for one year.
- Access rights are reviewed every quarter by the team lead and DevOps.
- Changes to the Collector configuration (redaction rules, sampling) and to Grafana access go through pull requests with review. They are stored as code, like the rest of the infrastructure.
