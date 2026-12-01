# Architectural Decision on Logging

| | |
| --- | --- |
| **Status** | Proposed |
| **Context** | Errors and unusual situations are investigated from what customers tell us. Developers and support spend a lot of time working out what happened inside the services. There are no centralised logs (Task 1, P21). The source doesn't describe the current logs; we assume local, unstructured files on each VM, without an order ID, rotated away after a while. |
| **Decision** | **Structured JSON logs** in Shop API, CRM API and MES API, with `order_id`, `trace_id` and other context on every line. **OpenTelemetry Collector** agents on every VM ship the logs, together with RabbitMQ broker logs and managed PostgreSQL server logs, to the gateway Collector from Task 3. The gateway masks sensitive data and sends the logs to **Grafana Loki**, which stores them in Yandex Object Storage. People read the logs in **Grafana**, the same tool used for metrics (Task 2) and traces (Task 3), behind corporate SSO. Alerts and anomaly detection run through Loki rules, the Task 2 metrics storage and Alertmanager. The tools were chosen against explicit criteria (Section 5). |
| **Related** | Task 1: P2–P5, P21, P27, P28; initiative I6 (observability). Task 2: metrics, alerting and severity levels; Phase 6 (centralised logs). Task 3: OpenTelemetry, Collector, `order.id`, SSO and roles. |

