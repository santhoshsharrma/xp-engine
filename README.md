# XP Engine

**A gamification backend: XP awards, daily streaks and a live leaderboard, built so that retries, concurrency and cache outages cannot corrupt a player's score.**

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-6DB33F)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)
![Redis](https://img.shields.io/badge/Redis-7-DC382D)
![Docker](https://img.shields.io/badge/Docker%20Compose-ready-2496ED)

When a player finishes a lesson in an app like Duolingo, the phone sends one message and the server decides everything else: how much XP it is worth, whether the daily streak continues, and where the player now ranks among everyone. XP Engine is that server.

The interesting part is not the happy path. It is what happens when a phone retries a request after losing signal, when 50 requests for the same player arrive in the same millisecond, or when Redis goes down in the middle of traffic. This project is built, tested and measured around those cases.

## Highlights

| | |
|---|---|
| **Exactly one award per event** | 50 parallel retries of one event produced 1 award and 49 duplicates (JUnit test). |
| **No lost updates** | 50 parallel distinct events for one user produced the exact expected total of 2,500 XP. |
| **Fast ranks at scale** | On 1M users, Redis `ZREVRANK` answered at **p50 1.5 ms / p99 2.3 ms** versus **31.2 ms / 38.2 ms** for an indexed PostgreSQL count (about 20x faster at p50). |
| **Survives a cache outage** | With Redis stopped, XP is still awarded and `rank` comes back `null`. A rebuild restores a 1M-user leaderboard from PostgreSQL in about 8 s. |
| **Tamper-proof XP** | The client sends an event type, never an amount. |

## Table of contents

- [Architecture](#architecture)
- [How a request is processed](#how-a-request-is-processed)
- [Design decisions](#design-decisions)
- [API reference](#api-reference)
- [Data model](#data-model)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Testing](#testing)
- [Benchmark: rank lookup at 1M users](#benchmark-rank-lookup-at-1m-users)
- [Load test](#load-test)
- [Failure modes](#failure-modes)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Known limitations and roadmap](#known-limitations-and-roadmap)
- [Author](#author)

## Architecture

PostgreSQL is the **source of truth**. Redis is a **derived view** that exists only to make rank lookups fast, and it can be thrown away and rebuilt at any time.

```mermaid
flowchart LR
    C[Client] -->|POST /events| API[Spring Boot API]
    API -->|1. SET NX idem:user:event| R[(Redis)]
    API -->|2. COMMIT xp, streak, event row| P[(PostgreSQL)]
    API -->|3. ZADD, then ZREVRANK| R
    J[Rebuild job] -->|SELECT total_xp| P
    J -->|rebuild leaderboard| R
```

| Component | Responsibility |
|---|---|
| `XpController` | REST endpoints, request validation |
| `XpService` | The award flow: idempotency claim, transaction, leaderboard update |
| `StreakCalculator` | Pure function that computes the next streak value from dates |
| `LeaderboardService` | All Redis sorted-set operations, with graceful degradation |
| `RebuildService` | Scheduled job that rebuilds the leaderboard from PostgreSQL |
| Flyway (`V1__init.sql`) | Versioned schema, so every environment builds the same database |

## How a request is processed

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as API
    participant R as Redis
    participant P as PostgreSQL
    C->>A: POST /events (userId, eventId, type)
    A->>R: SET idem:userId:eventId NX EX 24h
    alt key already exists
        A->>P: read current totals
        A-->>C: 200 duplicate=true, xpAwarded=0
    else claim succeeded
        A->>P: BEGIN, lock user row (FOR UPDATE)
        A->>P: INSERT event ON CONFLICT DO NOTHING
        A->>P: UPDATE total_xp, streak, last_active_date, COMMIT
        A->>R: ZADD leaderboard
        A->>R: ZREVRANK
        A-->>C: 200 duplicate=false, xpAwarded, totalXp, streak, rank
    end
```

1. **Claim the event.** `SET NX` on `idem:{userId}:{eventId}` (24 h expiry) is one atomic step. If the key already exists, this is a retry: return `duplicate: true` and award nothing.
2. **Commit to PostgreSQL first.** In one transaction the user's row is locked (`SELECT ... FOR UPDATE`), the event is inserted with `ON CONFLICT DO NOTHING`, and the total XP and streak are updated.
3. **Update Redis second.** `ZADD` writes the new total into the sorted set. A failure here never fails the request.
4. **Return the rank.** `ZREVRANK` runs after the commit and returns the 1-based rank, or `null` if Redis is unavailable.

If the database write throws, the Redis claim key is released so the client's retry is not wrongly rejected.

## Design decisions

| Decision | Why | What it protects against |
|---|---|---|
| **Server decides XP** from the event type | The client is untrusted | A client sending `"xp": 999999` |
| **Atomic `SET NX`**, scoped per user and event | "Check the key, then save it" is a race: two simultaneous retries can both pass the check | Double XP under concurrent retries |
| **`UNIQUE(user_id, event_id)`** in PostgreSQL | Redis keys expire and caches get wiped. The database constraint cannot be raced | Double XP after a Redis outage or key expiry |
| **Duplicate returns 200**, not 400 | To the client a retry is a success. An error makes apps retry again or show a false failure | Retry storms, confusing client behavior |
| **PostgreSQL commit before Redis update** | If the DB write fails, nothing downstream has changed | A leaderboard that is ahead of the truth |
| **Row lock** (`SELECT ... FOR UPDATE`) | Concurrent events for one user read-modify-write the same total | Lost updates |
| **Redis failure is non-fatal** | A cache outage should not be a product outage | Awards failing because of a derived view |
| **Scheduled rebuild** from PostgreSQL | Any drift in Redis is repaired from the source of truth | Permanent leaderboard inconsistency |
| **Rebuild into a temp key, then `RENAME`** | Readers never see an empty or half-built leaderboard | Rank gaps during a rebuild |
| **Streak uses the user's own timezone** | "Today" differs per user | Unfair streak resets near midnight |
| **Pure `StreakCalculator`** | No clock or database inside, so it is trivially unit-testable | Streak bugs at month boundaries |

### Streak rules

| Situation | Result |
|---|---|
| First ever event | streak = 1 |
| Another event on the same local day | unchanged |
| Event on the next local day | streak + 1 |
| One or more days missed | reset to 1 |

### XP values

| Event type | XP |
|---|---|
| `LESSON_COMPLETED` | 50 |
| `QUIZ_PASSED` | 30 |
| `DAILY_LOGIN` | 10 |

## API reference

Base URL: `http://localhost:8080`

### `POST /events`

Records an event and awards XP.

Request body:

```json
{ "userId": 1, "eventId": "evt-1", "type": "LESSON_COMPLETED" }
```

| Field | Type | Notes |
|---|---|---|
| `userId` | number | Must exist in `users` |
| `eventId` | string | Idempotency key, unique per user. Reuse it when retrying |
| `type` | enum | `LESSON_COMPLETED`, `QUIZ_PASSED`, `DAILY_LOGIN` |

First call:

```json
{ "duplicate": false, "xpAwarded": 50, "totalXp": 50, "streak": 1, "rank": 1 }
```

Retry of the same `eventId` (still HTTP 200, nothing awarded):

```json
{ "duplicate": true, "xpAwarded": 0, "totalXp": 50, "streak": 1, "rank": 1 }
```

`rank` is `null` when Redis is unavailable. A malformed body returns 400. An unknown `userId` currently surfaces as a 500 (see [roadmap](#known-limitations-and-roadmap)).

### `GET /leaderboard/top?n=10`

Top `n` players by XP (default 10, capped at 100).

```json
[ { "userId": "1", "xp": 80.0 }, { "userId": "2", "xp": 30.0 } ]
```

### `GET /users/{id}/rank`

```json
{ "rank": 1 }
```

Returns `{}` if Redis is unavailable or the user is not on the leaderboard.

### `POST /admin/leaderboard/rebuild`

Rebuilds the Redis leaderboard from PostgreSQL and returns the number of users loaded.

```json
{ "users": 2 }
```

> This endpoint is unauthenticated. Do not expose it publicly (see [roadmap](#known-limitations-and-roadmap)).

## Data model

```mermaid
erDiagram
    USERS ||--o{ XP_EVENTS : earns
    USERS {
        bigint id PK
        bigint total_xp
        int streak
        date last_active_date
        text tz
    }
    XP_EVENTS {
        bigserial id PK
        bigint user_id FK
        text event_id
        text event_type
        int xp
        timestamptz created_at
    }
```

- `users.total_xp` has an index (`idx_users_total_xp`, descending) so top-N queries are fast.
- `xp_events` has `UNIQUE (user_id, event_id)`. It doubles as an audit trail: every award is one row.
- Redis holds two kinds of keys: `idem:{userId}:{eventId}` (24 h expiry) and the sorted set `leaderboard:xp`.

## Getting started

### Prerequisites

- JDK 21 or newer
- Maven 3.9+ (or run everything from IntelliJ IDEA)
- Docker with Docker Compose

### 1. Start PostgreSQL and Redis

```bash
docker compose up -d
```

### 2. Run the tests

```bash
mvn test
```

The unit tests need nothing else. The concurrency tests use the containers from step 1 and a throwaway user (`id 9001`) that they clean up afterwards.

### 3. Start the app

```bash
mvn spring-boot:run
```

Flyway creates the tables on first start.

### 4. Create players

```bash
docker compose exec postgres psql -U xp -d xp -c "INSERT INTO users (id) VALUES (1), (2);"
```

### 5. Send events

**macOS / Linux**

```bash
curl -s -X POST localhost:8080/events -H 'Content-Type: application/json' \
  -d '{"userId":1,"eventId":"evt-1","type":"LESSON_COMPLETED"}'
```

**Windows PowerShell**

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8080/events -ContentType "application/json" `
  -Body '{"userId":1,"eventId":"evt-1","type":"LESSON_COMPLETED"}'
```

Run the same command twice. The second response shows `duplicate: true` and `xpAwarded: 0`.

### 6. Try the failure drill

```bash
docker compose stop redis        # simulate a cache outage
# send a new event: it still returns 200 with XP awarded, and rank is null
docker compose start redis
curl -X POST localhost:8080/admin/leaderboard/rebuild
curl localhost:8080/leaderboard/top
```

After the rebuild, the leaderboard matches PostgreSQL again. If the rebuild call fails right after Redis restarts, wait 10 to 15 seconds for the client to reconnect and call it again.

## Configuration

`src/main/resources/application.yml`:

| Property | Default | Purpose |
|---|---|---|
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/xp` | PostgreSQL connection |
| `spring.datasource.username` / `password` | `xp` / `xp` | Credentials from `docker-compose.yml` |
| `spring.data.redis.host` / `port` | `localhost` / `6379` | Redis connection |
| `spring.data.redis.timeout` | `200ms` | Fail fast, so a slow Redis degrades `rank` instead of blocking awards |
| `xp.rebuild.interval` | `PT15M` | Delay between leaderboard rebuilds |
| `xp.rebuild.initial-delay` | `PT1M` | Delay before the first rebuild after startup |

`docker-compose.yml` starts Redis with `--lazyfree-lazy-server-del yes`, so deleting or replacing a large key (such as a 1M-member leaderboard) happens in the background instead of stalling Redis.

## Testing

| Suite | What it proves |
|---|---|
| `StreakCalculatorTest` (6 tests) | First event, same day, next day, one missed day, many missed days, month boundary |
| `XpServiceConcurrencyTest` (3 tests) | See below |
| `RankBenchmarkTest` | Redis vs PostgreSQL rank lookup at 1M users. Skips itself unless at least 100,000 users are seeded |

`XpServiceConcurrencyTest` releases all threads at the same instant with a `CountDownLatch`:

1. **Same event, 50 parallel retries** results in exactly 1 award, a total of 50 XP, and 1 row in `xp_events`.
2. **50 different events in parallel for one user** results in an exact total of 2,500 XP and 50 rows, so no update was lost.
3. **Redis key deleted before a retry** still blocks the duplicate, which proves the PostgreSQL constraint works as the backstop.

Redis-outage behavior (XP still awarded, `rank` null, leaderboard restored by a rebuild) was verified manually with the [failure drill](#6-try-the-failure-drill).

## Benchmark: rank lookup at 1M users

**Question:** How long does "what is this player's rank?" take when a million players are competing?

### Method

- **Dataset:** 1,000,001 users: 1,000,000 seeded by `bench/seed.sql` (IDs 1,000 to 1,000,999, random XP up to 1e9) plus one hand-made test user, loaded into PostgreSQL and then into Redis.
- **Rank lookups:** 2,000 randomly chosen users, queried one at a time after 300 unmeasured warm-up lookups.
- **Top-10 lookups:** 500 runs per system.
- **PostgreSQL:** `SELECT COUNT(*) + 1 FROM users WHERE total_xp > (SELECT total_xp FROM users WHERE id = ?)` with an index on `total_xp`.
- **Redis:** `ZREVRANK` on the sorted set.
- **Percentiles:** Calculated from sorted raw timings, not averages.
- **Environment:** Windows 11, 16 cores, Java 26.0.2, PostgreSQL 16 and Redis 7 in Docker on the same laptop, with the app in the same JVM as the benchmark.

### Results

| Query | p50 | p99 | Mean |
|---|---:|---:|---:|
| Rank, PostgreSQL (indexed `COUNT`) | 31.182 ms | 38.235 ms | 30.990 ms |
| Rank, Redis (`ZREVRANK`) | **1.537 ms** | **2.254 ms** | **1.565 ms** |
| **Rank speed-up** | **20.3×** | **17.0×** | n/a |
| Top-10, PostgreSQL (`ORDER BY ... LIMIT 10`) | 1.263 ms | 1.776 ms | 1.292 ms |
| Top-10, Redis (`ZREVRANGE`) | 1.306 ms | 1.934 ms | 1.349 ms |

The table shows one run. The raw output is in [`bench/results.txt`](bench/results.txt). Timings vary between runs, so treat the speed-up as approximately **20× at p50**, not an exact guarantee.

### What this tells you

- PostgreSQL computes a rank by counting users with higher XP. Redis reads a player's position directly from a sorted set, which is substantially faster in this benchmark.
- Redis rank lookups were **20.3× faster at p50** and **17.0× faster at p99** than the PostgreSQL query in this run.
- Top-10 latency was nearly identical on both systems (PostgreSQL was marginally faster in this run). Redis's advantage here is per-user rank lookup, not top-N retrieval.
- The design keeps PostgreSQL as the source of truth for durability and Redis as a rebuildable leaderboard cache for fast rank lookups.

### Limits of this measurement

- One machine, with the app, PostgreSQL and Redis sharing CPU and memory. Absolute timings will differ elsewhere.
- Lookups run sequentially in a single thread. This measures latency, not behavior under heavy parallel load.
- Random XP values over a wide range make ties relatively rare. Real populations with many tied scores may behave differently.
- **Rank agreement:** in this run, 1 of 2,000 sampled users had a different rank in PostgreSQL and Redis. Ties are the expected cause, because PostgreSQL's count gives tied players the same rank while Redis orders tied scores by member name. That specific user was not individually inspected.

### Reproduce

```bash
# 1. Seed 1M users (macOS / Linux)
docker compose exec -T postgres psql -U xp -d xp < bench/seed.sql

# Windows PowerShell
Get-Content bench/seed.sql | docker compose exec -T postgres psql -U xp -d xp

# 2. Stop the app, then run the benchmark
mvn test -Dtest=RankBenchmarkTest
```

The benchmark disables the scheduled rebuild for its own run so that a background rebuild cannot interfere with the timings. The first run also loads the leaderboard into Redis.

## Load test

Local run against the running API, script in [`bench/load.js`](bench/load.js), raw output in [`bench/load-results.txt`](bench/load-results.txt):

```bash
k6 run bench/load.js
```

| Metric | Result |
|---|---|
| Virtual users | Ramping up to 50 (3 stages) |
| Duration | 2 minutes |
| Total requests | 110,172 |
| Throughput | 918.1 requests/second |
| Average latency | 40.71 ms |
| Median latency (p50) | 45.53 ms |
| p90 latency | 54.14 ms |
| p95 latency | 57.62 ms |
| Max latency | 252.03 ms |
| Failed HTTP requests | 0% |
| Successful checks | 110,172 / 110,172 (100%) |

These numbers describe a local environment (API, PostgreSQL, Redis and the load generator on one machine). They are not a capacity claim for production.

## Failure modes

| What goes wrong | What happens | Why it is safe |
|---|---|---|
| Client retries the same event | `200`, `duplicate: true`, nothing awarded | Atomic `SET NX`, plus the unique constraint |
| 50 retries arrive at the same instant | Exactly one is the real award | `SET NX` lets one claim win; the constraint covers the rest |
| Redis is down during an award | XP is awarded, `rank` is `null` | PostgreSQL is the source of truth and the claim step falls through to it |
| Redis loses an idempotency key | A retry is still rejected | `UNIQUE(user_id, event_id)` in PostgreSQL |
| Redis loses the whole leaderboard | Ranks are missing until a rebuild | The scheduled job (or `POST /admin/leaderboard/rebuild`) restores it from PostgreSQL in about 8 s at 1M users |
| PostgreSQL write fails mid-request | Error returned, claim key released | The retry can succeed; the leaderboard was never touched |
| Two events for one user race | Totals add up exactly | Row lock on the user serializes them |
| Rebuild runs while traffic continues | Readers see the old or the new board, never a partial one | Built under a temp key, swapped with `RENAME` |

## Project structure

```
xp-engine/
├── docker-compose.yml                 PostgreSQL 16 and Redis 7
├── pom.xml
├── bench/
│   ├── seed.sql                       seeds 1M users for the rank benchmark
│   ├── load.js                        k6 load-test script
│   ├── results.txt                    raw output of the rank benchmark run above
│   └── load-results.txt               raw output of the k6 run above
└── src/
    ├── main/
    │   ├── java/com/xpengine/
    │   │   ├── XpEngineApplication.java
    │   │   ├── XpController.java      REST endpoints
    │   │   ├── XpService.java         award flow and idempotency
    │   │   ├── LeaderboardService.java
    │   │   ├── RebuildService.java    scheduled leaderboard rebuild
    │   │   ├── StreakCalculator.java  pure streak logic
    │   │   ├── EventType.java         XP per event type
    │   │   ├── EventRequest.java
    │   │   └── EventResponse.java
    │   └── resources/
    │       ├── application.yml
    │       └── db/migration/V1__init.sql
    └── test/java/com/xpengine/
        ├── StreakCalculatorTest.java
        ├── XpServiceConcurrencyTest.java
        └── RankBenchmarkTest.java
```

## Troubleshooting

**`invalid value for parameter "TimeZone": "Asia/Calcutta"` on startup**
Windows reports India's legacy timezone name to Java, and PostgreSQL 16 rejects it. The app sets `Asia/Kolkata` as the JVM default in `XpEngineApplication.main`, and the tests do the same in a static block.

**`mvn` is not recognized (Windows)**
Install Maven and add its `bin` folder to `PATH`, or run the tests and the app from IntelliJ IDEA, which bundles Maven.

**Port 8080 already in use**
Stop any running copy of the app. The concurrency tests and the benchmark start their own application context.

**`Redis command timed out after 200 millisecond(s)`**
Redis was busy, for example freeing a very large key. The rank comes back `null` by design. The compose file enables lazy freeing to avoid this, and the benchmark disables the scheduled rebuild so it cannot overlap with measurements.

**The rebuild endpoint returns 500 right after `docker compose start redis`**
The Redis client is still reconnecting. Wait 10 to 15 seconds and call it again.

**Test or class shows red in IntelliJ with "outside of the module source root"**
Test classes must live under `src/test/java/com/xpengine`, not under `src/main` or the project root.

**The benchmark test is skipped**
Fewer than 100,000 users are in the database. Run the seed script first.

## Known limitations and roadmap

**Known limitations**

- Concurrency was verified on a single application instance with 50 threads. The design should hold with several instances, since the claim and the row lock live in shared Redis and PostgreSQL, but this has not been tested.
- The benchmark and load test ran on one laptop, as described above.
- No authentication or rate limiting. The admin rebuild endpoint is open.
- An unknown `userId` returns a 500 instead of a 404.
- Redis orders tied scores by member name, so tied players can get different ranks from it. This is the likely cause of the 1-in-2,000 rank difference in the benchmark.

**Roadmap**

- Streak freeze: if exactly one day was missed and the user holds a freeze, spend it instead of resetting.
- Achievements and badges with a `UNIQUE(user_id, achievement_id)` constraint for safe, duplicate-proof unlocks.
- Proper error mapping (404 for unknown users) and request authentication.
- A multi-instance concurrency test, and a deployed environment (for example AWS with a managed database and cache).

## Author

**Santhosh Sharma**
[Portfolio](https://santhoshsharrma.me) · [LinkedIn](https://linkedin.com/in/santhoshsharma)
