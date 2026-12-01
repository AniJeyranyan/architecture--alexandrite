# Monitoring Selection and Setup in the System

*Technical document. Scope: Online store (Internet Shop + Shop API), CRM (CRM + CRM API), MES (MES + MES API), Shop DB, MES DB, RabbitMQ, S3 3D-files storage, the B2B partner API (MES API). Authentication and authorization are out of scope.*

## 0. Current state in brief

| Area | What exists today | Gap |
| --- | --- | --- |
| Website analytics | Yandex Metrica on the Internet Shop | Sees only browser traffic of B2C customers. B2B partners call the **MES API directly**, so their orders are invisible. Metrica knows nothing about what happens after "Place order". |
| Backends (Shop API, CRM API, MES API) | No metrics, no alerts described | Nobody knows the request rate, error rate or latency of any API. |
| RabbitMQ (CRM ⇄ MES) | Self-built integration, no visibility | Nobody knows whether messages are stuck, rejected or lost — and the order is created in the CRM *only* from a MES message for B2B orders. |
| Databases (Shop DB, MES DB) | Yandex Cloud managed PostgreSQL, one instance each | Cloud collects basic host metrics, but nobody watches them or alerts on them. |
| Infrastructure | One VM per application, single instance | No CPU / memory / disk alerts; a single overloaded instance means downtime. |
| Order flow | 10 statuses spread across 3 systems | No way to see how many orders sit in each status and for how long — the exact thing customers complain about. |

Analysing the C4 diagram, the points where an order can get **stuck or lost** are:

1. Shop API → Shop DB (`SUBMITTED`) → CRM API → RabbitMQ → MES API — the hand-over path of a B2C order from the shop to the MES.
2. MES API price calculation (2–3 min average, up to 30 min, CPU-heavy, shared by B2C and B2B).
3. RabbitMQ topics between MES API and CRM API (both directions: `PRICE_CALCULATED`, `MANUFACTURING_APPROVED`, manufacturing statuses, B2B order creation).
4. MES operator dashboard (MES API → MES DB): slow loading, operators may miss new orders.
5. Shipping → `CLOSED` in the CRM (message from the shipping company or manual).

Monitoring must cover every one of these points, not only the HTTP layer.

## 1. Motivation

### 1.1 Why we need monitoring

The company is losing money now, and we can't explain why with data:

- **Customers complain about overdue orders** (promised 3 weeks, waiting for months), while production says it has spare capacity (it could handle twice the load). So orders are most likely stuck *between* systems or in the price calculation. Today we can't say where, how many, or since when.
- **B2B partners report every day that they haven't received their orders.** Several large contracts have already been lost. We find out about problems from angry partners, not from our own systems.
- **MES operators complain that the home page (dashboard) loads slowly.** Their pay depends on taking new orders quickly. We don't know how slow it is, which query is slow, or whether it gets worse as the number of orders grows.
- **Load grows by about +100 orders every month**, and B2B traffic has been added on top of that. Every application and database runs as a single instance, and we don't know how close any of them is to its limit.
- **Releases are delayed** because of bugs found late. Without metrics we can't tell whether a release made things better or worse in prod.

### 1.2 What monitoring gives the company

| Business benefit | How monitoring delivers it |
| --- | --- |
| Fewer lost and overdue orders | Order-flow metrics (orders per status, time in status, dead letters) show stuck orders within minutes, so the team fixes them before the customer calls. |
| Keep and win B2B contracts | Per-partner request, error and latency metrics on the MES API. We can prove availability to partners, agree on an SLA, and see problems before they do. |
| Faster incident resolution | RED + USE dashboards point to the failing component (API, queue, DB, VM) instead of guessing. Shorter time to detect (MTTD) and time to recover (MTTR). |
| Better operator productivity | Dashboard latency metrics give a baseline for the MES dashboard fixes (Task 1, initiative I3) and confirm that they work. |
| Planned instead of emergency scaling | Saturation trends (CPU, memory, connections, queue depth, disk) show *when* each component hits its limit at the current +100 orders/month growth. |
| Data-driven priorities | Every initiative from Task 1 gets a measurable "before / after". The business sees what it paid for. |
| Safer releases | Comparing error rate and latency before and after each deploy catches bad releases quickly. |

