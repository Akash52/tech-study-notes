# Tech Study Notes

Plain-language notes on things worth understanding properly — one topic at a time.

> **New here?** Start with [Request-Response](backend-engineering/01_Request-Response-Notes.md) and work down the Backend Engineering list — each note builds on the one before it.
> Press <kbd>/</kbd> or <kbd>Ctrl</kbd>+<kbd>K</kbd> to search every section, and tick sections off as you go.

## Backend Engineering

*A lecture-style series — 16 notes, best read in order.*

1. [Request-Response](backend-engineering/01_Request-Response-Notes.md) — full cost timeline, serialization, boundary detection
2. [Sync vs Async](backend-engineering/02_Sync-vs-Async-Notes.md) — event loop, epoll, io_uring, async commit risks
3. [Push Model](backend-engineering/03_Push_Model.md) — WebSocket push, fan-out, heartbeats, connection cleanup
4. [Short Polling](backend-engineering/04_Short_Polling.md) — job-ID pattern, polling intervals, TTL strategies
5. [Long Polling](backend-engineering/05_Long_Polling.md) — long vs short poll, Kafka use case, timeout handling
6. [Server-Sent Events](backend-engineering/06_Server_Sent_Events.md) — SSE wire format, Last-Event-ID, auto-reconnect
7. [Pub/Sub](backend-engineering/07_Pub_Sub.md) — delivery guarantees, RabbitMQ vs Kafka, idempotency, DLQ
8. [Multiplexing & Pooling](backend-engineering/08_Multiplexing_Demultiplexing_Pooling.md) — HTTP/2 streams, QUIC, connection pooling, PgBouncer
9. [Stateful vs Stateless](backend-engineering/09_Stateful_VS_Stateless.md) — session vs JWT, the revocation problem, refresh tokens
10. [Sidecar Pattern](backend-engineering/10_Sidecar_Pattern.md) — service mesh, Envoy, Istio, Dapr

*Protocols — the layer everything above sits on.*

1. [Protocol Properties](backend-engineering/Protocol/01_Protocol.md) — framing, addressing, flow control, stateful vs stateless
2. [The OSI Model](backend-engineering/Protocol/02_OSI_Model.md) — 7 layers, L4 vs L7 proxies, VPNs, CDNs
3. [UDP](backend-engineering/Protocol/03_UDP.md) — connectionless transport, and when it is the right call
4. [TCP](backend-engineering/Protocol/04_TCP.md) — reliable transport, handshakes, congestion control
5. [TLS](backend-engineering/Protocol/05_TLS.md) — handshake, certificates, encryption in transit
6. [Internet Protocol](backend-engineering/Protocol/internet_protocol.md) — IP addressing, subnetting, TTL, ICMP

## Database

*SQL from the ground up — 14 notes, best read in order. Examples run against the DVD Rental sample database.*

1. [SELECT](database/SQL/01_SELECT_statement.md) — reading data out of a table, the most-used statement in SQL
2. [SELECT DISTINCT](database/SQL/02_SELECT_DISTINCT.md) — stripping duplicates to get only the unique values
3. [COUNT](database/SQL/03_COUNT.md) — how many rows come back, and `COUNT(*)` vs `COUNT(column)`
4. [WHERE — syntax](database/SQL/04_WHERE_part1_syntax.md) — filtering rows, the comparison operators, the gotchas
5. [WHERE — applied](database/SQL/04b_WHERE_part2_examples.md) — building a query condition by condition, and the `OR` mistake everyone makes
6. [ORDER BY](database/SQL/05_ORDER_BY.md) — sorting results, including by multiple columns
7. [LIMIT](database/SQL/06_LIMIT.md) — capping rows, and `ORDER BY` + `LIMIT` as the "top N" pattern
8. [BETWEEN](database/SQL/07_BETWEEN.md) — inclusive ranges, and the timestamp trap that bites everyone
9. [IN](database/SQL/08_IN.md) — matching any item in a list, and the `NOT IN` + `NULL` trap
10. [LIKE & ILIKE](database/SQL/09_LIKE_ILIKE.md) — wildcard pattern matching and case sensitivity
11. [Aggregate Functions](database/SQL/10_aggregate_functions.md) — many rows in, one value out, and why `GROUP BY` has to exist
12. [GROUP BY — theory](database/SQL/11_GROUP_BY_part1_theory.md) — split/apply/combine, the golden rule, and execution order
13. [GROUP BY — applied](database/SQL/11b_GROUP_BY_part2_applied.md) — real queries on the `payment` table; read every one with the word "per"
14. [HAVING](database/SQL/12_HAVING.md) — filtering groups after aggregation, a `WHERE` for aggregate results

*CMU 15-445 Database Systems — lecture-by-lecture notes on Andy Pavlo's course, written to copy into a notebook. A series in progress.*

1. [Relational Model & Algebra](database/CMU-Database-Systems/01_Relational_Model_and_Algebra.md) — what a DBMS is, keys and constraints, and the 7 relational algebra operators with worked examples
2. [Modern SQL](database/CMU-Database-Systems/02_Modern_SQL.md) — sets vs bags, logical SELECT order, GROUPING SETS, dialect chaos in strings and dates, LATERAL, CTEs and the `NOT IN` + NULL trap