Diagrams (draw.io, open with [diagrams.net](https://app.diagrams.net); a PNG of each is next to it):

| # | Diagram | What it shows |
| --- | --- | --- |
| 1 | [Log sources and priorities](diagrams/c4-logging-1-sources.drawio) ([PNG](diagrams/c4-logging-1-sources.png)) | Systems to collect logs from (purple), what is collected from each, and the rollout wave for logging and tracing (numbers 1–3) |
| 2 | [Proposed logging solution](diagrams/c4-logging-2-solution.drawio) ([PNG](diagrams/c4-logging-2-solution.png)) | New components and relationships in **red** |

---

## 1. Analysis: which logs to collect and from where

### 1.1 What logs add to metrics and traces

Task 2 tells us **that** something is wrong (rates, errors, queue depth). Task 3 shows **where** an order went and which step failed. Logs answer **why**:
- the exact error message and stack trace;
- the input that was rejected, for example a partner payload that failed validation;
- decisions inside the code: retry or give up, which branch was taken;
- events of systems that we don't trace: the broker, the databases, the web servers.

Logs are also the only source for things that are neither a metric nor a span: security events, configuration changes and the audit trail of human actions (who approved, who closed, who changed a role).

### 1.2 Systems to collect logs from

Marked in purple on [diagram 1](diagrams/c4-logging-1-sources.drawio).

| System (container) | Collect? | Log types | How | Wave (Section 3) |
| --- | --- | --- | --- | --- |
| **MES API** (C#) | Yes | Application: order events, price calculation, AMQP publish/consume, B2B partner calls, order assignment, errors. HTTP access log. Audit (operator actions). | Structured JSON file → agent on the VM | 1 |
| **CRM API** (Spring Boot) | Yes | Application: order events, AMQP publish/consume, pick-up from Shop DB, approvals, closing. HTTP access log. Audit (seller actions, logins, roles). | Structured JSON file → agent on the VM | 1 |
| **Messages Queue** (RabbitMQ) | Yes | Broker: connections, channel errors, memory/disk alarms, node and cluster events, queue and policy changes, user and permission changes | RabbitMQ JSON log format → agent on the VM | 1 |
| **Shop API** (Spring Boot) | Yes | Application: order creation, 3D upload, submission, customer logins, errors. HTTP access log. | Structured JSON file → agent on the VM | 2 |
| **Shop DB, MES DB** (managed PostgreSQL) | Yes | Server: errors, slow queries, lock waits, deadlocks, DDL (schema changes) | The cloud provider's logs API → Cloud log exporter | 2 |
| **Internet Shop, CRM, MES** (frontends) | Yes, server side only | Access and error logs of the web server that serves them (nginx is assumed; the diagram doesn't name it). Browser JavaScript errors: later, through a separate endpoint (Section 4.10). | Agent on the VM | 3 |
| **3D files storage** (S3) | Yes | Bucket access logs: who read or wrote which object. Security and audit, not debugging. | Object Storage server access logging → Cloud log exporter | 3 |
| **External:** B2B partner systems, shipping company | No | Outside our control | We log their requests and messages at our boundary (MES API, CRM API) | — |

### 1.3 Fields on every log line

Every log line is one JSON object. Field names match the trace attributes from Task 3 (`order.id` in a span is `order_id` in a log).

| Field | Example | Notes |
| --- | --- | --- |
| `timestamp` | `2026-12-01T21:14:03.512Z` | UTC, milliseconds |
| `level` | `INFO` | Section 1.5 |
| `service`, `version`, `env`, `host` | `mes-api`, `2.14.0`, `prod`, `mes-vm-1` | Which service, release and environment |
| `logger`, `thread` | `OrderStatusService` | Where in the code |
| `event` | `order_status_changed` | A **machine-readable event name** from a fixed list (Section 1.4). Alerts and dashboards use it, not the free-text message. |
| `message` | `Order A-104233 moved to PRICE_CALCULATED` | For people |
| `trace_id`, `span_id` | — | Added automatically by OpenTelemetry. Opens the trace in one click (Task 3). |
| `order_id`, `mes_order_id` | `A-104233`, `77812` | On every line that concerns one order |
| `customer_id`, `partner_id` | `C-55120`, `partner-017` | Internal IDs only, never names or emails (Section 4.6) |
| `actor_type`, `actor_id` | `seller`, `s-012` | Who caused the event: customer, seller, operator, partner, system |
| `request_id` | — | For HTTP requests; returned to the caller |
| `error_type`, `error_message`, `stack_trace` | `TimeoutException` | On WARN and ERROR |
| `log_type` | `business` | `business`, `technical`, `access`, `audit`, `platform`. Drives retention (Section 4.7). |

### 1.4 Logs with level INFO

INFO records **business events and normal technical milestones**: things that happen and that support or developers need later, at a volume that is safe to keep in production all the time. One event is one line, written once, by the service that owns the change.

**Order life cycle (`log_type=business`)**

| # | Service | Event (`event`) | When | Fields (in addition to Section 1.3) |
| --- | --- | --- | --- | --- |
| 1 | Shop API | `order_created` | Customer creates an order (`INITIATED`) | time, `order_id`, `customer_id`, channel (`web`) |
| 2 | Shop API | `order_file_uploaded` | 3D file stored (`FILE_UPLOADED`) | `order_id`, `customer_id`, file size, S3 object key (internal IDs only), upload duration |
| 3 | Shop API | `order_submitted` | Customer presses "Place order" (`SUBMITTED`) | `order_id`, `customer_id`, number of items |
| 4 | Shop API, CRM API, MES API | `order_status_changed` | **Any** status change | time, `order_id`, `customer_id` or `partner_id`, `status_from`, `status_to`, `actor_type`, `actor_id` |
| 5 | CRM API | `order_picked_up` | CRM takes a `SUBMITTED` order from the shared Shop DB | `order_id`, `customer_id`, delay since `SUBMITTED` |
| 6 | MES API | `partner_request_received` | B2B partner calls the price calculation | `partner_id`, `partner_order_ref`, idempotency key, model size |
| 7 | MES API | `partner_request_completed` | The partner request ends | `partner_id`, `order_id`, result, duration, HTTP status |
| 8 | MES API | `price_calculation_started`, `price_calculation_finished` | Calculation starts / ends | `order_id`, queue wait, duration, size bucket, result (`ok`, `failed`) |
| 9 | CRM API | `b2b_order_created` | CRM creates a B2B order from the MES message | `order_id`, `partner_id`, `partner_order_ref`, `message_id` |
| 10 | CRM API | `manufacturing_approved` | Seller approves | `order_id`, `customer_id` or `partner_id`, seller ID |
| 11 | MES API | `order_assigned` | Operator takes an order | `order_id`, operator ID, result (`assigned`, `already_taken`) |
| 12 | CRM API | `shipping_update_received` | Message from the shipping company | `order_id`, carrier, shipment status |
| 13 | CRM API | `order_closed` | Order closed | `order_id`, reason (`delivered`, `manual`), `actor_id` |

**Messages between systems (`log_type=technical`)**

| # | Service | Event | When | Fields |
| --- | --- | --- | --- | --- |
| 14 | CRM API, MES API | `message_published` | A message is published **and confirmed** by the broker | `order_id`, event type and version, exchange, routing key, `message_id` |
| 15 | CRM API, MES API | `message_consumed` | A message is processed and acknowledged | `order_id`, event type, queue, `message_id`, redelivered flag, processing time |

**Technical milestones (`log_type=technical`)**

| # | Service | Event | When | Fields |
| --- | --- | --- | --- | --- |
| 16 | All | `service_started`, `service_stopped` | Start and graceful stop | version, config version, active profile |
| 17 | All | `log_level_changed`, `feature_flag_changed` | Runtime change | old and new value, who changed it |
| 18 | CRM API | `job_finished` | Scheduled job ends (Shop DB pick-up) | job name, orders found, orders picked up, duration |
| 19 | All | `dependency_reconnected` | Connection to RabbitMQ or the DB restored | dependency, downtime |

**HTTP access log (`log_type=access`), one line per request**

| # | Service | Event | Fields |
| --- | --- | --- | --- |
| 20 | Shop API, CRM API, MES API, web servers | `http_request` | time, method, **route template**, status, duration, request and response size, client IP, user agent (truncated), `customer_id` / `partner_id` / user ID if authenticated, `request_id`, `trace_id`. Health checks and metric scrapes are not logged. |

**Audit (`log_type=audit`)**

| # | Service | Event | Fields |
| --- | --- | --- | --- |
| 21 | Shop API, CRM API, MES API | `login_succeeded`, `logout` | user ID or `partner_id`, client IP, method |
| 22 | CRM API, MES API | `role_changed`, `user_created`, `user_disabled` | who, whom, old and new role |
| 23 | CRM API, MES API | Manual corrections: `order_status_overridden`, `order_reassigned`, `message_replayed` | `order_id`, who, reason |

**Platform logs (`log_type=platform`)**, produced by the products themselves

| # | System | What we keep at INFO |
| --- | --- | --- |
| 24 | RabbitMQ | Connection opened/closed (client name, user, vhost), node started/stopped, cluster membership, queue and policy created/deleted, user and permission changes |
| 25 | PostgreSQL | Statements slower than 1 s (`log_min_duration_statement`), lock waits longer than the deadlock timeout (`log_lock_waits`), DDL statements (`log_statement = ddl`, to catch schema changes in the shared `orders` table, P5), checkpoints and autovacuum on large tables |
| 26 | Web servers | Access and error logs (as #20) |
| 27 | S3 | Bucket access log: operation, object key, requester, status, size |

### 1.5 Other log levels

| Level | When | Examples | prod | release | dev |
| --- | --- | --- | --- | --- | --- |
| **FATAL** / CRITICAL | The process cannot continue and stops | Cannot connect to the DB at start-up; `OutOfMemoryError`; invalid configuration | On | On | On |
| **ERROR** | An operation failed and **will not be retried**; a person or a fix is needed. One ERROR per failure, with stack trace, logged where the failure is handled (no log-and-rethrow). | Message moved to the DLQ (`message_dead_lettered`); publish failed after all retries (`message_publish_failed`); price calculation failed; unhandled exception returned as HTTP 500; partner request failed on our side | On | On | On |
| **WARN** | Something unusual that the system handled, or that may become an error | Retry 1 of 3; publisher confirm late; slow calculation (> 10 min); `already_taken` on assignment; partner request rejected by validation (4xx); failed login; RabbitMQ memory alarm; connection pool almost empty | On | On | On |
| **INFO** | Section 1.4 | — | On | On | On |
| **DEBUG** | Detail needed to investigate one problem: request and message **contents** (masked), SQL with timings, branch decisions, cache hits | `PriceCalculated` payload, masked; result of each validation rule | **Off by default**, on demand only (below) | On for chosen services | On |
| **TRACE** | Step-by-step flow inside a method or library | AMQP frame details, HTTP client internals | Never | Off | On demand |

Rules:
- **A rejected business request is not an ERROR.** A partner sending an invalid model is WARN with the reason. ERROR is reserved for "we failed", so the ERROR rate stays a clean signal for alerts.
- **DEBUG in production is on demand and temporary.**
  - It is switched on for one logger, or for one partner or order through a filter on `partner_id` / `order_id`.
  - Spring Boot does it through the Actuator `loggers` endpoint, which is internal only and needs the Developer role. In .NET it is a Serilog `LoggingLevelSwitch`, or a configuration reload.
  - It switches back off automatically after 30 minutes. The change is logged (`log_level_changed`, #17).
- **TRACE is never enabled in production.** The volume would overload the pipeline.
- **Audit is a log type, not a level.** Audit events are written at INFO and routed to a separate, protected store (Section 4.6).

---

## 2. Motivation

### 2.1 Why we need logging

- **Support works from the customer's story.** When a customer or partner complains, nobody can see what the service did with their request. Developers most likely reproduce the problem by guesswork, or read local log files on production VMs over SSH, if the files still exist and if they know which VM to look at.
- **Logs today can't be searched by order.** Free-text lines without `order_id` or `trace_id` can't be linked to a complaint, a trace or another service.
- **Each investigation goes through developers.** The team is small: 2 Java engineers, 1 C# engineer on the purchased MES (bus factor of one, P27), 1 DevOps engineer (P28). Every hour spent searching for a cause is an hour not spent fixing the order flow (Task 1).
- **Some problems are only visible in logs:** RabbitMQ memory alarms that block publishers, deadlocks and schema changes in the shared database (P5), a partner sending malformed payloads, failed logins.
- **Developers with shell access to production are a security risk.** Central logs with role-based access remove the need to log in to production VMs.

### 2.2 What logging gives the company

| For whom | What they get |
| --- | --- |
| Support, sales managers | The answer to "what happened to my order or request?" from the logs of that order: the error, the reason for rejection, the time. Most tickets are answered without a developer. |
| B2B partners | A precise answer: "your request at 10:42 with reference X was rejected because the model has 0 polygons". Disputes are settled with facts. |
| Developers | The real error and stack trace with the context of the order, linked to its trace. No SSH to production, no reproducing by guesswork. |
| DevOps | Broker, database and web server events in one place, next to application logs on the same timeline. |
| Product manager, management | Facts about the most frequent errors and rejected requests, to prioritise fixes. An audit trail of who changed what. |
| Security | Logins, failed logins, role changes and bucket access in one protected place; spikes and attacks are detected (Section 4.8). |

### 2.3 Metrics the solution will affect

Today's values are estimates; a baseline is taken in the first month after wave 1 (Section 3). Logging and tracing (Task 3) work together on metrics 3 and 4, so they are measured once for both.

| # | Metric | Type | Today (estimated) | Target | How it is measured |
| --- | --- | --- | --- | --- | --- |
| 1 | **Time to resolve a customer or partner ticket** about an error or a stuck order | Business | Days | Under 1 working day; under 4 hours for B2B | Support tracker: ticket opened → answered |
| 2 | **Share of support tickets escalated to developers** | Business | Almost all technical tickets | Down by half | Support tracker: tickets with a "dev escalation" label / all technical tickets |
| 3 | **MTTR: time to find the root cause** of an incident | Technical | Days | Under 1 hour to find the failing service and error | Incident tickets: opened → root cause found |
| 4 | **Share of incidents detected by alerts before a customer reports them** | Technical | Close to 0% | Over 70% | Incident tickets: source = alert vs complaint |
| 5 | **Developer hours per sprint spent on investigations** | Business (cost) | Not tracked; a large part of the sprint by the team's account | Down by half; the time goes back to Task 1 initiatives | Time tracking label "investigation" |

---

## 3. Priority: what gets logging and tracing first

The team can't add logging and tracing to every system at once. The order is set by **where orders are lost and what that costs**, by **effort** and by **who does the work**, so that Java, C# and DevOps engineers work in parallel.

| Wave | Systems | Logging | Tracing (Task 3) | Why first |
| --- | --- | --- | --- | --- |
| **0** | Platform | Collector logs pipeline, Loki, bucket, Grafana data source, SSO groups and roles. The log format standard (Section 4.2) and the event list (Section 1.4). | Collector, Tempo (Task 3 phases 0–1) | Nothing can be shipped without it. One DevOps engineer builds traces and logs on the same Collector, so it is done once. |
| **1** | **MES API, CRM API, RabbitMQ** | JSON logs with `order_id` and `trace_id`; events 4–15, 21–23; broker logs | CRM API + MES API, RabbitMQ propagation (Task 3 phase 2) | These carry every CRM ⇄ MES hand-off and the whole B2B path. Lost B2B orders (P4) cost the company contracts. MES is the most loaded system and the least understood (purchased code, one C# developer), so logs pay off there most. RabbitMQ broker logs need configuration only and explain lost messages. The OpenTelemetry agent/SDK added for tracing also puts `trace_id` into the logs, so doing both in one wave costs less than doing them separately. |
| **2** | **Shop API, Shop DB, MES DB** | Shop API events 1–3, access log; PostgreSQL server logs (slow queries, deadlocks, DDL) | Shop API, the shared-DB hand-off, price calculation span (Task 3 phase 3) | The start of the B2C path and the hand-off through the shared DB. DB logs explain the slow MES dashboard (Task 1 I3) and catch schema changes in the shared table (P5). Lower risk than wave 1: a B2C order starts in Shop API, but the losses described in Task 1 happen later, between CRM and MES, which wave 1 already covers. |
| **3** | **Frontends, S3** | Web server access/error logs; S3 bucket access logs | Human steps and the remaining statuses (Task 3 phase 4) | Security and analytics value rather than finding lost orders. Browser error logging and browser tracing come after this. |

Within wave 1, the **CRM API** (Java agent, our own code) and the **MES API** (C# SDK, purchased code) are done in parallel by different engineers. RabbitMQ and the platform are DevOps work. External systems are never in scope; they are logged at our boundary.

---

## 4. Proposed solution

### 4.1 Overview

Diagram: **[Proposed logging solution — C4 containers, new elements in red](diagrams/c4-logging-2-solution.drawio)** ([PNG](diagrams/c4-logging-2-solution.png)).

![Proposed logging solution](diagrams/c4-logging-2-solution.png)

| Component | New / changed | Technology | Role |
| --- | --- | --- | --- |
| Shop API, CRM API | **Changed** | Logback with JSON output: Spring Boot structured logging (Spring Boot 3.4+), or `logstash-logback-encoder` on older versions. MDC for `order_id`, `customer_id`, `partner_id`; the OpenTelemetry Java agent (Task 3) adds `trace_id` / `span_id` to the MDC. | Write the events of Section 1.4 as JSON lines to a local file |
| MES API | **Changed** | Serilog with a JSON `ExpressionTemplate` (Serilog.Expressions) that writes the field names of Section 1.3; trace and span IDs from `Activity.Current` (recorded automatically since Serilog 3.1); `order_id` from the log scope; Destructurama.Attributed `[NotLogged]` / `[LogMasked]` on sensitive fields | The same |
| Messages Queue (RabbitMQ) | **Changed** (configuration) | `log.file.formatter = json` (RabbitMQ 3.9+) | Broker logs in JSON |
| Log agent on every VM | **New** | OpenTelemetry Collector (`otelcol-contrib`) in agent mode: `filelog` receiver with JSON parsing, `file_storage` for read positions and a persistent queue | Reads the log files, buffers on disk if the gateway is unreachable, sends to the gateway |
| OpenTelemetry Collector (gateway) | **Changed** (new logs pipeline; built in Task 3) | `otelcol-contrib` | Authenticates agents, masks personal data and secrets, drops noise, routes to the Loki tenant, sends to Loki |
| Cloud log exporter | **New** | A scheduled pull through the cloud logs API (a Collector receiver or a small job) | Brings managed PostgreSQL server logs and, in wave 3, S3 access logs into the same pipeline |
| Grafana Loki | **New** | Loki 3.x, monolithic mode on its own VM at the start; native OTLP ingestion | Stores and searches logs; runs alert and recording rules (ruler) |
| Logs bucket | **New** | Yandex Object Storage, private, KMS-encrypted; a separate bucket for the audit tenant | Log chunks and index |
| Grafana | **Changed** (shared with Tasks 2, 3) | Loki data source; links between Loki and Tempo by `trace_id` | Log search, log dashboards, "Order journey" gets a logs panel |
| Metrics storage, Alertmanager | **Changed** (Task 2) | Prometheus-compatible storage, Alertmanager | Store log-based metrics; evaluate anomaly rules; route alerts |
| Corporate SSO | Shared with Task 3 | OIDC | Login to Grafana and roles |

Why **Loki** and not OpenSearch, ELK or Splunk: Section 5.

### 4.2 Log format

Example line from CRM API:

```json
{
  "timestamp": "2026-12-01T21:14:03.512Z",
  "level": "INFO",
  "service": "crm-api", "version": "3.8.1", "env": "prod", "host": "crm-vm-1",
  "logger": "OrderEventsListener",
  "log_type": "business",
  "event": "order_status_changed",
  "message": "Order A-104233 moved PRICE_CALCULATED -> MANUFACTURING_APPROVED",
  "order_id": "A-104233",
  "customer_id": "C-55120",
  "status_from": "PRICE_CALCULATED",
  "status_to": "MANUFACTURING_APPROVED",
  "actor_type": "seller", "actor_id": "s-012",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7"
}
```

Rules for developers:
- Use the event names from Section 1.4; a new event name is added to the list in review.
- Put context into fields, not into the message text: the message is for people, the fields are for queries.
- Set `order_id` once in the MDC / log scope when the order is known (HTTP filter, message listener), so every line inside the operation gets it.
- Never log entities or DTOs with `toString()`: they may contain personal data (Section 4.6).
- Logging must not break the service: asynchronous appenders with a bounded queue.
  - When the queue is almost full, TRACE, DEBUG and INFO lines are dropped (Logback `AsyncAppender` default), and the number of dropped lines is a metric.
  - The business and audit loggers use their own appender with no discarding threshold: they wait briefly instead of being dropped.

### 4.3 Collection pipeline

```
service ──► JSON log file on local disk (rotated: 100 MB × 5 files)
              │
              ▼
log agent on the VM (otelcol-contrib, agent mode)
  filelog receiver: JSON parsing, level → severity, multi-line stack traces
  file_storage: read positions + persistent send queue (up to 2 GB: at least a day of logs of the busiest VM)
              │  OTLP/gRPC + TLS, bearer token per VM
              ▼
gateway Collector (Task 3) — pipeline "logs"
  memory_limiter
  → resource: env, service
  → groupbyattrs: move log_type and level to the resource level (Loki can only index resource attributes)
  → redaction / transform: mask emails, phone numbers, card numbers, tokens, passwords (Section 4.6)
  → filter: drop health checks, metric scrapes, 2xx for static files
  → routing: log_type=audit → tenant "audit"; env=prod → "prod"; release, dev → "nonprod"
  → batch
  → otlphttp exporter → Loki /otlp   (X-Scope-OrgID = tenant)

Cloud log exporter ──► gateway Collector    (PostgreSQL server logs, S3 access logs)
```

Why a file and an agent instead of sending logs from the service straight to the Collector:
- **Logs survive outages.** If the gateway, Loki or the network is down, lines wait in the file and in the agent's disk queue. Logs are needed most during an outage.
- **The service is never blocked** by a slow log backend.
- **Crash output is kept.** A JVM or .NET crash writes to stdout/stderr, which an in-process exporter can't send after the process died.

The same Collector product is used as agent and as gateway, for traces and for logs. The DevOps engineer learns and runs one tool. Grafana Alloy would also work; it isn't needed.

### 4.4 Storage and search in Loki

Loki indexes **only a few labels** and stores the log lines compressed in object storage. Everything else is searched inside the selected streams.

| Kind | Fields | Rule |
| --- | --- | --- |
| **Labels** (indexed) | `service_name`, `deployment_environment`, `level`, `log_type`, `host` | Only small, fixed sets of values: the same rule as Task 2 metrics labels. Retention and access are set by labels, so `level` and `log_type` must be labels. Loki's `otlp_config` can promote only **resource** attributes to labels, so the gateway Collector moves `log_type` and `level` to the resource level first (`groupbyattrs`, Section 4.3). Everything else stays structured metadata. |
| **Structured metadata** (stored with each line, filterable) | `trace_id`, `span_id`, `order_id`, `customer_id`, `partner_id`, `request_id`, `event` | High cardinality. **Never labels**: one label value per order would create millions of streams and overload Loki. |
| Log line | The full JSON | Searched with LogQL filters and the `json` parser |

Typical queries (LogQL):

```
# Everything about one order, across all services, in time order
{deployment_environment="prod", log_type=~"business|technical"} | order_id="A-104233"

# Logs of one trace (also opened from Tempo with one click)
{deployment_environment="prod"} | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"

# Errors in MES API containing "Timeout" in the last hour
{service_name="mes-api", level="ERROR"} |= "Timeout"

# What happened to a partner's request
{service_name="mes-api", log_type=~"business|access"} | partner_id="partner-017" | json | partner_order_ref="PO-88213"
```

Grafana integration:
- **Logs → trace:** a derived field on `trace_id` opens the trace in Tempo.
- **Trace → logs:** Tempo's "logs for this span" opens Loki filtered by `trace_id`.
- **Order journey dashboard** (Task 3) gets a logs panel for the same `order_id`.
- **Errors dashboard:** errors per service, top error types, new error patterns (Section 4.8).

### 4.5 How the team uses it: "the partner says their order was rejected"

1. Support receives the complaint with the partner's reference `PO-88213`. They open the **Partner requests** dashboard and search by `partner_id` and the reference.
2. The log shows `partner_request_received` and `partner_request_completed` with result `rejected` and the reason "model contains 0 polygons" (WARN). Support answers the partner with the reason and the time, **without a developer**.
3. If the result is an ERROR on our side, support sends the ticket to development with the `trace_id`. The developer opens the trace (Task 3), sees the failing step, and reads its stack trace in the logs on the same screen.
4. If many partners hit the same error, the alert from Section 4.8 has already fired, and the ticket is linked to the incident.

### 4.6 Security policy for logs

#### Sensitive data

| Data | In logs? | How |
| --- | --- | --- |
| Customer name, email, phone, delivery address | **Never** | Use `customer_id`. Support looks up the person in the CRM, which has its own access control. |
| Payment data | **Never** | Not processed by these services; masked by the Collector anyway |
| Passwords, tokens, API keys, `Authorization` and `Cookie` headers, session IDs | **Never** | Masked in code and in the Collector |
| 3D model contents and original file names | **Never** | File names may contain names; the S3 key uses internal IDs only |
| Request and response bodies | Not at INFO. At DEBUG only with masked fields, and only on demand (Section 1.5). | Masking in the logging library |
| SQL parameter values | **Never** | PostgreSQL logs statements with placeholders; `log_parameter_max_length = 0` (no bind parameter values) |
| B2B prices and contract terms | **Never** in technical logs | Prices are in MES DB; the audit log records *that* a price was changed, not the amount |
| Client IP address, user agent | Only in `access` and `audit` logs | Needed for security and DDoS analysis; short retention (Section 4.7) |
| `customer_id`, `partner_id`, seller and operator IDs | Yes | Internal, pseudonymous IDs |

Enforcement in **three layers**:
1. **In code.** Structured fields from an allowlist (Section 1.3). Masking: Logback masking converters in Java, Serilog destructuring policies and `[NotLogged]` attributes in C#. No `toString()` of entities. A checklist item in code review.
2. **In the Collector**, as a safety net. The redaction/transform processor masks emails, Russian phone numbers, card numbers, JWTs, `Bearer` tokens and `password=`-style pairs. Each masked value increases a counter. An alert opens a ticket when the counter grows (Section 4.8), so the source is fixed in code instead of relying on the mask.
3. **In tests.** An automated test runs the main order scenarios in the release environment and checks the logs for personal-data patterns.

If personal data does leak into Loki, it is removed with Loki's log deletion API (a delete request for the affected stream and time range), and the incident is recorded.

#### Who has access

Same model as Task 3 (§6.1): Grafana with corporate SSO (OIDC, MFA), no local accounts, roles mapped from SSO groups, access removed automatically when an account is disabled.

| Role (SSO group) | prod application logs (`business`, `technical`, `access`) | prod `platform` logs | non-prod logs | `audit` logs |
| --- | --- | --- | --- | --- |
| **Support** (product manager, on-duty engineers) | Search and view through dashboards and Explore | View | View | — |
| **Developer** (Java, C#, frontend, team lead) | Search and view | View | Full | — |
| **QA** | — | — | Search and view | — |
| **Sales managers** | No direct access. They see order status and the reason for a rejection on the Order journey dashboard (Task 3) | — | — | — |
| **Security / audit** (team lead + a designated manager) | View | View | — | **Search and view** |
| **Observability admin** (DevOps) | Full | Full | Full | Configuration only. Reading is done under the Security role and is itself audited. |

How the separation is enforced:
- **Loki tenants:** `prod`, `nonprod`, `audit`. Each Grafana organisation has data sources only for the tenants its members may read: the prod organisation from Task 3, a non-prod organisation, and an **Audit** organisation. Grafana OSS has no per-data-source permissions, so organisations are the boundary.
- **Loki has no built-in authentication.** It is reachable only from the gateway Collector (write) and Grafana (read) through security groups. A reverse proxy in front of Loki authenticates every client and checks the tenant header against what that client may use: the Collector may write to all three tenants, and each Grafana data source may only read its own tenant. The proxy also blocks Loki's delete API for the `audit` tenant.
- **No SSH to production VMs for reading logs.** With central logs, developers lose routine shell access to prod. Break-glass access stays, with approval and an audit record.

#### Transport, storage and integrity

- TLS on every hop: agent → gateway, gateway → Loki, Loki → bucket, Grafana → Loki. Agents authenticate with a token per VM, stored in the cloud secret store (Lockbox) and rotated. Logs from unknown senders are rejected, so nobody can inject fake log lines.
- Buckets are private, with server-side encryption with a KMS key and no public access. Only Loki's service account can read and write them.
- **Audit logs are append-only for applications:** only the Collector can write to the `audit` tenant, and nobody can delete through Loki except by retention. The audit bucket has versioning, and object lock where Object Storage supports it.
- Logins to Grafana and queries to the `audit` and prod tenants are recorded (SSO log, Grafana and reverse-proxy logs) and kept for one year. Access is reviewed quarterly by the team lead and DevOps. Collector and Loki configuration changes go through pull requests.

#### Personal data law

Logs avoid customer personal data by design. Client IP addresses in access logs and internal user IDs may still count as personal data under 152-FZ. So access logs have the shortest retention, are visible only to the roles above, and the list of logged fields is re-checked whenever it changes.

### 4.7 Retention policy for logs

#### "A separate index per system?"

Loki doesn't use an index per system as Elasticsearch/OpenSearch do. The same goals are reached differently:

| Goal of a separate index | How it is done in Loki |
| --- | --- |
| Find one system's logs quickly | Each service is its own set of streams (`service_name` label). A query for one service reads only its chunks. |
| Different retention per system or log type | Per-stream retention in the compactor (`retention_stream` with label selectors such as `{log_type="audit"}`) |
| Separate access | Tenants (`prod`, `nonprod`, `audit`) and separate buckets for prod and audit |
| Protect one system from another's flood | Per-tenant and per-stream ingestion limits (below) |

So: **one tenant per environment group plus one for audit, one stream set per service, retention per log type.** If OpenSearch were chosen (Section 5), the equivalent would be a daily index per service and log type (`logs-crm-api-business-2026.12.01`) with an Index State Management policy.

#### Retention periods

| Log type | prod | release | dev | Why |
| --- | --- | --- | --- | --- |
| `business` (order events) | **90 days** | 14 days | 7 days | Same as traces (Task 3): orders live 3+ weeks, complaints arrive later. History beyond that comes from the order status history (Task 1 I1). |
| `technical`, WARN and ERROR | **90 days** | 14 days | 7 days | Comparing a new error with older occurrences, and analysing recurring incidents |
| `technical`, INFO | **30 days** | 14 days | 7 days | Enough to investigate any open incident |
| DEBUG (only when enabled) | **7 days** | 7 days | 3 days | Only for the investigation it was enabled for |
| `access` | **30 days** | 7 days | 3 days | Security and traffic analysis; contains IP addresses, so kept short |
| `platform` (RabbitMQ, PostgreSQL, web servers, S3) | **30 days** | 7 days | 3 days | Incident investigation |
| `audit` | **1 year** | — | — | Who did what; the same period as access audit in Task 3 |

Retention is applied by Loki's compactor. A lifecycle rule on each bucket, set slightly longer than the longest period in it (about 100 days for prod, 13 months for audit), deletes anything Loki might have missed.

#### Size

The exact traffic isn't given, so these are assumptions, to be replaced with measured values two weeks after wave 1. Assumptions: 10,000 orders a month (as in Task 3), about 1 million HTTP requests a day to Shop API, 30 operators polling the MES dashboard, 20 sellers.

| Source | Lines per day | Average line | Raw volume per day |
| --- | --- | --- | --- |
| Shop API access log | ~1,000,000 | 0.6 KB | ~600 MB |
| CRM API + MES API access logs (dashboard polling, partner calls) | ~350,000 | 0.6 KB | ~210 MB |
| Business events (~30 per order, all services) | ~10,000 | 1 KB | ~10 MB |
| Technical INFO (messages, jobs, lifecycle) | ~150,000 | 0.7 KB | ~100 MB |
| WARN / ERROR (with stack traces) | ~5,000 | 4 KB | ~20 MB |
| Platform: RabbitMQ, PostgreSQL, web servers (static 2xx filtered), S3 | — | — | ~180 MB |
| Audit | ~5,000 | 1 KB | ~5 MB |
| **Total, prod** | | | **~1.1 GB/day raw, ~35 GB/month** |

Loki compresses log chunks several times; with an assumed compression ratio of 6–8×:

| | Raw | Stored (compressed) |
| --- | --- | --- |
| Ingest per month | ~35 GB | ~5 GB |
| Kept at any time in prod: 30-day types ~33 GB + 90-day types ~3 GB + audit for a year ~2 GB | ~38 GB | **~6 GB** |
| Non-prod (lower traffic, shorter retention) | ~2 GB | < 1 GB |

Storage costs little. The real costs are the Loki VM (start with 4 vCPU / 16 GB RAM) and the agents' CPU and memory on the application VMs.

**Limits** that protect the system:
- Per-tenant ingestion rate of 4 MB/s, burst 8 MB/s. The average is about 13 KB/s and peaks are a few times higher, so normal traffic, even a sale, never reaches it; a runaway logging loop does, and is cut off instead of overloading Loki.
- Per-stream rate limits, and a maximum line size of 64 KB (longer lines are truncated).
- The agent's disk queue is limited to 2 GB.
- The application log files are rotated at 100 MB × 5 files.

### 4.8 From collecting logs to analysing them

Collecting logs only helps someone who already knows where to look. Analysis means the system **tells us** when something is wrong, and shows trends we didn't ask about.

#### Alerting: yes

Log alerts cover what metrics (Task 2) and traces (Task 3) can't see: specific error signatures, security events, platform events and missing logs. They don't duplicate metric alerts on rates and latency. Rules run in the Loki ruler and go to the Task 2 Alertmanager with the Task 2 severity levels.

| Alert | Condition (LogQL, simplified) | Severity | Who gets it |
| --- | --- | --- | --- |
| `MessageLostRisk` | Any `event="message_publish_failed"` or `message_dead_lettered` in CRM API / MES API | **Critical** | On-call. The alert lists the `order_id`s and links to their traces |
| `ServiceCrashed` | Any `level="FATAL"`, or `OutOfMemoryError` / unhandled-exception lines | **Critical** | On-call |
| `RabbitMQResourceAlarm` | Broker log "memory/disk alarm set" | **Critical** (publishers are blocked) | On-call, DevOps |
| `ErrorBurst` | ERROR lines per service in 5 min > 3× the same hour last week **and** > 20 | **Warning**; **Critical** if it lasts 15 min | Team channel / on-call |
| `NewErrorType` | A recording rule counts errors by `service` and `error_type` (exception class: a bounded set); a PromQL rule fires when a pair appears that has no data in the previous 14 days (`unless` with `max_over_time(...[14d] offset 1h)`) | **Info** | Ticket for the team |
| `DatabaseDeadlocks` | `deadlock detected` in PostgreSQL logs > 0 in 10 min | **Warning** | Team channel |
| `SharedTableSchemaChanged` | A DDL statement on the shared `orders` table in Shop DB | **Warning** | Team lead, both backend owners (P5) |
| `PartnerRequestsRejected` | Rejected requests for one `partner_id` > 10 in 15 min | **Business** | Sales manager of that partner: contact the partner before they complain |
| `LoginFailuresBurst` | Failed logins (sellers, operators, partner tokens) > 30 in 5 min | **Warning** (security) | DevOps, team lead |
| `PersonalDataMasked` | The Collector's masked-values counter grows | **Info** | Ticket for the team that owns the service |
| `LogsMissing` | Evaluated in the metrics storage, not in Loki: `log:lines:rate1m` (Section 4.8, anomalies) is zero for a service for 10 min while its Task 2 metrics show traffic, or the Collector's own metrics show refused log records | **Warning** | DevOps. **Inhibits** the log alerts above for that service while it lasts |

#### Anomaly detection: yes

Fixed thresholds miss things that are only unusual **compared with normal behaviour**, such as an order spike at night or a sudden silence. The approach is statistical and simple, because the team has no data scientist:

1. **Log-based metrics.** Loki **recording rules** turn log counts into metrics and write them to the Task 2 metrics storage, with bounded labels:
   - `log:orders_created:rate1m` by `source` (b2c / b2b);
   - `log:http_requests:rate1m` by `service`, `status_class`;
   - `log:errors:rate1m` by `service`;
   - `log:login_failures:rate1m` by `service`;
   - `log:partner_requests:rate1m` by `partner_id` (a bounded set);
   - `log:lines:rate1m` by `service` (log volume itself).
2. **Baselines** in PromQL: the average and standard deviation for the **same hour of the week** over the last 4 weeks. Traffic of a jewelry store depends on the time of day and the day of the week, so a plain average would raise alarms every morning.
3. **Anomaly rules:**

| Anomaly | Rule | Severity |
| --- | --- | --- |
| **Spike** in order creation: the example from the task, 4 orders a second suddenly become 10,000 | Rate > max(10 × baseline, 50/s) for 1 min, or z-score > 4 for 5 min | **Critical**: on-call and security |
| **Drop** in order creation | Zero `order_created` for 30 min in business hours while Shop API traffic is normal | **Critical + Business** |
| Traffic spike on one route or from one partner | z-score > 4 for 5 min | **Warning** |
| Log volume spike in one service | `log:lines` > 10 × baseline: a logging loop, or an attack causing errors | **Warning** |
| Error ratio anomaly | z-score > 4 on `log:errors` / `log:http_requests` | **Warning** |

**When the spike alert fires (the DDoS example):**
- The runbook first finds out **who** generates the orders, from the access logs. The query `topk(10, sum by (client_ip) (count_over_time({service_name="shop-api", log_type="access"} | json [5m])))` gives the top IP addresses; the same with user agent and `partner_id`.
- It then decides what the spike is:
  - **A planned campaign:** marked in advance with a Grafana annotation and a silence, so it doesn't page.
  - **A big partner batch:** one `partner_id`, within its quota.
  - **A bot or DDoS:** many IPs or one IP, the same user agent, orders created but never submitted and no 3D file uploaded.
- Response:
  - rate limits at the reverse proxy and later the API gateway (Task 1 I4);
  - a captcha on order creation;
  - blocking IP ranges;
  - the cloud provider's DDoS protection / WAF;
  - a clean-up job for fake `INITIATED` orders and their files.

**New error patterns.** Loki groups similar lines into patterns (Grafana's log pattern view). Once a week the team reviews the top new patterns and the top errors and turns them into backlog items. That habit, plus `NewErrorType`, catches slow-growing problems that no threshold would.

**Why no machine learning now.** Seasonal baselines and z-scores cover the cases above, and they are easy to explain and tune. If they produce too many false alarms after 2–3 months, ML-based detection can be evaluated (for example, OpenSearch Anomaly Detection on the same log-based metrics). It isn't worth the effort before then.

#### Avoiding alert noise

- `LogsMissing` inhibits log alerts for a service whose logs aren't arriving.
- Thresholds start conservative and are tuned for 2–4 weeks on release and the prod baseline (Task 2 §4).
- Planned campaigns and releases are annotated and silenced in advance.
- Every alert has a runbook link and a dashboard link. An alert that nobody acts on twice is changed or removed.

### 4.9 Rollout and effort

| Wave | Work | Who | Effort (estimate) | Done when |
| --- | --- | --- | --- | --- |
| 0 | Loki, buckets, tenants and the Collector logs pipeline as code (Terraform); Grafana data sources and organisations; agent package for VMs. Agree the field list (1.3), event list (1.4), levels (1.5) and masking rules (4.6). | DevOps; team lead | 1 sprint (shared with Task 3 phase 1) | A test line from release is visible in Grafana |
| 1 | CRM API: JSON logging, MDC, events 4–5, 9–10, 12–20, audit. MES API: Serilog JSON, events 4, 6–8, 11, 14–17, 19–20, audit. RabbitMQ JSON logs. Alerts `MessageLostRisk`, `ServiceCrashed`, `RabbitMQResourceAlarm`, `ErrorBurst`, `LogsMissing`. | Java engineer; C# developer; DevOps | 1 sprint (in parallel with Task 3 phase 2) | Support finds every log line of a B2B order by `order_id` and opens its trace |
| 2 | Shop API: events 1–4, 16–17, 19–21 (access log, customer logins); PostgreSQL logs through the exporter; recording rules and anomaly rules; Partner requests and Errors dashboards | Java engineer; DevOps | 1 sprint | The order spike and drop rules are active in prod |
| 3 | Web server and S3 access logs; security alerts; the personal-data test in release; weekly error review | DevOps; QA | 0.5 sprint | Metrics in Section 2.3 have a baseline |

### 4.10 Limitations

| Case | Limitation | What we do |
| --- | --- | --- |
| Purchased MES code | Logging calls deep inside vendor code can't be changed cheaply | Log at the boundaries we own: HTTP, messages, calculation start/end, DB writes. Ask the vendor for structured logging. |
| Browser errors | No logs from the customer's browser yet | Later: a separate public endpoint with rate limits and an allowlist of fields, or a ready-made error tracker |
| Full-text search over months | Loki scans chunks, so a broad text search over 90 days is slow | Always narrow by labels and time; use `order_id` / `trace_id`; keep long-term business history in the status history (Task 1 I1) |
| Logs are not a source of truth | Lines can be dropped under overload | Order status lives in the databases; audit uses a separate, protected tenant; dropped lines are counted |

---

## 5. Additional task: criteria for choosing the log technology

### 5.1 Comparison

The company context that drives the criteria:
- one DevOps engineer;
- the infrastructure is in Yandex Cloud;
- Grafana, Tempo, Prometheus-compatible metrics and Alertmanager were already chosen in Tasks 2 and 3;
- moderate log volume (~1 GB/day);
- vendor support from Western companies isn't available in Russia.

| Criterion | ELK (Elasticsearch, Logstash, Kibana) | OpenSearch | Splunk | Grafana Loki | Yandex Cloud Logging |
| --- | --- | --- | --- | --- | --- |
| **1. Licence** | Elastic License 2.0 / SSPL; AGPLv3 added as an option in 2024. Advanced features (machine learning, field-level security) are paid. | Apache License 2.0, all features free | Proprietary, paid by data volume or compute | AGPLv3: free to run internally, including modified versions | Proprietary managed service, pay per use |
| **2. Availability in Russia and support** | Elastic announced in 2022 that it stopped business in Russia: no subscription, so no paid features or support. Official downloads may be blocked; images have to be mirrored. | Open source, no restrictions. Offered as a **managed service in Yandex Cloud**. | Splunk suspended sales and support in Russia in 2022: a licence can't be bought. **Knock-out.** | Open source, no restrictions; images mirrored to the company registry. Community support only. | Available; Russian provider; support under the cloud contract |
| **3. Operational effort** for one DevOps engineer | High: JVM heap tuning, shards, mappings, index lifecycle, cluster upgrades; Logstash is a separate heavy service | Self-hosted: as high as ELK. **Managed in Yandex Cloud: medium**, but index templates, mappings and ISM policies are still ours. | High (self-hosted only, since the cloud version is unavailable) | **Low to medium:** a single binary at our volume; state is in object storage; few settings | **Lowest:** nothing to run |
| **4. Cost** (storage and compute at our volume) | High: a full-text index on SSD, often bigger than the raw data, plus replicas; RAM-hungry | Medium to high: same index model; managed hosts on SSD | Highest: licence per GB ingested | **Lowest:** only labels are indexed; compressed chunks on cheap object storage; one small VM | Medium: pay per GB written and stored; no servers |
| **5. Search and analysis** | **Excellent:** full-text search, aggregations, KQL, Kibana visualisations | **Excellent:** the same, plus SQL and PPL | **Excellent:** SPL, the strongest analysis language | **Good for our use:** fast by labels and IDs (`order_id`, `trace_id`); slower for broad full-text search over long periods; metric queries from logs | **Basic:** filters by fields and text; limited aggregation |
| **6. Integration with our stack** (Grafana, Tempo, OpenTelemetry, Alertmanager) | Medium: a Grafana data source exists, but alerting and the main UI are in Kibana, a second tool | Medium: a Grafana plugin; OpenTelemetry exporter; alerting is its own plugin and UI, not Alertmanager | Low: its own UI and alerting; Grafana only through a paid plugin | **Native:** same vendor as Grafana and Tempo; one-click log ↔ trace links; rules go to the same Alertmanager; native OTLP ingestion | Low: built for the Yandex Cloud console; Grafana and Alertmanager need extra integration |
| **7. Alerting and anomaly detection** | Kibana alert rules are free, but notifications to email, chat or webhooks need a paid tier; **ML anomaly detection is paid**. Neither can be bought here. | Alerting and **Anomaly Detection plugins free** (Random Cut Forest) | Excellent: alerts plus the ML toolkit | Alerting through the ruler → Alertmanager; anomaly detection **only as rules** (recording rules + PromQL statistics), no built-in ML | Limited; alerting through other cloud services |
| **8. Access control** (free) | RBAC and TLS free; field- and document-level security paid | RBAC, field- and document-level security, audit log, all free (Security plugin) | Full RBAC | Tenants only; no built-in authentication (a proxy is needed); per-user access through Grafana organisations | IAM roles per log group |

### 5.2 Scoring

"Availability and licence" (criteria 1–2) is a **knock-out**:
- **Splunk** fails it.
- **ELK** passes only with its free tier, without support. It still has ELK's full operational cost and its main advantages are out of reach, so it is scored but not recommended.

The other criteria are weighted by what matters most for this team.

| Criterion | Weight | ELK (free tier) | OpenSearch (managed) | Grafana Loki | Yandex Cloud Logging |
| --- | --- | --- | --- | --- | --- |
| Operational effort | 25% | 2 | 4 | 4 | 5 |
| Integration with the stack | 20% | 3 | 3 | 5 | 2 |
| Cost | 15% | 2 | 3 | 5 | 4 |
| Search and analysis | 15% | 5 | 5 | 3 | 2 |
| Alerting and anomalies | 15% | 2 | 4 | 4 | 2 |
| Access control | 10% | 3 | 5 | 3 | 4 |
| **Weighted score** (out of 5) | 100% | **2.75** | **3.90** | **4.10** | **3.25** |

### 5.3 Decision

**Grafana Loki.**

**Pros:**
- It fits the stack already chosen. Grafana, Tempo and Alertmanager give one UI, one alerting path and one-click links between logs, traces and metrics. Support learns one tool.
- It is the cheapest to store and the simplest to run for one DevOps engineer: object storage and a single binary.
- Our main question, "everything about order X / trace Y", is exactly what Loki is fast at.
- It is open source with no sales restrictions.

**Cons, and how we handle them:**

| Con | How we handle it |
| --- | --- |
| Weaker broad full-text search | Every line carries IDs; queries are narrowed by labels and time |
| No built-in ML | Statistical rules (Section 4.8) |
| No built-in authentication or per-user access | Tenants, the proxy and Grafana organisations (Section 4.6) |
| Label discipline is required | Bounded labels only; IDs in structured metadata |

**OpenSearch (managed in Yandex Cloud) is a close second.** It wins on search, free anomaly detection and access control, but it means a second UI and a second alerting system, and higher cost.

The choice is reversible:
- Services write plain JSON files, and the OpenTelemetry Collector decides where logs go.
- Switching to OpenSearch means changing the exporter, not the services.
- We reconsider if broad full-text analysis or security analytics (SIEM-like use) becomes a main need, or if the statistical anomaly rules prove insufficient.