### 1.3 Is it worth the team's time?

- **Cost:** the stack below is open source or cloud-managed. The main cost is team time — roughly one DevOps engineer for the infrastructure part plus a share of each developer's time for instrumentation (Section 4). This is an estimate to be refined during sprint planning.
- **Benefit:** a single lost large B2B contract is very likely to cost more than the whole monitoring setup, and the company has already lost several. Without monitoring, every other improvement (Task 1) is done blind and can't be proven to the business.
- **Yandex Metrica is not replaced.** It stays as the product-analytics tool for the website. Monitoring covers what Metrica can't see: the backend, the integrations, the B2B channel and the order life cycle.

## 2. Choosing a monitoring approach

No single approach fits all parts of the system, so we combine them:

| Part of the system | Approach | Why |
| --- | --- | --- |
| **Shop API, CRM API** (request-driven services) | **RED** — Rate, Errors, Duration | These services serve HTTP requests. What matters to their users is how many requests succeed and how fast. RED gives exactly that with three metrics per endpoint. |
| **MES API** (operator UI + public B2B API + CPU-heavy price calculation) | **Four Golden Signals** — Latency, Traffic, Errors, Saturation | It is the most critical and most loaded component: the public entry point for partners and the place of the long price calculation. RED alone isn't enough — we must also watch its **saturation** (CPU, calculation backlog), because the calculation can exhaust the single instance. |
| **VMs, Shop DB, MES DB, S3** (resources) | **USE** — Utilization, Saturation, Errors | These are resources, not services. The questions are "how full is it?", "is work waiting?", "are there errors?" — which is what USE answers. |
| **RabbitMQ** | **USE** applied to queues | Utilization = messages in flight and consumer usage; Saturation = queue depth, publisher blocking; Errors = dead letters, unroutable messages. |
| **Frontends** (Internet Shop, CRM, MES SPAs) | Not RED/USE — **Yandex Metrica** (Internet Shop, stays as is) + **real user monitoring** of page load time for the MES dashboard | The SPAs run in the users' browsers; their backend side is already covered by RED on the APIs. Only the MES dashboard has a known frontend complaint, so it gets page-load monitoring. |
| **Order life cycle** (cross-system) | **Business metrics** (in addition to the above) | None of the three methods answers "where is order #123 and how long has it been there?". This is the main business complaint, so we add dedicated order-flow metrics (Section 3.2). |

Common labels for **all** metrics: `env` (dev / release / prod), `service` (shop-api, crm-api, mes-api, …), `instance` (host). App metrics also carry `version` (build version) so we can compare metrics before and after a release.

**Label rule:** a label must have a **bounded** set of values. Never use raw URLs, order IDs or customer IDs as labels: every unique value creates a new time series and can overload the time-series DB. Per-order and per-customer detail goes into logs and traces, not metrics.

## 3. Metrics

### 3.1 Metrics from the given list

All three APIs use one HTTP request metric (a counter + latency histogram, e.g. `http_server_requests_seconds` in Spring Boot Micrometer / `http.server.request.duration` in .NET OpenTelemetry). Several items from the list ("RPS", "number of HTTP 200", "number of HTTP 500", "latency") are views of this one metric with different labels, so they cost almost nothing extra.

Common HTTP labels used below: `method`, `route` (route **template**, e.g. `/orders/{id}`, not the raw URL), `status_class` (2xx / 4xx / 5xx), plus `env`, `service`, `instance`, `version`.

Every metric selected below **needs labels** (at least the common `env`, `service`, `instance`); the last column lists which ones. A "—" means the metric is not tracked.

