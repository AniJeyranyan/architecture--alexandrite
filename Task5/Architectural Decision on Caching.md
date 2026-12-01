# Architectural Decision on Caching

| | |
| --- | --- |
| **Status** | Proposed |
| **Context** | MES is struggling. Operators complain that the MES home page (the list of orders in progress, grouped by status, with a status filter and pagination) loads slowly; the filter and pagination added by the team did not help. New clients (new markets and B2B partners) are unhappy with how long it takes to complete an order. Management asks for a fix. |
| **Decision** | **Server-side caching** in two places. (1) The MES home page order list is served from a **read model in Yandex Managed Service for Valkey** (Redis-compatible), kept up to date with the **Write-Through** pattern: every status change is written to MES DB and then, in the same operation, to the cache, by key. A reconciliation job every 60 s is the safety net. (2) Results of the 2–30 minute price calculation are reused by **3D model hash** with the **Cache-Aside** pattern, after we measure how often identical models are calculated. Client-side caching is limited to the MES static files. |
| **Related** | Task 1: P1–P4, P7, P9–P12, P15–P20, P26–P28; initiatives I2 (cache by model hash), I3 (dashboard quick fixes, atomic assignment), I5 (read model, push). Task 2: MES API latency metric (#21), alerting. Task 3: traces of MES API ⇄ MES DB. Task 4: logs (`order_id`, error events). |

Diagrams:

| # | Diagram | What it shows |
| --- | --- | --- |
| 1 | [C4 container diagram of the caching solution](diagrams/c4-caching-solution.drawio) ([PNG](diagrams/c4-caching-solution.png)) | Where the caches are; new and changed elements in **red** |
| 2 | [Sequence diagram, Solution 1](#35-sequence-diagram-reading-the-order-list-and-changing-a-status) ([PNG](diagrams/seq-solution-1-write-through.png)) | Reading the order list, two status changes, and the reconciliation, with every entity involved in caching |
| 3 | [Sequence diagram, Solution 2](#3132-solution-2-cache-aside-page-cache) ([PNG](diagrams/seq-solution-2-cache-aside.png)) | The alternative: Cache-Aside page cache with invalidation by key |

The sequence diagrams are written in Mermaid, so GitHub renders them directly in this document; a PNG of each is in `diagrams/`.

---

## 1. Analysis: which part of the system to cache

### 1.1 Where the time goes

**Complaint 1: the MES home page is slow.** The page shows active orders grouped by status. From the description and the Task 1 analysis:
- Most likely (Task 1, P15), every page load runs, for each status group, a page query plus a `COUNT(*)` on the `orders` table of MES DB. The source doesn't show the queries, so this is checked with the slow-query logs (Task 4) before the work starts. The table only grows, and `OFFSET` pagination gets slower with every page (P15). That is why the filter and pagination did not help: the work is in the database, not in the browser.
- The same single PostgreSQL instance also takes the writes from the price calculation and from status changes (P16), and the same MES API process runs the 2–30 minute calculation (P9).
- Operators' pay depends on taking the newest orders first, so they refresh the page all the time (P17). Load grows with the number of operators and their refresh rate, not with the number of orders.

The exact traffic isn't given, so here is an estimate with the same assumptions as Task 4: 30 operators refresh every ~5 s, which is about 6 page loads a second. With about 6 status groups and 2 queries each, that is **~70 heavy queries a second**. The same data changes rarely: with ~10,000 orders a month and ~6 status changes per order in MES, that is about **2,000 changes a day, on average 1–2 a minute** (more during B2B bursts). The page is read **hundreds of times between two changes**, and everyone reads the same data. That is the textbook case for a shared server-side cache.

**Complaint 2: orders take too long to complete.** The main causes are not about reading data (Task 1): lost messages between CRM and MES (P1–P4), the wait for the seller's approval (P7), and the calculation capacity (P9–P11). These are solved by I1, I2 and I4, not by a cache. Caching still helps in two concrete ways:
- **Calculation results.** A price calculation takes 2–3 minutes, up to 30. Some models are calculated more than once: partner retries after timeouts (P11, P12), the same catalog item ordered by several customers or partners, and configurator models assembled from the same ready-made elements. Reusing the result of an identical model turns minutes into seconds and frees calculation capacity for everyone else.
- **Operator pick-up time.** An order waits in `MANUFACTURING_APPROVED` until an operator sees and takes it. A fresh, fast list means it is taken sooner.

### 1.2 Candidates

| Element | Read / write profile | Freshness needed | Cache? | Why |
| --- | --- | --- | --- | --- |
| **MES home page: active orders grouped by status, with counters** | ~6 page loads/s, same data for all operators; 1–2 changes a minute | High: a new order must appear within seconds, it decides who gets paid | **Yes, cache 1** | The main complaint. High read/write ratio, shared data, expensive query |
| **Price calculation result for a 3D model** | Each calculation costs 2–30 min of CPU; the result for the same file and the same algorithm never changes | Exact: the result must belong to exactly this model and algorithm version | **Yes, cache 2** (after measuring duplicates, 3.6) | Turns a repeated 2–30 min calculation into a lookup |
| "Take order" (assign to an operator) | Write | Must be exact | **No** | Correctness: decided only by an atomic `UPDATE … WHERE status = 'MANUFACTURING_APPROVED'` in MES DB (Task 1 I3). A cache can only show the list; it never decides |
| Partner status endpoint `GET /orders/{id}` (Task 1 I2) | Partners poll it | Medium | Not now | Can later read the same order cards as cache 1 (active orders only) if partner polling becomes a load |
| MES SPA static files (JS, CSS, fonts) | Change only on release | Change on release | **Yes, client-side** | Free to do: content-hashed file names with long `Cache-Control` |
| 3D files in S3 | Read once per calculation | — | No | S3 is already the storage; a repeated read is what cache 2 removes |
| Online store catalog (Shop API), CRM screens | — | — | No (out of scope) | No complaints; they can get HTTP caching later if needed |

### 1.3 What caching does not solve

- Lost and stuck orders: guaranteed delivery, outbox and reconciliation of statuses (Task 1 I1).
- The calculation throughput for new models: separate, scalable calculation workers (Task 1 I2).
- The slow query itself: the index on `(status, status_changed_at DESC)`, keyset pagination and archiving of finished orders (Task 1 I3) are still needed. Task 1 proposed `(status, created_at)`; sorting by the time of the last status change matches what operators need (3.3). The cache is rebuilt and, when unavailable, replaced by exactly this query.

---

## 2. Motivation

**Why caching.** The home page reads the same, rarely changing data hundreds of times between two changes, and each read pays for an expensive query on the single database that also serves every write. Caching moves these reads off MES DB to memory, so the page is fast regardless of the table size and the number of operators, and MES DB has its capacity back for writes and the calculation. Repeated price calculations are the same story at a larger scale: minutes of CPU for a result that is already known.

**Problems it solves:**

| Problem | How caching helps |
| --- | --- |
| Slow MES home page for operators (P15, P17) | The page is built from a prepared read model in Valkey in a few milliseconds instead of ~12 SQL queries |
| Reads and writes compete on one database (P16) | Dashboard reads disappear from MES DB: from ~70 queries/s to one small catch-up query a minute |
| Operators see new orders late, which is unfair to them and slows pick-up | Every status change is in the cache right after the DB commit; the next refresh shows it |
| Load grows with every new operator and every refresh (P17) | The cost of a read no longer depends on the table size or the number of operators |
| Repeated calculations of identical models (P10–P12) | The result is reused; the order reaches `PRICE_CALCULATED` in seconds and the calculation slot stays free |

**Elements included in caching:**
- **MES API:** dashboard reads from the cache; every status change updates the cache (write-through); a reconciliation job; calculation result lookup.
- **New container: Order cache** (Yandex Managed Service for Valkey).
- **MES DB:** `version`, `updated_at` and `status_changed_at` on `orders`, maintained by a trigger; a new table `model_calc_cache`.
- **MES (React SPA):** static files cached by the browser.

**How we'll know it worked** (measured with the Task 2 metrics and the Task 4 logs; baselines are taken two weeks before the switch):

| # | Metric | Target |
| --- | --- | --- |
| 1 | p95 latency of the dashboard endpoint (Task 2, metric #21) | < 300 ms (stricter than the provisional 2 s in Task 2) |
| 2 | Dashboard queries on MES DB | −95% or more |
| 3 | Time from a status change to its visibility in the cache | p99 < 1 s; about 60 s at most when a cache write fails |
| 4 | Time from `MANUFACTURING_APPROVED` to `MANUFACTURING_STARTED` (operator pick-up) | Lower than the baseline; the business sets the target |
| 5 | Calculation cache hit rate and calculation hours saved per week | Reported weekly; decides whether cache 2 stays |
| 6 | Operator complaints about the home page | No complaints within a month of the switch |

---

## 3. Proposed solution

### 3.1 Overview

![C4 container diagram of the caching solution](diagrams/c4-caching-solution.png)

| Element | Change |
| --- | --- |
| **Order cache** (new) | Yandex Managed Service for Valkey (Redis-compatible). The read model of active MES orders: one sorted set per status (newest first) and one hash per order (an "order card"). Prod: two hosts in different availability zones, automatic failover. Dev, release: one host |
| **MES API** (changed) | The dashboard reads from the cache. All status changes go through one service, which writes to MES DB and then to the cache. A background reconciler fixes anything that was missed. The price calculation first looks for a known result by model hash |
| **MES DB** (changed) | A trigger maintains `version`, `updated_at` and `status_changed_at` on `orders`. Indexes `(status, status_changed_at DESC)` and `(updated_at)`. New table `model_calc_cache` |
| **MES SPA** (small change) | Static files are cached by the browser (dashed border on the diagram) |

### 3.2 Client-side or server-side caching

**Decision: server-side**, with client-side caching only for the static files.

| Criterion | Client-side (browser, SPA memory, HTTP `Cache-Control`) | Server-side (a cache shared by all users) |
| --- | --- | --- |
| Reduces the load from 30 operators on MES DB | No. Every browser has its own cache; each one still has to ask the server, and the server still runs the query | **Yes.** One copy of the data serves every operator |
| Freshness: a new order visible within seconds | Poor. A `max-age` on the list means operators see an old list; the server cannot invalidate a browser cache when an order changes | **Yes.** The server updates the cache at the moment of the change |
| Where the slowness is | The slow part is the database query, which the browser can't avoid | Removes the query from the read path |
| B2B partners | Their clients are not ours to control | The same server cache can serve the partner status endpoint later |
| What client-side is good for here | Static files: they change only with a release | — |

Client-side part, which costs about half a day of frontend work:
- JS, CSS and fonts with content-hashed names: `Cache-Control: public, max-age=31536000, immutable`.
- `index.html`: `Cache-Control: no-cache`, so a new release is picked up at once.
- API responses with order data: `Cache-Control: no-store`. Browsers and proxies must not keep their own stale copy of the order list.
- The SPA keeps the previous list on screen while a refresh is in flight, so there is no blank page between refreshes.

**Where the server-side cache lives:**

| Option | Pros | Cons | Verdict |
| --- | --- | --- | --- |
| **Distributed cache: Yandex Managed Service for Valkey** | Shared by all MES API instances and the future calculation workers; survives MES API restarts; sorted sets and hashes fit a "newest first, grouped by status" list exactly; atomic Lua scripts; managed (backups, failover, monitoring) | One more component for DevOps (P28); network hop (sub-millisecond in the same network) | **Chosen** |
| In-process memory in MES API | No new component; fastest | MES API must scale to several instances (P19, P20): each one would have its own copy that must be kept in sync; lost on every restart and deploy; shares memory with the heavy calculation (P9) | Rejected |
| Reverse-proxy HTTP cache (nginx `proxy_cache`) in front of MES API | No code changes | Time-based only: open-source nginx can't purge a key on change without a third-party module, so the list is stale until the TTL; every status/filter/page URL is a separate entry | Rejected |
| Read replica / materialized view in PostgreSQL | Plain SQL | Not a cache: the query is still slow, just on another node; a materialized view is refreshed as a whole, on a schedule | Not a replacement. The replica stays in Task 1 I5 for reports |

### 3.3 Cache 1: the order list. Data model

Valkey keys (single shard; the whole data set is small, see 3.10):

| Key | Type | Contents |
| --- | --- | --- |
| `mes:orders:{STATUS}` | Sorted set | One per active status. Member = order ID, score = time the order entered this status (ms). Newest first: `ZRANGE … BYSCORE REV LIMIT 0 20`. Counter for the group: `ZCARD` |
| `mes:order:{id}` | Hash | The order card: ID, status, `status_changed_at`, `created_at`, channel (B2C/B2B), partner company (B2B), item title, price, due date, internal operator ID, `version`. **No customer personal data** |
| `mes:cache:state` | String | `ready` or `rebuilding`. If it is missing (restart, failover, flush), readers go to MES DB until a rebuild finishes |
| `mes:cache:watermark` | String | The largest `updated_at` the reconciler has seen |
| `mes:lock:reconcile` | String with TTL | Only one MES API instance reconciles or rebuilds at a time |

**Active statuses (assumption):** the groups the home page shows are the MES statuses before shipping: `SUBMITTED` (waiting for calculation), `PRICE_CALCULATED`, `MANUFACTURING_APPROVED`, `MANUFACTURING_STARTED`, `MANUFACTURING_COMPLETED`, `PACKAGING`. The list is configuration. When an order reaches `SHIPPED` or `CLOSED`, it is removed from the sets.

The score is the time the order **entered its current status**, not its creation time. "Newest" for an operator means "just arrived in this group": an order that was approved a minute ago must be at the top of `MANUFACTURING_APPROVED`, even if it was created two weeks ago. Pagination is by keyset: the cursor is the score and the ID of the last row.

**One page load** = two pipelined requests: `ZCARD` and `ZRANGE` for each of the 6 groups, then `HGETALL` for each card on the page (up to 6 × 20). That is two network round trips and a few milliseconds, whatever the size of the `orders` table.

### 3.4 Cache 1: pattern choice. Write-Through

**How it works here.** Valkey can't write to PostgreSQL by itself, so the MES API implements write-through in the application:
1. Every status change goes through one service, `OrderStatusService`. It is used by operator actions, the RabbitMQ consumers (new orders, approval from CRM), the price calculation and the partner API.
2. It changes the order in MES DB in one transaction: the status, the history record, and the outbox event (Task 1 I1). It commits.
3. **Only after the commit**, it calls `OrderCacheWriter`, which runs one Lua script, `apply_order_change`. The script is atomic: it removes the order from all status sets, adds it to the new one, and updates its card.
4. Only then does the request return. The cache is never updated before the commit: if the commit failed, the cache would show a change that never happened.

In the textbook form of Write-Through, the application writes to the cache and the cache layer writes to the database synchronously. We keep its two defining properties:
- A write is complete only when both the database and the cache are updated.
- The cache always holds the **whole** data set (every active order), so reads never miss and never go to the database.

The order is reversed (database first) because MES DB is the source of truth and the atomic "take order" check runs there. This is what separates it from Cache-Aside, where a write only deletes the key and the next reader reloads it from the database.

**Rules that keep it correct:**
- **The version wins, not the arrival order.** Every update of `orders` increments `version` (the trigger in 3.7). The script ignores an update whose version isn't higher than the cached one, so two concurrent changes of the same order, retries and the reconciler can't put an older state back.
- **Tombstones.** When an order leaves the active statuses, it is removed from the sets, but its card is kept for 24 h with only `status` and `version`. Without it, a late, older update would add a shipped order back to the list.
- **The database is the source of truth.** If the cache write fails (Valkey down, a timeout of 50 ms after 2 retries), the request still succeeds: the change is committed. The failure is logged and counted, and the reconciler applies the change within 60 s (3.7).
- **The cache never decides.** "Take order" is checked only in MES DB, with the atomic `UPDATE`. A list that is a few seconds old can, at worst, lead to a "This order was already taken" message, never to two operators on one order (P18).

**Why Write-Through, and why the other patterns are worse here:**

| Criterion | Cache-Aside | **Write-Through (chosen)** | Refresh-Ahead |
| --- | --- | --- | --- |
| How it works | Read: cache, on a miss the DB, then store. Write: DB, then delete the key | Write: DB, then update the cache in the same operation. Read: always the cache | Keys that are being read are reloaded from the DB shortly before they expire |
| Freshness after a status change | Fresh, because the key is deleted | **Fresh at once**, because the key is updated | Stale until the next refresh, whatever happens to the order |
| Read latency | After every change, the affected group is reloaded with the slow query (seconds today), and every operator who refreshes meanwhile waits for it. With 1–2 changes a minute, roughly several percent of page loads stay slow, more during bursts | **Always a few ms**: reads never go to the DB in normal operation | Fast, but returns old data |
| DB load from the dashboard | Low on average, but a burst of misses after each change (needs a lock against a stampede) | **Near zero**: one catch-up query a minute | Constant: the heavy query on every refresh, even when nothing changed |
| B2B bursts (many changes a minute) | The cache is invalidated more often than it is read, so the hit rate falls exactly at peak | **Unaffected**: each change is a few cheap key updates | Unaffected, but even staler |
| What has to be cached | Every combination of status, filter and page as a separate key; all of them must be found and deleted on a change | One structure per status; any page and the counters are read from it | Every combination, refreshed on a schedule |
| Cost | Simplest | More code: one writer, one Lua script, a reconciler | Simple code, wasted queries |
| Fits this data? | Possible (Solution 2 in 3.13) | **Best**: one writer (MES API), rare writes, many identical reads, freshness matters | No: the data changes on events, not on a schedule |

Two more points:
- **Write-Behind** (write to the cache, save to the DB later) is ruled out: the assignment and the status must be durable and exact in MES DB, the source for CRM and the outbox.
- **Write-Through is possible here only because MES API is the only writer of MES DB.** Status changes that come from CRM also enter through MES API's RabbitMQ consumer. If another service started to write to MES DB directly, it would have to use the same writer, or we'd move to change-data capture (3.7).

### 3.5 Sequence diagram: reading the order list and changing a status

The diagram shows, in order:
- **A.** An operator reads the order list.
- **B.** A status change that arrives from CRM: the seller approved the order, so it appears at the top of the "Approved" group.
- **C.** An operator takes the order: a status change in MES.
- **D.** The reconciliation that fixes anything the write path missed.

```mermaid
%%{init: {"sequence": {"wrap": true}}}%%
sequenceDiagram
    autonumber
    actor Op as Operator
    participant SPA as MES (React SPA)
    participant API as MES API<br/>OrdersController +<br/>OrderListReader
    participant OSS as MES API<br/>OrderStatusService +<br/>OrderCacheWriter
    participant C as Order cache<br/>(Managed Valkey)
    participant DB as MES DB<br/>(PostgreSQL)
    participant MQ as RabbitMQ
    participant REC as MES API<br/>CacheReconciler

    rect rgb(232, 242, 255)
    Note over Op,DB: A. Read the list of orders (home page, auto-refresh every 5 s)
    Op->>SPA: Opens the home page
    SPA->>API: GET /api/orders/dashboard?limit=20
    API->>C: GET mes:cache:state
    alt state = ready (normal case)
        API->>C: Pipeline per status group: ZCARD mes:orders:STATUS and ZRANGE BYSCORE REV LIMIT 0 20
        C-->>API: Counters and the newest order IDs per group
        API->>C: Pipeline: HGETALL mes:order:ID for each order on the page
        C-->>API: Order cards
    else state missing or rebuilding, or Valkey unavailable
        API->>DB: Keyset query on index (status, status_changed_at DESC), one query at a time (single-flight)
        DB-->>API: Rows
        API-)REC: Request a rebuild
    end
    API-->>SPA: 200 OK, Cache-Control no-store
    SPA-->>Op: Groups with counters, newest orders first
    end

    rect rgb(236, 250, 236)
    Note over OSS,MQ: B. Write: a status change from CRM (the seller approved order 42)
    MQ->>OSS: OrderStatusChanged(42, MANUFACTURING_APPROVED)
    OSS->>DB: BEGIN, UPDATE orders SET status (trigger sets version 6, status_changed_at), INSERT history and dedup record, COMMIT
    DB-->>OSS: Committed, version 6, card fields
    OSS->>C: EVALSHA apply_order_change(42, version 6, MANUFACTURING_APPROVED, card)
    Note right of C: Lua script, atomic. Skip if cached version is 6 or higher. ZREM from all status sets, ZADD to the new set, HSET the card
    C-->>OSS: Applied. Order 42 is at the top of the Approved group
    OSS->>MQ: ACK
    end

    rect rgb(255, 238, 238)
    Note over Op,MQ: C. Write: an operator takes order 42 (status change in MES)
    Op->>SPA: Clicks Take order
    SPA->>API: POST /api/orders/42/take
    API->>OSS: ChangeStatus(42, MANUFACTURING_STARTED, operator)
    OSS->>DB: BEGIN, UPDATE orders SET status, operator_id WHERE id = 42 AND status = MANUFACTURING_APPROVED
    alt 0 rows updated (another operator was faster)
        OSS->>DB: ROLLBACK
        API-->>SPA: 409 Already taken
    else 1 row updated
        OSS->>DB: INSERT history and outbox event, COMMIT
        DB-->>OSS: Committed, version 7
        OSS->>C: EVALSHA apply_order_change(42, version 7, MANUFACTURING_STARTED, card)
        alt cache updated
            C-->>OSS: Applied. Order 42 moved from Approved to Started
        else Valkey error or timeout (50 ms, 2 retries)
            Note over OSS,C: Log WARN order_cache_update_failed and count it. The request still succeeds. The reconciler applies the change within 60 s
        end
        API-->>SPA: 200 OK
        Note over DB,MQ: Outbox relay publishes OrderStatusChanged to RabbitMQ (Task 1 I1)
    end
    SPA-->>Op: The order is shown as taken by this operator, the list is refreshed
    end

    rect rgb(255, 250, 225)
    Note over C,REC: D. Safety net: catch-up every 60 s, rebuild when the cache is lost
    loop every 60 s, only the instance holding mes:lock:reconcile
        REC->>C: GET mes:cache:watermark
        REC->>DB: SELECT orders WHERE updated_at > watermark minus 30 s
        DB-->>REC: Changed rows with versions
        REC->>C: EVALSHA apply_order_change per row (idempotent thanks to the version check)
        REC->>C: SET mes:cache:watermark
    end
    opt mes:cache:state is missing (restart, failover, flush) or counters differ from DB on two checks
        REC->>C: SET mes:cache:state rebuilding (readers switch to MES DB), delete the order keys
        REC->>DB: SELECT all orders in active statuses
        DB-->>REC: Active orders
        REC->>C: EVALSHA apply_order_change per order (newer concurrent changes win), then SET mes:cache:state ready
    end
    end
```

**Entities involved in caching:**

| Entity | Kind | Role |
| --- | --- | --- |
| Operator, MES (React SPA) | Person, frontend | Refreshes the home page every ~5 s; static files come from the browser cache; order data is never cached by the browser (`no-store`) |
| `OrdersController` + `OrderListReader` (MES API) | Code | `GET /api/orders/dashboard` and `POST /api/orders/{id}/take`. The reader uses the cache when `mes:cache:state = ready`, otherwise the DB, with a single-flight guard so only one fallback query runs at a time |
| `OrderStatusService` (MES API) | Code | **The only code path that changes `orders.status`**: operator actions, RabbitMQ consumers, the price calculation, the partner API. DB transaction first, then the cache |
| `OrderCacheWriter` + Lua script `apply_order_change` | Code, Valkey script | Atomic, versioned update of the card and the status sets; tombstones for finished orders |
| `CacheReconciler` (MES API background job) | Code | Every 60 s: re-applies orders changed since the watermark. Every 10 min: compares the counters per status with MES DB; a difference that is still there on a second check 10 s later means drift, not a change in flight. Rebuilds the cache when it is lost or differs: readers switch to MES DB, the order keys are deleted, and the snapshot is loaded through the same versioned script, so changes made during the rebuild are not overwritten |
| Order cache (Managed Valkey) | Container | The keys in 3.3 |
| MES DB | Container | `orders` with `version`, `updated_at`, `status_changed_at` (trigger), `order_status_history`, `outbox`; indexes for the fallback and catch-up queries |
| RabbitMQ | Container | Brings status changes from CRM to MES API (they enter the same write path); carries `OrderStatusChanged` from the outbox to CRM |

### 3.6 Cache 2: price calculation results. Cache-Aside

**What is cached.** The result of the calculation for a 3D model, keyed by:
- the SHA-256 of the model file;
- the version of the calculation algorithm;
- a hash of the parameters that affect the result (material, technology).

If the purchased MES code lets us split the calculation, we cache only the heavy, deterministic part: geometry analysis, volume, metal weight, machine time. The cheap part, applying the current price list, runs every time, so a price-list change never needs invalidation. If it can't be split, the whole result is cached and the price-list version is added to the key.

**Where.** A table in MES DB: `model_calc_cache(model_sha256, calc_version, params_hash, result jsonb, created_at, last_hit_at, hits)`, with the primary key on the first three columns. It is not in Valkey:
- Each entry is worth minutes of CPU, so it must survive restarts and must not compete for memory with the order list (Valkey runs without eviction, 3.10).
- The lookup happens once per calculation. 1–5 ms in PostgreSQL next to a 2–30 minute calculation makes no difference.

**Flow (Cache-Aside):**
1. MES API gets a calculation request (a B2C order through RabbitMQ, or a partner request). While it downloads the model from S3, which it does anyway, it computes the SHA-256; that takes seconds.
2. It looks up `model_calc_cache` by the key.
3. **Hit:** it uses the stored result, applies the current price list and sets `PRICE_CALCULATED` within seconds through the normal write path (3.4), then updates `last_hit_at` and `hits`.
4. **Miss:** if a calculation for the same key is already running, for example a partner retry (P11, P12), the request waits for that calculation instead of starting a second one. Otherwise it calculates, then runs `INSERT … ON CONFLICT DO NOTHING` and continues as today.

**Why Cache-Aside:**
- Nobody "writes" these values; they are computed, so there is nothing to write through.
- Lazy loading keeps only the models that were actually requested.
- A miss is exactly today's behaviour, so the cache can't make anything worse.

**Why not the others.** Write-Through has no source record to write through. Refresh-Ahead would mean pre-calculating models nobody has asked for yet, at 2–30 min of CPU each, while we can't predict which models will be requested.

**Measure first.** For two weeks, MES API logs the model hash with every calculation (an INFO event, Task 4). If identical models make up at least 5% of calculations, we build the cache, which takes 3–5 days. Below 5%, we build only the deduplication of in-flight calculations, which P12 needs anyway. Before enabling the cache, the release environment checks that the calculation is deterministic: 100 models are calculated twice and the results must match. The configurator must also produce byte-identical files for identical configurations; if it doesn't, the key is a hash of the configuration (the list of elements and parameters) instead of the file bytes.

### 3.7 Cache invalidation strategy

**Cache 1 (order list): programmatic invalidation by key, on every write.** Plus a reconciliation job as a safety net.
- **Programmatic, by key:** `OrderStatusService` knows exactly which order changed, so it updates exactly its keys: the card, the old and new status sets. Nothing is deleted and reloaded; the keys are updated in place.
- **In the task's terms:** this is key-based invalidation, triggered programmatically by the code that makes the change. The new value is written instead of deleting the key, as Write-Through requires.
- **Safety net:** a trigger on `orders` that every write passes through, a catch-up every 60 s, a comparison of the counters every 10 min, and a full rebuild when the cache is lost.
- **TTL** is used only where time is the right rule: tombstones (24 h) and the reconciliation lock. Active orders have no TTL. An expiry would silently remove an order from the list.

The trigger. It covers code paths we might have missed in the purchased MES code, and manual SQL fixes:

```sql
ALTER TABLE orders
  ADD COLUMN IF NOT EXISTS version           bigint      NOT NULL DEFAULT 0,
  ADD COLUMN IF NOT EXISTS updated_at        timestamptz NOT NULL DEFAULT now(),
  ADD COLUMN IF NOT EXISTS status_changed_at timestamptz NOT NULL DEFAULT now();

-- Backfill before the trigger exists: otherwise every existing order gets the migration time
-- and the "newest first" order of the current orders is lost.
-- (If MES keeps a status history, take the time of the last status change from it instead.)
UPDATE orders SET status_changed_at = created_at, updated_at = created_at;

CREATE OR REPLACE FUNCTION orders_touch() RETURNS trigger AS $$
BEGIN
  NEW.version    := OLD.version + 1;
  NEW.updated_at := clock_timestamp();
  IF NEW.status IS DISTINCT FROM OLD.status THEN
    NEW.status_changed_at := NEW.updated_at;
  END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER orders_touch BEFORE UPDATE ON orders
  FOR EACH ROW EXECUTE FUNCTION orders_touch();

-- CONCURRENTLY does not lock writes, but must run outside a transaction block
CREATE INDEX CONCURRENTLY IF NOT EXISTS orders_status_changed_idx ON orders (status, status_changed_at DESC);
CREATE INDEX CONCURRENTLY IF NOT EXISTS orders_updated_at_idx     ON orders (updated_at);
```

Two details of the catch-up:
- `updated_at` is set when the row is updated, which is slightly before the commit. The catch-up therefore re-reads 30 s before the watermark. Applying an order twice is harmless because of the version check.
- The watermark is the largest `updated_at` seen, not the application's clock, so a clock difference between MES API and MES DB doesn't matter. A transaction that commits more than 30 s after its update is caught by the counter comparison every 10 min: its status move changes the counters of two groups.

**Cache 2 (calculation results): invalidation by versioned key.** Releasing a new calculation algorithm, or changing the price list when it is part of the key, changes the key. Old entries are never read again. A cleanup job deletes entries not used for 180 days. No TTL is needed for correctness: the same file with the same algorithm always gives the same result.

**Comparison of strategies for cache 1:**

| First strategy (chosen): programmatic, by key, on every write, plus reconciliation | Second strategy: time-based (TTL) | Other strategies |
| --- | --- | --- |
| **Fits best because** MES API is where every status change happens. It knows exactly which keys changed and updates them in the same operation, so a new order is visible on the next refresh, not after a TTL. Reads never wait for the database.<br>**Features:** 1) the cache is updated only after the DB commit; 2) a version check in the Lua script makes late, repeated and concurrent updates safe; 3) every code path that changes a status must use the writer, and the trigger plus the 60 s reconciliation catch the ones that don't; 4) tombstones for finished orders; 5) the cache can be rebuilt from MES DB at any time. | **Allows:** the simplest implementation, with no code in the write path; the cache heals itself after any bug; fits data that changes on a schedule or that we don't control (reference data, exchange rates).<br>**Does not allow:** fresh data. With a 30 s TTL, a newly approved order is invisible for up to 30 s, and that decides who gets paid. A short TTL (1–2 s) brings the heavy query back on every expiry, and each expiry is a slow, cold read. Used here only for tombstones, locks and the cleanup of calculation results. | **Invalidation by key with deletion** (delete on write, reload on the next read, Cache-Aside): correct, but after every change the next readers wait for the slow query, and the keys for every status/filter/page combination are hard to enumerate. This is Solution 2 (3.13).<br>**Event-based through RabbitMQ or CDC** (Debezium on the PostgreSQL write-ahead log): catches every writer, including manual SQL, but adds a component and a delay. Worth it only if several services write to MES DB; the trigger plus reconciliation give the same safety cheaply.<br>**Manual / full flush:** only as an operations tool (the rebuild command) after an incident or a manual data fix. |

### 3.8 Failures and consistency

| Situation | What operators see | Maximum staleness | Handling |
| --- | --- | --- | --- |
| The cache write fails after the DB commit | The order stays in its old group a little longer | ≤ 60 s | WARN log, failure counter; the reconciler applies the change |
| Two changes of the same order at the same time | The correct, latest state | 0 | The version check in the Lua script |
| A status is changed by a path that doesn't use the writer (purchased code, manual SQL) | The old group a little longer | ≤ 60 s | The trigger bumps `version` and `updated_at`; the reconciler applies it; `order_cache_repairs_total` > 0 tells us to fix that path |
| The Valkey primary fails | The page is served from MES DB (slower, but working) for the seconds of the failover | Last writes may be lost in asynchronous replication | Failover to the replica; the reconciler re-applies recent changes. A circuit breaker in MES API stops calling Valkey for 10 s after repeated errors, so requests don't pay a timeout each |
| Valkey data is lost (flush, restore from a backup) | The page is served from MES DB until the rebuild finishes | — | `mes:cache:state` is missing, so readers use the DB and the reconciler rebuilds (seconds for ~15,000 orders) |
| Valkey memory is full (no eviction) | Like a failed write | ≤ 60 s | Alerts at 70% and 85%; memory has more than 10× headroom (3.10) |
| An operator takes an order that was taken a second ago | "This order was already taken" | — | The atomic `UPDATE` in MES DB; the list refreshes |
| MES DB is unavailable | The list is still visible from the cache, but orders can't be taken | — | Writes fail as they do today; Task 2 alerts |

### 3.9 Monitoring, security

**Monitoring.** The metrics go to the Task 2 storage, the logs to the Task 4 pipeline, the traces to Task 3. Alerts:

| Signal | Alert |
| --- | --- |
| `order_cache_reads_total{result="cache" or "db_fallback"}` | Fallback share > 5% for 10 min → Warning |
| `order_cache_write_failures_total` | > 0 for 5 min → Warning |
| `order_cache_repairs_total` (changes the reconciler had to apply) | > 0 in a day → Info, a ticket: a code path bypasses the writer |
| `order_cache_drift` (difference in counters per status vs MES DB) | > 0 after a rebuild → Warning |
| Valkey memory used | > 70% → Warning, > 85% → Critical |
| p95 latency of the dashboard endpoint (Task 2, #21) | > 300 ms for 10 min → Warning |
| `calc_cache_lookups_total{result="hit" or "miss"}` | No alert; the weekly report on hit rate and hours saved |

- **Logs (Task 4):** `order_cache_update_failed` (WARN), `order_cache_repaired` (WARN), `order_cache_rebuilt` (INFO), and `calc_cache_hit` (INFO, with `order_id` and the model hash).
- **Traces (Task 3):** MES API talks to Valkey through the StackExchange.Redis client, which works with Valkey. Its calls appear as spans through the OpenTelemetry instrumentation for that client. A trace of a slow page shows at once whether it was served from the cache or from the database.

**Security:**
- Valkey is reachable only from the private network: the hosts are created without public access, so only VMs in the same cloud network can reach them.
- TLS between MES API and Valkey; password authentication, with the password kept in Yandex Lockbox (secret storage), not in code or configuration files.
- Order cards contain no customer personal data, only internal IDs, the item and, for B2B, the partner company. The 152-FZ footprint doesn't change. Operator IDs are internal pseudonymous IDs, as in Task 3.

### 3.10 Sizing and infrastructure

The traffic isn't given, so these are assumptions, the same as in Task 4. They are checked against measured values before the switch.

| Item | Estimate |
| --- | --- |
| Active orders in the cache | Up to ~15,000: about a month of orders at 10,000 a month, plus stuck ones |
| Memory | ~1 KB per order (card plus set entry): ~15 MB. Even with 10× growth, ~150 MB |
| Reads | ~6 page loads/s, each up to ~130 commands in two pipelined round trips: under 1,000 commands/s. A Valkey host handles tens of thousands |
| Writes | 1–2 status changes a minute on average, bursts of tens a minute |
| Rebuild | One indexed query and a pipelined load of ~15,000 orders: seconds |

- **Infrastructure.** Prod: the smallest host class, 2 hosts in different availability zones (primary and replica, automatic failover). Release and dev: 1 host each. `maxmemory-policy noeviction`: the read model must be complete, so if memory ever runs out, writes fail (handled as in 3.8) and an alert fires, instead of orders silently disappearing.
- **Persistence:** the managed service's backups are enough. We don't depend on them, because the cache can be rebuilt from MES DB.

### 3.11 Rollout

| Step | What | Who | Effort |
| --- | --- | --- | --- |
| 0 | Baseline for two weeks: dashboard latency (Task 2), log of model hashes (Task 4) | C# developer, DevOps | 1 day, then waiting |
| 1 | Valkey in dev, release and prod (Terraform), TLS, ACL, alerts | DevOps | 2 days |
| 2 | Trigger, columns and indexes in MES DB (3.7) | C# developer | 1 day |
| 3 | `OrderStatusService`, `OrderCacheWriter`, Lua script; route every status change through the service | C# developer | 4–5 days |
| 4 | `OrderListReader` with fallback, `CacheReconciler`, rebuild | C# developer | 3 days |
| 5 | Load test of the dashboard with k6, 60 virtual operators (P26) | QA engineer | 2 days |
| 6 | **Shadow mode in prod for a week:** the page still reads from MES DB, also reads from the cache and logs any difference. No differences for a week → the flag `Dashboard:ReadSource` switches to `Cache` | C# developer, team lead | 1 week, part-time |
| 7 | Static file caching in the MES SPA | Frontend engineer | 0.5 day |
| 8 | Calculation cache, if duplicates ≥ 5% (3.6) | C# developer | 3–5 days |

- **Rollback:** switching `Dashboard:ReadSource` back to `Db` returns the page to MES DB at once; the writer can stay on.
- **Effort and bus factor:** about 2.5–3.5 weeks for the only C# developer. To reduce the bus-factor risk (P27), the team lead reviews every step, and this document describes the design.
- **Next steps:** the same writer can push changes to operators over WebSocket/SSE (Task 1 I5), which removes polling altogether, and can serve the partner status endpoint.

### 3.12 Limitations and risks

| Risk / limitation | Mitigation |
| --- | --- |
| Two writes (DB, then cache): a short window where they differ | The cache never decides anything; the version check; the reconciler bounds staleness to 60 s |
| The purchased MES code may change statuses in places we don't know | The trigger and the reconciler catch them; the repairs metric points to them |
| One more component to run (P28) | A managed service, small and cheap; the system keeps working without it (fallback to MES DB) |
| Filters beyond status (for example B2B only) need more sets or a DB query | Add a set per filter value only when the filter is actually used; rare filters go to MES DB |
| The calculation cache hit rate is unknown | Measured before building it (3.6) |
| Caching does not fix lost orders or the calculation throughput | Task 1 I1 and I2 remain the main fixes for order completion time |

### 3.13 Alternative solutions and comparison (additional task)

#### 3.13.1 Solution 1: Write-Through read model in Valkey (chosen)

Described in 3.3–3.12. Diagrams: C4 in 3.1, sequence in 3.5.

#### 3.13.2 Solution 2: Cache-Aside page cache

The MES API caches the ready-made response for each status page in Valkey for 30 s. On a status change it invalidates the affected pages **by key**: each status has a version counter that is part of the page key, and the write increments the counters of the old and the new status. Old page keys are never read again and expire after their TTL. On a miss, only one request runs the database query (a lock), and the others wait briefly and read the result. In the diagram, `APPROVED` and `STARTED` are short for `MANUFACTURING_APPROVED` and `MANUFACTURING_STARTED`.

```mermaid
%%{init: {"sequence": {"wrap": true}}}%%
sequenceDiagram
    autonumber
    actor Op as Operator
    participant SPA as MES (React SPA)
    participant API as MES API
    participant C as Page cache<br/>(Managed Valkey)
    participant DB as MES DB<br/>(PostgreSQL)

    rect rgb(232, 242, 255)
    Note over Op,DB: Read a page of one status group
    Op->>SPA: Opens the home page
    SPA->>API: GET /api/orders, status APPROVED, first page
    API->>C: GET mes:ver:APPROVED (version of the group)
    C-->>API: 12
    API->>C: GET mes:page:APPROVED:v12:first
    alt hit
        C-->>API: Cached page with counter
    else miss
        API->>C: SET mes:lock:APPROVED:v12:first NX PX 5000 (only one request per page queries the DB)
        API->>DB: Page query and COUNT for the status
        DB-->>API: Rows
        API->>C: SET mes:page:APPROVED:v12:first EX 30
        Note over API,C: Requests that did not get the lock wait up to 2 s and read the key again
    end
    API-->>SPA: 200 OK
    end

    rect rgb(255, 238, 238)
    Note over Op,DB: Write a status change (operator takes order 42)
    Op->>SPA: Clicks Take order
    SPA->>API: POST /api/orders/42/take
    API->>DB: Atomic UPDATE WHERE status is APPROVED, COMMIT
    API->>C: INCR mes:ver:APPROVED and INCR mes:ver:STARTED
    Note right of C: All cached pages of both groups are now unreachable. The next reader of each group goes to the DB
    API-->>SPA: 200 OK
    end
```

#### 3.13.3 Comparison

| | Solution 1: Write-Through read model (chosen) | Solution 2: Cache-Aside page cache | Without a cache (Task 1 I3 + read replica, for reference) |
| --- | --- | --- | --- |
| **Description of the solution and its diagram** | Valkey holds the active orders as a sorted set per status plus order cards. Every status change updates them by key right after the DB commit. Reads always come from the cache; a reconciler every 60 s is the safety net. Diagrams: 3.1, 3.5 | Valkey holds ready pages for 30 s. A status change bumps the version of the old and new status, so their pages are invalidated by key. A miss runs the DB query under a lock. Diagrams: 3.1 (the same containers), 3.13.2 | The index on `(status, status_changed_at)`, keyset pagination, archiving of finished orders; dashboard reads go to a PostgreSQL read replica |
| **Pros** | Fresh at once and always fast: a read never waits for the database. Counters for free (`ZCARD`). Unaffected by B2B bursts. Removes almost all dashboard load from MES DB. Prepares push updates (I5) and the partner status endpoint | Much simpler: no writer service, no script, no reconciler; about a week of work. Self-healing: any page is at most 30 s old even if an invalidation is missed. A miss is today's behaviour, so the risk is low | No new component. The query becomes fast enough for today's volume. Needed anyway for the fallback and rebuild in Solutions 1 and 2 |
| **Cons** | More code (about 2–2.5 weeks for the C# developer). Two writes (DB, then cache) need the version check, tombstones and reconciliation. Every status change must go through one service; missed paths are caught only by the reconciler | After every change, the affected groups are reloaded with the slow query, and everyone who refreshes meanwhile waits: several percent of page loads stay slow, and the hit rate falls at peak. A missed invalidation means up to 30 s of stale data. Each filter/page combination is a separate key. MES DB still gets a query per change per group, plus one per cached page every 30 s | Load still grows with the number of operators and refreshes (P17). Replica lag makes new orders appear late. Each page load is still ~12 queries. A replica costs more than a small cache |

**Decision: Solution 1.**
- The operators' main need is to see a new order **immediately and quickly**, every time, including during B2B bursts. Only Solution 1 gives both.
- Its cost, about 2–2.5 weeks of the C# developer, is justified because this page decides operators' pay and the pick-up time of every order.
- **Solution 2 is the fallback** if the C# developer's time is taken by Task 1 I1 and I2. It is a subset of the same infrastructure (the same Valkey), so moving from Solution 2 to Solution 1 later doesn't waste anything.
- The "without a cache" fixes (I3) are done in any case, because both solutions use that query for the fallback and the rebuild.