*Going further — six long-form guides for when the basics are done.*

- [SQL Mastery](database/sql-mastery.md) — SQL from first query to production on one video-app data set: data types, constraints, logical query order, joins, views and CTEs, transactions, indexes and `EXPLAIN`, plus interview questions and labs
- [PostgreSQL Mastery](database/postgresql-mastery.md) — building a video platform's schema and seed data in Postgres: joins, views, CASE, CTEs, date reporting and indexes, then N+1, MVCC and locks, vacuum, and a node-postgres API
- [Database Design Mastery](database/database-design-mastery.md) — modelling a schema from requirements: entities, cardinality, keys, constraints and 1NF–3NF on one video-platform example, then indexes, transactions, migrations and interview questions
- [SQL in Practice](database/SQL-in-Practice-Deep-Research-Edition.md) — MySQL and PostgreSQL from first query to expert: joins, window functions, indexes, isolation, zero-downtime migrations, and a failure atlas of 14 real incidents
- [NoSQL Databases Mastery](database/nosql-databases-mastery.md) — why NoSQL exists and how to choose one: aggregates, query-driven design, the four families, sharding, quorum, CAP and consistent hashing, a Discord case study, and Redis/MongoDB/Cassandra/DynamoDB examples
- [Designing Data-Intensive Apps](database/designing-data-intensive-apps-playbook.md) — Kleppmann's *DDIA* made hands-on: 12 modules building one NestJS + PostgreSQL ticketing app through replication, sharding, transactions, consensus and streams, plus a system design interview guide

## Interview Prep

*Question-and-answer guides — 9 notes. Dip in by topic.*

- [Interview Q&A: All Stacks](interview-prep/developer-interview-questions-all-stacks.md) — ~400 questions with spoken-style answers across 14 tracks: JavaScript to Java, Python, SQL, security, system design, DevOps and HR rounds, plus a 3-week plan
- [JavaScript](interview-prep/javascript-interview-mastery-guide.md) — scope, closures, prototypes, async/await, the event loop, memory, ES6+
- [The JavaScript Interview Bible](javascript-interview-bible.md) — engine internals through to production war stories, chapter by chapter
- [React](interview-prep/react-interview-mastery-guide.md) — hooks, virtual DOM, Fiber, state, context, performance, Server Components, React 19
- [TypeScript](interview-prep/typescript-interview-mastery-guide.md) — types, generics, utility types, decorators, conditional types, declaration merging
- [Angular](interview-prep/angular-interview-questions.md) — components, services, NgModules, router, RxJS, signals, standalone, `@defer`
- [Design Patterns](interview-prep/design-patterns-interview-mastery-guide.md) — 10 core GoF patterns: singleton, factory, builder, adapter, decorator, proxy, observer and more
- [Data Structures & Algorithms](interview-prep/dsa-interview-mastery-guide.md) — Big-O, arrays, trees, graphs, dynamic programming, sorting
- [System Design](interview-prep/system-design-interview-mastery-guide.md) — scalability, CAP, caching, CQRS

## Language Guides

*Practical references — 3 notes.*

- [Modern JavaScript (ES2024)](language-guides/js-es2024-guide.md) — async/await, `toSorted()`, `Object.groupBy()`, `Promise.withResolvers()`, Set operations
- [Essential TypeScript](language-guides/ts-essentials-guide.md) — the daily-use subset: utility types, type guards, `unknown`, `satisfies`, `Result<T,E>`
- [TypeScript Q&A](language-guides/ts-interview-qa.md) — fast reference: interface vs type, generics, narrowing, strict mode

## Deep Dives

*Long-form explanations — 2 notes.*

- [React Fiber, Explained Simply](react_fiber_explained.md) — how React decides what to update, and why it matters for performance
- [React Fiber Internals](react-fiber-internals-notes.md) — building a "smoosh mode" with Dan Abramov to explore the begin/complete/commit phases, double buffering, and the reconciler source

## Cheatsheets

*Grab-and-go reference — 1 note.*

- [Docker](cheatsheets/docker-cheatsheet.md) — commands, logs, cleanup, common errors

## Tools

*Working with the tooling — 7 notes.*

- [GitHub Copilot Cloud Agent](tools/01_GitHub_Copilot_Cloud_Agent.md) — what the background agent does and when to reach for it
- [Asking Copilot to Create a PR](tools/02_Asking_Copilot_to_Create_a_Pull_Request.md) — entry points and how to phrase the request
- [Changing an Existing PR](tools/03_Asking_Copilot_to_Make_Changes_to_an_Existing_PR.md) — steering Copilot with `@copilot` review comments
- [Reviewing Copilot's PR](tools/04_Reviewing_a_Pull_Request_Created_by_Copilot.md) — what to check before merging, and why you still own the code
- [Tracking Copilot Sessions](tools/05_Tracking_GitHub_Copilot_Sessions.md) — following what the agent actually did
- [Copilot Interview Prep](tools/06_SDLC_Copilot.md) — Copilot features across the SDLC, in interview-answer form
- [Git Tricks](tools/GIT_TRICKS.md) — day-to-day scenarios and the commands that get you out of them