| # | Metric | Track? | Why | Labels needed (which) |
| --- | --- | --- | --- | --- |
| 1 | Number of dead-letter-exchange letters in RabbitMQ | **Yes — critical** | Every dead letter is a status update or B2B order that didn't reach its consumer, i.e. a potentially lost or stuck order — the main business complaint. Any growth must trigger an alert. | `queue` (original queue), `dlq`, `reason` (`rejected` / `expired` / `maxlen`, from the `x-death` header), `env` |
| 2 | Number of messages in flight in RabbitMQ | **Yes** | Messages delivered but not acknowledged. Growth means the consumer (CRM API or MES API) is slow, stuck or crashing — orders stop moving between systems. | `queue`, `consumer_service` (crm-api / mes-api), `env` |
| 3 | RPS for Internet Shop API | **Yes** | RED Rate. Shows B2C load, growth trend for capacity planning, sudden drops (= outage) and spikes. | `method`, `route`, `status_class` |
| 4 | RPS for CRM API | **Yes** | RED Rate for sellers' work. Lower priority than shop/MES, but needed to tell "no traffic" from "API is down". | `method`, `route`, `status_class` |
| 5 | RPS for MES API | **Yes — critical** | Golden signal Traffic. Shows the load from operators and from B2B partners, which share one instance. | `method`, `route`, `status_class`, `client_type` (operator-ui / b2b) |
| 6 | RPS per user for Internet Shop API | **No** (as a metric) | Thousands of customers + anonymous visitors → unbounded label cardinality. Per-user analysis goes to access logs; abuse protection goes to a rate limiter. | — |
| 7 | RPS per user for CRM API | **No** | Small, known number of sellers; no business problem related to individual sellers' load. Access logs are enough. | — |
| 8 | RPS per user for MES API | **Yes — for B2B partners only** | Partners are a bounded set (tens of companies). Per-partner traffic shows who generates the load, supports quotas / rate limits (Task 1, I4) and helps answer "partner X says they didn't get their order". Operators are not tracked per user (logs instead). | `partner_id` (bounded), `route`, `status_class` |
| 9 | CPU % for Shop API | **Yes** | USE Utilization of the single VM. Needed for capacity planning with +100 orders/month. | `instance`, `service`, `env` |
| 10 | CPU % for CRM API | **Yes** | Same as above. | `instance`, `service`, `env` |
| 11 | CPU % for MES API | **Yes — critical** | Price calculation (2–3 min on average, up to 30 min per model) is CPU-heavy and runs on the same instance that serves operators and partners. High CPU here directly causes slow dashboards and delayed prices. | `instance`, `service`, `env` |
| 12 | Memory utilisation for Shop API | **Yes** | USE Utilization; catches leaks and out-of-memory restarts. For the JVM, also heap after GC. | `instance`, `service`, `env`, `area` (heap / non-heap) |
| 13 | Memory utilisation for CRM API | **Yes** | Same as above. | `instance`, `service`, `env`, `area` (heap / non-heap) |
| 14 | Memory utilisation for MES API | **Yes** | Large 3D models are loaded into memory for the calculation; an out-of-memory crash would lose the in-progress calculations. | `instance`, `service`, `env`, `gc_generation` (.NET GC heap) |
| 15 | Memory utilisation for Shop DB instance | **Yes** | The Shop DB is shared by Shop API **and** CRM API on one instance. Memory pressure means more disk reads and slower queries for both. | `db_instance`, `env` |
| 16 | Memory utilisation for MES DB instance | **Yes** | The dashboard queries hit the MES DB; memory pressure is a possible cause of slow dashboard loading. | `db_instance`, `env` |
| 17 | Number of connections for Shop DB instance | **Yes — critical** | Two applications share one DB. Running out of connections takes down both the shop and the CRM. | `db_instance`, `database`, `application` (via `application_name`: shop-api / crm-api), `state` (active / idle / idle in transaction) |
| 18 | Number of connections for MES DB instance | **Yes** | Saturation of the MES DB; slow dashboard queries hold connections longer. | `db_instance`, `database`, `application`, `state` |
| 19 | Response time (latency) for Shop API | **Yes** | RED Duration. Slow checkout and upload loses customers. Tracked as a histogram (p50 / p95 / p99), not an average. | `method`, `route`, `status_class` |
| 20 | Response time (latency) for CRM API | **Yes** | RED Duration for sellers. | `method`, `route`, `status_class` |
| 21 | Response time (latency) for MES API | **Yes — critical** | Golden signal Latency. Directly measures the operators' "dashboard loads slowly" complaint and the B2B partners' experience. | `method`, `route`, `status_class`, `client_type` |
| 22 | Size of S3 storage | **Yes** (low frequency, daily) | Grows with every uploaded/generated 3D model. Needed for cost and capacity planning and to decide on a retention/archiving policy. | `bucket`, `prefix` (uploaded / configurator), `env` |
| 23 | Size of Shop DB instance | **Yes** (low frequency) | Disk exhaustion stops writes = no new orders. Growth trend for planning. | `db_instance`, `database`, `table` (top N largest tables only) |
| 24 | Size of MES DB instance | **Yes** (low frequency) | Same as above. The growth of the `orders` table is also linked to the slow dashboard. | `db_instance`, `database`, `table` (top N largest tables only) |
| 25 | Number of HTTP 200 for Shop API | **Yes** — as `status_class="2xx"` of the request metric | Needed to calculate the success ratio (2xx / all) used in SLOs and alerts. A drop in 2xx with stable traffic = problem. Not a separate metric. | same as #3 |
| 26 | Number of HTTP 200 for CRM API | **Yes** — as `status_class="2xx"` | Same as above. | same as #4 |
| 27 | Number of HTTP 200 for MES API | **Yes** — as `status_class="2xx"` | Same; per partner it shows successfully accepted B2B requests. | same as #5, plus `partner_id` |
| 28 | Number of HTTP 500 for Shop API | **Yes — alert** | RED Errors. Every 5xx on checkout/upload can be a lost order. | `method`, `route`, `status_code` (500 / 502 / 503 / 504) |
| 29 | Number of HTTP 500 for CRM API | **Yes — alert** | RED Errors for sellers. | `method`, `route`, `status_code` |
| 30 | Number of HTTP 500 for MES API | **Yes — alert** | Golden signal Errors; 5xx to partners = "we didn't get the order" complaints. | `method`, `route`, `status_code`, `client_type`, `partner_id` |
| 31 | Number of HTTP 500 for Shop API *(duplicate of #28 in the given list)* | — | Covered by #28. | — |
| 32 | Number of simultaneous sessions for Shop API | **Yes** | Number of active customers at the same time; shows peak hours and helps size the instance. Measured as active server sessions, or, if the API is stateless, as unique session tokens seen in the last 5 minutes. | `auth` (authenticated / anonymous) |
| 33 | Number of simultaneous sessions for CRM API | **No** | Bounded by the number of sellers; doesn't explain any current problem. | — |
| 34 | Number of simultaneous sessions for MES API | **No** (for now) | Operators are a known, bounded group; B2B calls are stateless. Re-evaluate when dashboard push (WebSocket/SSE, Task 1 I5) is introduced — then track open connections. | — |
| 35 | KB transferred (received) for Shop API | **Yes** | 3D model files are uploaded through the Shop API. Large uploads load the single instance and the network; also a basis for deciding on direct-to-S3 upload (Task 1, I10). Tracked as a request-size histogram. | `route` |
| 36 | KB transferred (received) for CRM API | **No** | Small form/JSON requests; no related problem. | — |
| 37 | KB transferred (received) for MES API | **Yes** | B2B partners send their requests for price calculation (including the 3D model data) directly to the MES API; large payloads mean heavy models, longer calculations and more load. | `route`, `partner_id` |
| 38 | KB provided (sent) for Shop API | **No** | No current problem related to outgoing traffic; total egress cost is visible in cloud billing. | — |
| 39 | KB provided (sent) for CRM API | **No** | Same as above. | — |
| 40 | KB provided (sent) for MES API | **Yes** | Response size of the operator dashboard endpoint. The dashboard "used to show all orders" — oversized responses are a likely cause of slow loading, and this metric shows whether pagination actually reduced them. | `route` |

### 3.2 Additional metrics (not in the given list)

#### Business / order-flow metrics — the most important addition

These answer "where are the orders and how long have they been there", which is the core complaint.

| Metric | Why | Labels |
| --- | --- | --- |
| `orders_created_total` | Incoming orders by channel. Shows growth and whether B2B orders really reach the CRM (compare MES-accepted vs CRM-created). | `channel` (b2c / b2b), `system` (shop / mes / crm), `partner_id` (b2b only) |
| `order_status_transitions_total` | Counter of every status change; a sudden stop of a transition (e.g. no `SUBMITTED → PRICE_CALCULATED` for 30 min) means the flow is broken. | `from_status`, `to_status`, `system`, `channel` |
| `orders_in_status` (gauge) | How many orders currently sit in each status — the "pipeline" view for the business. | `status`, `channel`, `system` |
| `order_oldest_age_in_status_seconds` (gauge) | Age of the oldest order in each status. The main "stuck order" alarm. | `status`, `channel` |
| `order_time_in_status_seconds` (histogram) | How long orders spend in each status; shows the bottleneck stage. | `status`, `channel` |
| `order_lead_time_seconds` (histogram) | `SUBMITTED` → `SHIPPED` time compared with the promised 3 weeks. Business KPI. | `channel` |
| `orders_sla_breached_total` | Orders that exceeded the promised time; for the PM and sales managers. | `channel`, `status` (where it was stuck) |
| `orders_status_mismatch` (gauge) | Result of a reconciliation job: orders whose status in Shop DB and MES DB disagree = lost messages. | `mismatch_type` (missing_in_mes / missing_in_crm / status_differs) |

#### Price calculation (MES API)

| Metric | Why | Labels |
| --- | --- | --- |
| `price_calculation_duration_seconds` (histogram) | Real distribution of the 2–3 min / 30 min calculation; detects regressions. | `channel`, `complexity` (polygon-count bucket: small / medium / large) |
| `price_calculation_wait_seconds` (histogram) | Time between order submission and start of calculation — shows if calculations are queuing up. | `channel` |
| `price_calculations_in_progress` (gauge) | Saturation of the calculation capacity. | `channel` |
| `price_calculations_failed_total` | Failed calculations = orders that never get a price. | `channel`, `reason` (bounded list: invalid_model / timeout / internal) |

#### RabbitMQ (besides #1 and #2)

| Metric | Why | Labels |
| --- | --- | --- |
| Queue depth (messages ready) | Saturation: messages waiting for a consumer. | `queue` |
| Publish / deliver / ack rates | Rate of the integration; publish > ack for a long time = backlog. | `queue`, `exchange` |
| Consumer count per queue | `0` consumers = nobody processes orders. Critical alert. | `queue` |
| Unroutable / returned messages, publisher nacks | Messages that never reached a queue are lost silently. | `exchange` |
| Node memory / disk alarms, file descriptors | When an alarm fires, RabbitMQ blocks all publishers — the whole integration stops. | `node` |

#### Databases (besides the listed ones)

| Metric | Why | Labels |
| --- | --- | --- |
| DB CPU %, disk IOPS, disk used % | USE for the DB host; the list covers memory but not CPU and disk. | `db_instance` |
| Query latency / slow queries (from `pg_stat_statements`) | Finds the exact slow dashboard query in the MES DB. | `db_instance`, `query_id` (top N only) |
| Locks / deadlocks, long-running transactions | Two apps write to the Shop DB; locks cause timeouts. | `db_instance`, `database` |
| Cache hit ratio | Low ratio = memory too small for the working set. | `db_instance` |

#### Application runtime

| Metric | Why | Labels |
| --- | --- | --- |
| DB connection pool (HikariCP / Npgsql): active, idle, pending | App-side saturation; requests waiting for a connection. | `service`, `pool` |
| HTTP worker threads busy / .NET thread-pool queue length | App-side saturation before CPU is maxed out. | `service` |
| GC pause time | Long pauses look like latency spikes. | `service`, `gc` |
| Outbound HTTP calls (e.g. B2B webhooks after Task 1 I4) | Rate / errors / latency of calls to external systems. | `target`, `status_class` |

#### Availability and frontend

| Metric | Why | Labels |
| --- | --- | --- |
| Synthetic checks (blackbox probe success, response time) | Checks from outside that the shop, CRM, MES and the public B2B API respond — like a customer or partner would. | `target`, `probe_location` |
| TLS certificate expiry (days left) | An expired certificate breaks the B2B API for all partners at once. | `target` |
| MES dashboard page load time (real user monitoring) | Measures what operators actually feel, including frontend rendering. | `page` |
| Build info (`app_build_info{version}`) | Deploy markers on dashboards; links metric changes to releases. | `service`, `version` |

## 4. Action plan (draft technical specification)

### Tooling decision

| Need | Choice | Why |
| --- | --- | --- |
| Time-series DB | Prometheus-compatible: the **managed Prometheus service in Yandex Monitoring** (preferred) or self-hosted **VictoriaMetrics** on a separate VM | Prometheus format is supported natively by Spring Boot (Micrometer), .NET (OpenTelemetry / prometheus-net) and RabbitMQ. Managed is preferred because the company has only one DevOps engineer. |
| Managed DB / S3 / VM host metrics | **Yandex Monitoring** (already collected by the cloud for managed PostgreSQL and Object Storage) | No extra agents; shown in the same Grafana. |
| Dashboards | **Grafana** | One place for app, infra, RabbitMQ and business dashboards; works with both data sources. |
| Alerting | **Alertmanager** (or Grafana alerting) → task tracker, email/messenger, on-call phone calls | Routing by severity (Section 5). |
| Later: logs and traces | Centralised logs (Loki or Yandex Cloud Logging) + **OpenTelemetry** tracing | Needed to follow a single order across Shop → CRM → RabbitMQ → MES. Planned after metrics (Task 1, I6). |

### Tasks

**Phase 0 — Agreements (team lead, PM, architect)**

1. Agree with the business on target values (SLOs) for: B2B API availability and latency, price calculation time, maximum time in each order status, end-to-end lead time (promise: 3 weeks).
2. Approve the metric naming convention and the allowed label list (Section 2). Forbid high-cardinality labels (order ID, customer ID, raw URL).
3. Decide on alert severities, notification channels and the on-call rota (Section 5).

**Phase 1 — Monitoring infrastructure (DevOps)**

4. Create a time-series DB instance (managed Prometheus in Yandex Monitoring, or VictoriaMetrics on a dedicated VM). Configure retention (e.g. raw data for ~30 days, downsampled data for ~1 year to see growth trends — values to be confirmed).
5. Deploy Grafana on a separate VM (or as a managed service if available); connect the TSDB and Yandex Monitoring data sources. Set up access for the team and read-only access for the PM.
6. Deploy Alertmanager; configure routes to the task tracker, email/messenger and the on-call phone-call service.
7. Install `node_exporter` on every application VM (Shop API, CRM API, MES API) in **prod** and **release** (dev: minimal set).
8. Enable the `rabbitmq_prometheus` plugin on RabbitMQ; configure a dead-letter exchange and a DLQ for every business queue if not done yet (together with Task 1, I1).
9. Connect managed PostgreSQL metrics (Shop DB, MES DB) from Yandex Monitoring; enable `pg_stat_statements`; add `postgres_exporter` if more detailed metrics are needed. Set `application_name` in every app's DB connection string.
10. Collect S3 bucket size metrics (Yandex Monitoring / daily job).
11. Set up synthetic checks (blackbox probes) for the shop, CRM, MES and the public B2B API endpoints, including TLS certificate expiry.
12. Describe all of the above as code (Terraform / Ansible) so release and prod are configured the same way.

**Phase 2 — Application instrumentation (developers)**

13. **Shop API, CRM API (Java engineers):** enable Spring Boot Actuator + Micrometer Prometheus registry; expose `/actuator/prometheus` (internal network only); enable latency histograms; make sure the `uri` label is the route template; add `env`, `service`, `version` common tags; HikariCP pool metrics.
14. **MES API (C# developer):** add OpenTelemetry .NET metrics (or prometheus-net) with a Prometheus endpoint; HTTP metrics with `route`, `client_type`, `partner_id`; runtime metrics (GC, thread pool, connection pool).
15. **MES API:** add the price calculation metrics (duration, wait, in progress, failures) with the `complexity` bucket.
16. **Frontends (Vue engineers):** add real user monitoring for the MES dashboard page load time (the engineer who partly knows React).

**Phase 3 — Business / order-flow metrics (Java + C# developers)**

17. Emit `order_status_transitions_total` and `orders_created_total` in every place where a status changes (Shop API, CRM API, MES API).
18. Create a small "order metrics" exporter job that runs read-only, indexed queries every 1–5 minutes against Shop DB and MES DB and exposes `orders_in_status` and `order_oldest_age_in_status_seconds`. Keep the queries cheap — each DB has only one instance (move to a read replica when it appears, Task 1 I5).
19. Add a reconciliation job comparing order statuses in Shop DB vs MES DB → `orders_status_mismatch`.
20. Add a small DLQ inspector that reads the `x-death` header and exposes dead letters by `queue` and `reason`, logs the order IDs, and moves the messages to a parking-lot queue so they can be replayed after the fix (nothing is deleted).

**Phase 4 — Dashboards (DevOps + developers)**

21. Per-service RED / golden-signal dashboards: Shop API, CRM API, MES API (with a B2B partners view by `partner_id`).
22. Infrastructure USE dashboard: VMs, Shop DB, MES DB, S3.
23. RabbitMQ dashboard: queues, in flight, consumers, DLQ.
24. **Order flow dashboard for the business:** orders per status, oldest order per status, time in status, lead time vs 3-week promise, SLA breaches, B2C vs B2B. Shared with the PM and sales managers.
25. Add deploy annotations (from CI/CD) to all dashboards.

**Phase 5 — Alerting and operations (team lead, DevOps, QA)**

26. Implement the alert rules from Section 5 with severities; every alert gets a short runbook ("what it means, what to check, how to fix").
27. QA verifies the alerts in the **release** environment (e.g. stop a consumer, fill a queue) before enabling them in prod.
28. Start the on-call rota; review alerts after 2–4 weeks: remove noisy ones, tune thresholds based on the collected baseline.
29. Add a "metrics and alerts" item to the definition of done for new features.

**Phase 6 — Next step (after metrics are in place)**

30. Centralised structured logs with `order_id` and a correlation ID passed through HTTP headers and RabbitMQ message headers.
31. Distributed tracing with OpenTelemetry across Shop API → CRM API → RabbitMQ → MES API.

## 5. Additional task: saturation indicators, thresholds and reactions

### 5.1 Severity levels and reactions

| Level | Meaning | Reaction |
| --- | --- | --- |
| **Info** | Trend worth knowing about | Shown on dashboards only; reviewed in the weekly ops review. |
| **Warning** | Will become a problem in hours or days | **Ticket is created automatically** in the task tracker and a message goes to the team channel; handled during working hours. |
| **Critical** | Customers / partners / operators are affected now, or will be within minutes | **On-call engineer is paged** (automatic phone call + messenger), ticket created; team lead informed if not acknowledged in 15 min. |
| **Business** | Orders are breaching the promised time | Email/message to the **PM and sales managers** with the list of affected orders so they can contact customers proactively; ticket for the team. |

Automatic scaling: today every application is a single VM, so "add capacity" is a manual action (vertical scale-up of the VM, or start an extra price calculation worker). Once applications run in instance groups / Kubernetes (Task 1, I8) and price calculation moves to queue-based workers (Task 1, I2), the same thresholds drive **autoscaling** instead of a page.

### 5.2 Saturation indicators

All thresholds are **starting values**. After 2–4 weeks of baseline data they must be adjusted to the real behaviour of each component.

| Indicator | Warning | Critical | Why this indicator and threshold | What happens when exceeded |
| --- | --- | --- | --- | --- |
| **CPU % of API VMs** (Shop, CRM, MES) | > 75% avg over 15 min | > 90% avg over 5 min | Single instance — no failover. 75% leaves headroom for spikes and GC; above 90% latency grows sharply. For the MES API, high CPU means the price calculation is starving operator and partner requests. | Warning: ticket "scale up / optimise". Critical: page on-call → scale the VM up; for MES, pause/limit heavy calculations. Later: autoscale. |
| **Memory of API VMs / JVM heap after GC** | > 80% | > 90%, or any out-of-memory restart | Above ~90% the risk of OOM kill and GC storms is high; an OOM in the MES API kills in-progress calculations. | Warning: ticket (check for leaks, size of loaded models). Critical: page; restart/scale up; capture heap dump. |
| **DB connections** (Shop DB, MES DB) | > 70% of `max_connections` | > 85%, or pool `pending` > 0 for 5 min | The Shop DB is shared by two apps: when connections run out, both the shop and the CRM fail at once. 70% gives time to react before the limit. | Warning: ticket (check pool sizes, long transactions). Critical: page; kill idle-in-transaction sessions, scale the DB instance; later add a connection pooler (PgBouncer). |
| **DB CPU / memory** | CPU > 75% over 15 min; cache hit ratio < 95% | CPU > 90% over 5 min | One instance handles all reads and writes. Sustained high CPU = slow queries everywhere (incl. the MES dashboard). | Warning: ticket (check top queries in `pg_stat_statements`, indexes). Critical: page; scale the managed DB up. |
| **Disk used** (DB, VMs) | > 75%, or forecast "full within 14 days" | > 90%, or forecast "full within 24 h" | Full disk = DB stops accepting writes = no new orders. The forecast handles the steady +100 orders/month growth. | Warning: ticket to increase the disk / archive old data. Critical: page; increase disk immediately. |
| **RabbitMQ queue depth (ready)** | Growing for 15 min **and** > 100 messages | > 1,000 messages, or growing continuously for 30 min | A growing queue means consumers can't keep up — statuses aren't delivered and orders "hang". The absolute numbers are a first guess and must be tuned to the real message volume after the baseline period; the "keeps growing" condition matters more than the number. | Warning: ticket; check consumer errors. Critical: page; restart/scale consumers. |
| **RabbitMQ consumers per business queue** | — | = 0 for 2 min | Nobody is processing the queue — the integration is fully down. | Critical: page immediately. |
| **RabbitMQ messages in flight (unacked)** | > 80% of (prefetch × consumers) for 15 min | Constantly at the prefetch limit for 30 min | Consumers have taken messages but aren't finishing them — they are stuck or too slow. | Warning: ticket. Critical: page; restart the stuck consumer. |
| **RabbitMQ memory / disk alarm** | Memory > 80% of the high watermark | Alarm raised | When the alarm is raised, RabbitMQ blocks **all** publishers — the whole CRM ⇄ MES integration stops. | Warning: ticket (drain queues, check for growth). Critical: page; free resources / scale the broker. |
| **Price calculation wait time** (MES) | p95 wait > 10 min | p95 wait > 30 min, or calculations in progress = max for 30 min | Average calculation takes 2–3 min; if an order waits longer than the calculation itself, calculations are queueing up and every new order (B2C and B2B) is delayed. 30 min equals the longest normal calculation. | Warning: ticket. Critical: page; add calculation capacity (after Task 1 I2: autoscale workers by queue length). |
| **HTTP worker threads / thread-pool queue** (APIs) | Busy threads > 80% of max for 10 min | 100% busy, or requests rejected | App-level saturation: requests wait before being processed even if CPU is fine (e.g. threads blocked on DB). | Warning: ticket. Critical: page; check DB and downstream calls. |
| **B2B partner traffic vs quota** (MES API; once quotas exist — Task 1, I4) | Partner > 80% of the agreed quota | Partner > 100% for 10 min (requests rejected with 429) | One partner flooding the API must not slow down everybody else (operators, other partners). | Warning: notify the account manager to talk to the partner. Critical: rate limiting enforces the quota; ticket + message to the partner. |
| **S3 storage size** | > 80% of the planned budget | — | No technical limit, but cost grows with every model. | Warning: ticket to review the retention / archiving policy. |

### 5.3 Other critical alerts (errors and latency, not saturation)

For completeness, these alerts are also configured:

- **Dead letters:** any new message in a DLQ → Warning (ticket with the order IDs); > 10 in 15 min → Critical (page). Each dead letter is a potentially lost order.
- **5xx error rate:** > 1% of requests over 5 min → Warning; > 5% → Critical. For the B2B API, the threshold is checked per `partner_id`.
- **Latency:** p95 above the agreed SLO for 10 min → Warning; p99 above 3× SLO → Critical. For the MES dashboard endpoint, the target comes from the operators' needs (e.g. p95 < 2 s — to be agreed).
- **Synthetic check failed** from 2 locations for 3 min → Critical.
- **TLS certificate** expires in < 21 days → Warning; < 7 days → Critical.
- **Stuck orders (Business level):** oldest order in a status older than the agreed limit (e.g. `SUBMITTED` without `PRICE_CALCULATED` > 1 h, since the longest normal calculation is 30 min) → message to the PM and sales managers + ticket.
- **Order status mismatch** between Shop DB and MES DB > 0 → ticket for investigation.
