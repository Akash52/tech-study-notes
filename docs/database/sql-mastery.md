# SQL Mastery — From Your First Query to Production Backend Engineering

> **The most important idea:** SQL is not a collection of commands to memorize. It is a language for describing the data you want and the rules that data must obey.

| Study information | Details |
|---|---|
| Subject | Structured Query Language (SQL), relational databases |
| Difficulty | Beginner → intermediate → production engineering foundations |
| Prerequisites | Basic programming; familiarity with JavaScript objects or spreadsheets helps |
| Reading time | Approximately 45–70 minutes in deep-learning mode |
| Practice time | Approximately 3–5 hours, split into short sessions |
| SQL dialect | PostgreSQL; portable SQL where practical |
| Source | Supplied SQL video transcript (approximately 11,700 words) |

**Source integrity:** The transcript has no title, URL, timestamps, or visible chalkboard code. All meaningful technical topics are covered below; SQL and result tables are illustrative reconstructions, not an exact transcription of the board. Sections marked **Additional Engineering Insight**, **Technical Correction**, or **Version Note** distinguish teaching extensions and corrections. PostgreSQL 18 documentation is the reference baseline for version-sensitive examples; check your deployed version. The examples are reasoned through; they have not been executed against a PostgreSQL server here.

## How to use these notes

- **2-minute mode:** Read §1 and the key takeaways in §19.
- **10-minute mode:** Study the roadmap, the recurring data set, the query-processing order (§8), joins (§10), and the cheat sheet (§18).
- **Deep-learning mode:** Work through the modules and run the examples in a disposable PostgreSQL database. Attempt interview questions and exercises before reading solutions.

---

## 1. Quick overview — understand SQL in 60 seconds

Imagine you are building a video application. Users upload videos, channels publish them, and viewers follow creators. Your React application shows the data, but something must store it permanently, validate it, and retrieve it efficiently.

A relational database does this through tables and relationships. SQL lets you:

1. Define the structure: which tables, columns, and rules exist.
2. Store and change data: create, update, and delete rows.
3. Retrieve data: filter, sort, combine, and analyze rows.
4. Protect data: enforce constraints, permissions, and transactions.
5. Improve access: create indexes based on how the application reads data.

```sql
SELECT title
FROM videos
WHERE duration_seconds > 90;
```

Read it as: **Give me the titles of videos longer than 90 seconds.** You do not tell the database which disk blocks to read or what algorithm to use. The database chooses a plan.

That distinction between **what** and **how** is the foundation of declarative SQL.

## 2. Learning roadmap

| Level | Concepts | Outcome |
|---|---|---|
| Must know | Tables, rows, columns, SELECT, WHERE, NULL, data types | Retrieve and understand data |
| Practical | DDL, CRUD, keys, constraints, transactions | Build safe backend persistence |
| Intermediate | Filtering, expressions, aggregation, pagination, joins | Build API endpoints and reports |
| Production | Indexes, EXPLAIN, security, driver/ORM, concurrency | Diagnose and prevent real incidents |
| Further depth | MVCC, window functions, isolation, migrations, query planning | Reason about performance and correctness |

```mermaid
flowchart TD
    A[Relational model] --> B[Types and constraints]
    B --> C[CRUD and transactions]
    C --> D[Filtering and aggregation]
    D --> E[Joins and reusable queries]
    E --> F[Indexes and query plans]
    F --> G[Production backend]
```

## 3. Background — SQL, databases, and backend applications

### 3.1 Database vocabulary

| Term | Simple meaning | Example |
|---|---|---|
| Database | Organized persistent data | Video platform data |
| DBMS | Software that manages databases | PostgreSQL, MySQL |
| Table | Named collection of similarly structured rows | videos |
| Row (record) | One item | One uploaded video |
| Column (attribute) | A characteristic of the item | title |
| Schema | Structure of tables, types, and other objects; also a namespace in PostgreSQL | public.videos |
| Query | Request for a result | Find videos over 90 seconds |
| Statement | An SQL instruction, including data-changing commands | INSERT, SELECT |
| Result set | Rows returned by a statement | Matching video titles |
| Primary key | Unique identity of a row | video_id |
| Foreign key | Relationship that references an existing key in another or the same table | channel_id |

A table resembles a TypeScript array of objects, but the database also coordinates multiple writers, stores data durably, enforces constraints, and can execute queries without loading all rows into your application.

**Analogy:** The database is a library; a table is a collection of books; an index is a searchable catalog. Unlike a simple library catalog, the database automatically maintains the index and controls which transactions can see a row.

### 3.2 SQL is declarative, not an imperative loop

In JavaScript:

```js
videos.filter(v => v.durationSeconds > 90).map(v => v.videoId);
```

In SQL:

```sql
SELECT video_id FROM videos WHERE duration_seconds > 90;
```

Both describe the desired output, but the JavaScript example operates on existing in-memory data. SQL is sent to an engine that can choose whether to scan rows, use an index, or combine different operations.

```mermaid
flowchart TD
    A[SQL statement] --> B[Parse and validate]
    B --> C[Rewrite and plan]
    C --> D[Choose access paths]
    D --> E[Execute plan]
    E --> F[Return rows]
```

**Additional Engineering Insight:** PostgreSQL's optimizer uses estimated costs and statistics to choose a plan. It does not guarantee the globally fastest possible strategy. Stale statistics or inaccurate cardinality estimates can lead to poor choices.

### 3.3 Standard SQL versus dialects

SQL concepts transfer across PostgreSQL, MySQL, SQL Server, Oracle, SQLite, and other relational systems. The dialect determines exact syntax and behavior.

| Feature | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Generated integer identity | GENERATED AS IDENTITY | AUTO_INCREMENT | IDENTITY |
| Limit rows | LIMIT or FETCH | LIMIT | TOP or OFFSET/FETCH |
| Concatenate strings | \|\| | CONCAT() | CONCAT() or + |
| Procedural language | PL/pgSQL | Stored routines | T-SQL |
| Case-insensitive pattern | ILIKE | Depends on collation | Depends on collation |

**Technical Correction:** The transcript estimates very high percentage similarity across databases. No universal percentage is reliable. Core relational reasoning transfers well; types, functions, transaction behavior, DDL, and optimization can differ substantially.

### 3.4 Three ways programming languages fit together

- **SQL:** communicates with the database directly.
- **Application language:** JavaScript/TypeScript, Python, Rust, Go, etc.; handles HTTP, business logic, authorization and responses.
- **Database-side procedural language:** PL/pgSQL in PostgreSQL, T-SQL in SQL Server or PL/SQL in Oracle. Use for selected functions and triggers. PostgreSQL can also support languages such as PL/Python when installed; availability and security restrictions matter.

```mermaid
sequenceDiagram
    participant UI as React
    participant API as Node.js API
    participant DB as PostgreSQL
    UI->>API: GET /videos
    API->>DB: Parameterized SELECT via driver
    DB-->>API: Matching rows
    API-->>UI: JSON response
```

A **driver** such as node-postgres (pg) sends commands and receives results. An **ORM** such as Prisma or TypeORM exposes objects, models, and methods that typically produce SQL underneath.

Illustrative Prisma-style query:

```ts
const videos = await prisma.video.findMany({
  where: { durationSeconds: { gt: 90 } },
  select: { videoId: true },
});
```

This assumes a mapped model with those names. The result is conceptually equivalent to the raw SQL filter, but generated SQL and network round trips depend on the ORM.

| Raw SQL | ORM |
|---|---|
| Explicit control over query shape | Convenient typed CRUD and relations |
| Complex analytics are straightforward to express | May struggle with complex reporting |
| More manual mapping and schema coordination | Abstraction, migrations and mapping support |
| Still requires parameterization | Still requires query inspection and correct authorization |

**Production rule:** Learn SQL even if you use an ORM. Otherwise it is hard to diagnose N+1 queries, slow joins, or transaction bugs.

### 3.5 Naming and statement conventions

Use lowercase snake_case identifiers and uppercase SQL keywords for readability.

```sql
SELECT video_id, title FROM videos;
-- Single-line comment
/* Multi-line comment */
```

PostgreSQL normalizes unquoted identifiers to lowercase; quoted identifiers preserve their spelling. Double quotes identify names; single quotes delimit strings. To write a single quote within a string, double it: 'O''Brien'. Dialects vary. Snake_case reduces the need for quoting. Singular versus plural table names is a team convention, not a correctness rule.

## 4. Your practice database

Run this setup once in a **new disposable database**. All subsequent examples refer to this initial state unless otherwise stated.

```sql
CREATE TABLE channels (
    channel_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL UNIQUE
);

CREATE TABLE videos (
    video_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title text NOT NULL,
    slug text NOT NULL UNIQUE CHECK (length(slug) BETWEEN 1 AND 50),
    duration_seconds integer CHECK (duration_seconds >= 0),
    channel_id integer REFERENCES channels(channel_id) ON DELETE CASCADE,
    created_at timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO channels (name)
VALUES ('Code Lab'), ('Web Studio'), ('Empty Channel');

INSERT INTO videos (title, slug, duration_seconds, channel_id)
VALUES
    ('SQL basics', 'sql-basics', 600, 1),
    ('SQL advanced', 'sql-advanced', 750, 1),
    ('React basics', 'react-basics', 120, 2),
    ('Node basics', 'node-basics', 900, 2),
    ('Draft video', 'draft-video', NULL, NULL),
    ('PostgreSQL crash course', 'postgresql-crash-course', 1900, 1);
```

Expected initial videos (assuming fresh tables):

| video_id | title | duration_seconds | channel_id |
|---:|---|---:|---:|
| 1 | SQL basics | 600 | 1 |
| 2 | SQL advanced | 750 | 1 |
| 3 | React basics | 120 | 2 |
| 4 | Node basics | 900 | 2 |
| 5 | Draft video | NULL | NULL |
| 6 | PostgreSQL crash course | 1900 | 1 |

The nullable channel and duration are intentional for learning unmatched joins and missing values. In an application requiring every published video to have both, enforce stricter rules. Discard or roll back exercises that change this baseline.

## 5. SQL command families: organize, don't memorize

| Family | Meaning | Typical statements |
|---|---|---|
| DDL | Data definition: structure | CREATE, ALTER, DROP |
| DML | Data manipulation: rows | INSERT, UPDATE, DELETE |
| DQL | Querying data | SELECT |
| DCL | Access control | GRANT, REVOKE |
| TCL | Transaction control | BEGIN, COMMIT, ROLLBACK |

These are educational categories of SQL, not separate syntax modes. SELECT is often also classified under DML.

### 5.1 DDL — building the structure

CREATE TABLE defines a table. Each column gets a type and optionally rules. In §4, identity generation supplies IDs automatically; the primary key makes them unique.

```sql
ALTER TABLE videos ADD COLUMN description text;
```

All rows now logically have a description column; existing rows see NULL if no value/default is provided. The physical storage strategy is database-dependent.

```sql
-- Do not run against valuable data.
DROP TABLE videos;
-- DROP DATABASE practice_db; -- removes an entire database
```

DROP removes a database object, not merely its contents. DELETE removes selected rows, leaving the table. TRUNCATE removes all rows subject to its own locking and foreign-key rules.

**Technical Correction:** PostgreSQL permits transactional rollback for many DDL commands, including DROP TABLE before commit. Not every DDL operation is transactional, and other engines may implicitly commit. Never depend on rollback after a destructive command has committed. Backups and rehearsed restore procedures are separate safeguards.

### 5.2 CRUD and the safest habits

CRUD = Create, Read, Update, Delete. SQL maps those data operations to INSERT, SELECT, UPDATE, DELETE.

```sql
-- Create one video and return the generated id (PostgreSQL).
INSERT INTO videos (title, slug, duration_seconds, channel_id)
VALUES ('API basics', 'api-basics', 480, 2)
RETURNING video_id;

-- Create multiple rows in a single statement.
INSERT INTO videos (title, slug, duration_seconds, channel_id)
VALUES ('HTTP', 'http', 300, 1),
       ('REST', 'rest', 500, 1);

-- Read specific columns.
SELECT video_id, title FROM videos WHERE video_id = 1;

-- Update exactly one existing row using its primary key.
UPDATE videos SET title = 'SQL fundamentals' WHERE video_id = 1
RETURNING video_id, title;

-- Delete one row (demonstration only).
DELETE FROM videos WHERE video_id = 2 RETURNING video_id;
```

SQL INSERT lists columns explicitly; omitted identity/default columns receive generated values. Required columns without defaults must be supplied. RETURNING returns affected rows, useful for creating API responses or checking ownership-sensitive updates.

**Rule:** UPDATE and DELETE without WHERE affect all eligible rows.

Safe manual workflow:

```sql
BEGIN;
SELECT video_id, title FROM videos WHERE duration_seconds < 60;
SELECT COUNT(*) FROM videos WHERE duration_seconds < 60;
DELETE FROM videos WHERE duration_seconds < 60 RETURNING video_id;
ROLLBACK; -- practice; use COMMIT only after verified authorized changes
```

**Additional Engineering Insight:** Previewing a predicate is helpful, but under PostgreSQL's usual Read Committed isolation another writer can change rows before the DELETE. For strictly controlled operations, consider row locks, repeated predicates, authorization filters, affected-row checks or a suitable isolation strategy. Use primary keys for specific-row changes.

Mnemonic: create/alter/drop **table** changes structure; insert into/update/delete from **rows** changes data.

## 6. Data types — decide what the data means

Storing numbers as strings makes comparisons surprising. For text '1', '11', '2', lexical order is 1, 11, 2; numeric order is 1, 2, 11. Types affect comparison, storage, precision, validation, and operations.

| PostgreSQL type | Use |
|---|---|
| smallint, integer, bigint | 16-, 32-, 64-bit signed whole numbers |
| numeric(p,s) / decimal(p,s) | Exact decimal arithmetic within declared precision/scale |
| real / float4 | Approximate 32-bit floating point |
| double precision / float8 | Approximate 64-bit floating point |
| text | Variable-length strings; no declared length |
| varchar(n) | Strings with a maximum length |
| char(n) | Fixed-length, blank-padded text |
| boolean | true or false (or NULL when nullable) |
| date | Birthday or calendar date |
| time | Time of day, e.g. 09:00 |
| timestamp | Civil/local date and time, without time zone |
| timestamptz | A globally comparable instant |
| uuid | 128-bit identifiers |
| jsonb | Parsed, queryable JSON structures |
| bytea | Binary bytes |
| integer[] | Array of integers |
| vector | Embeddings via an installed extension such as pgvector |

**Technical Correction:** PostgreSQL float without precision means double precision; float(p) selects precision based on p. Prefer explicit real or double precision for clarity. Numeric is exact for representable decimal values, but operations may still round to a specified scale. PostgreSQL text and unconstrained varchar are broadly similar; a declared maximum should reflect a real domain rule.

### 6.1 Money and precision

Do not store money using approximate floating-point values when exact cents matter. Two common patterns:

```sql
-- Exact amount with 2 fractional digits.
amount numeric(12,2) NOT NULL CHECK (amount >= 0)

-- Or integer minor units with clearly defined currency.
amount_minor bigint NOT NULL CHECK (amount_minor >= 0)
```

For a hypothetical USD amount of 5.00, amount_minor = 500. Keep currency in a separate column; not all currencies have two minor-unit digits. In JavaScript, do not blindly coerce large bigint or numeric values into Number; preserve decimal/string representation or use an appropriate exact-arithmetic strategy.

### 6.2 Time and time zones

| Requirement | Type |
|---|---|
| User's birthday | date |
| Store opens at 09:00 every day | time (+ business zone separately) |
| Login occurred at a precise instant | timestamptz |
| Local appointment before resolving its zone | timestamp (+ IANA zone separately) |

```sql
SELECT '2026-12-08 18:00:00+05:30'::timestamptz
       AT TIME ZONE 'UTC' AS utc_time;
-- 2026-12-08 12:30:00 (UTC wall-clock result)
```

**Technical Correction:** Plain timestamp does not by itself identify an instant; zone offsets in input cast to that type may be ignored. TIMESTAMPTZ represents an instant and displays using the session's time zone; it does not retain the original timezone label. A recurring local time needs an independent zone to handle daylight-saving rules.

```sql
created_at timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP
```

A DEFAULT supplies a value on insert (or explicit DEFAULT), not on all future UPDATEs. Maintain updated_at using application updates or a database trigger. CURRENT_TIMESTAMP/NOW() is stable at the PostgreSQL transaction start; clock_timestamp() reads the actual wall-clock time.

### 6.3 Identity columns and UUIDs

```sql
-- Single database, compact key.
id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY

-- Random UUID generation.
id uuid PRIMARY KEY DEFAULT gen_random_uuid()

-- PostgreSQL 18+.
id uuid PRIMARY KEY DEFAULT uuidv7()
```

| Integer identity | UUID v4 | UUID v7 |
|---|---|---|
| Compact and simple | Random distributed IDs | Time-ordered distributed IDs |
| One database/sequence allocation | Larger index; random insert order | Better locality for many insert workloads |
| Sequence gaps are normal | Collisions extremely unlikely, not impossible | Reveals approximate generation time |

**Version Note:** PostgreSQL 18 provides built-in uuidv4() and uuidv7(); gen_random_uuid() generates v4. The uuid type does not force any UUID version. Check availability if using older servers. Multi-node systems can also allocate integer ranges or use centralized ID services. UUIDs are not authorization tokens.

### 6.4 JSON, binary files, arrays, and specialized types

```sql
ALTER TABLE videos ADD COLUMN metadata jsonb;
-- Example value:
-- {"source":"web","tags":["sql","backend"]}
SELECT metadata->>'source' AS source FROM videos;
```

JSONB helps with variable attributes and event snapshots; dedicated columns and relations make stable business fields, joins, constraints and reporting easier. JSONB may be indexed with appropriate GIN or expression indexes. Do not put every attribute in JSON merely to avoid schema design.

For small binary data, bytea can make transactional consistency convenient. For large media, object storage plus a durable metadata row/object key is often a better operational fit. Consider access controls, orphan cleanup and backups.

Arrays are useful for small values treated as a unit. Prefer a relationship table for independently queryable entities or references that need foreign keys. Extensions such as pgvector can support embedding similarity for RAG applications, but are not core vector types on PostgreSQL 18; confirm the extension, distance metric, index type, and relevance requirements.

## 7. Constraints and relationships — the database protects truth

A TypeScript type or frontend Zod schema is not enough: scripts, other APIs, imports and concurrent requests can bypass the frontend. Keep permanent invariants in the database.

| Rule | Purpose |
|---|---|
| NOT NULL | A value is required |
| UNIQUE | Prevent conflicting equal key values |
| PRIMARY KEY | A unique, non-null identity; one key constraint per table, possibly multiple columns |
| REFERENCES | Referenced non-null key values must match a row |
| CHECK | Validate a condition on the row |
| DEFAULT | Supply a missing insert value; not a validation rule |

From §4, slug must be unique, non-null and 1–50 characters. Duplicate slugs fail; negative duration fails; NULL duration passes because the CHECK result is unknown and NOT NULL is not specified.

**Technical Correction:** CHECK rejects false, not unknown; add NOT NULL when a value is mandatory. PostgreSQL UNIQUE normally permits multiple NULLs (NULLS NOT DISTINCT is an available alternative in supported versions). PRIMARY KEY and UNIQUE create supporting unique indexes automatically in PostgreSQL.

### Relationship model

```mermaid
erDiagram
    CHANNELS o|--o{ VIDEOS : publishes
    USERS ||--o{ SUBSCRIPTIONS : subscriber
    USERS ||--o{ SUBSCRIPTIONS : creator
    CHANNELS {
        int channel_id PK
        text name
    }
    VIDEOS {
        int video_id PK
        int channel_id FK
        text title
    }
    USERS {
        int user_id PK
        text username
    }
    SUBSCRIPTIONS {
        int subscriber_id PK, FK
        int creator_id PK, FK
    }
```

A channel can publish many videos. Each video has zero or one channel in our learning schema, because channel_id is nullable. It would be mandatory if NOT NULL were added. One-to-one usually requires a unique foreign key. Many-to-many uses a junction table.

### 7.1 Foreign key deletion policy

| ON DELETE action | Behavior |
|---|---|
| CASCADE | Delete referencing child rows |
| RESTRICT | Refuse a delete that still has dependent rows |
| NO ACTION | Enforce referential integrity, with timing affected by deferrability |
| SET NULL | Keep child; clear referencing columns (must permit NULL) |
| SET DEFAULT | Set child FK to default, which must still satisfy the FK |

ON UPDATE has corresponding options when a referenced key changes. CASCADE may be right for videos owned exclusively by a channel, but dangerous if the children are retained audit records. Choose lifecycle rules deliberately.

**Production habit:** Verify authorization in the API first, then constraints at the database. Prefer stable identifiers for joins; names may change. If slugs only need to be unique within each channel, use UNIQUE(channel_id, slug) rather than globally unique slugs, with a deliberate nullable-channel policy.

## 8. Writing queries: selection, projection and filtering

Projection decides **columns**; selection decides **rows**. A result set is not necessarily unique or sorted; SQL normally preserves duplicates unless you request DISTINCT.

```sql
SELECT video_id, duration_seconds
FROM videos
WHERE duration_seconds > 90
ORDER BY video_id;
```

Baseline result: IDs 1, 2, 3, 4, 6. ID 5 is excluded because comparing NULL to 90 gives unknown.

SELECT * retrieves all columns. Good for exploratory work in local databases; explicit projections are better for APIs to reduce overfetching and accidental exposure when schemas evolve.

### 8.1 Logical query processing order

Written syntax and logical evaluation order are different.

```mermaid
flowchart TD
    A[FROM and JOIN] --> B[WHERE rows]
    B --> C[GROUP BY]
    C --> D[HAVING groups]
    D --> E[SELECT expressions]
    E --> F[DISTINCT]
    F --> G[ORDER BY]
    G --> H[LIMIT and OFFSET]
```

This conceptual order explains why an aggregate cannot normally be used in WHERE, and why a SELECT alias is usually unavailable there. PostgreSQL may optimize, reorder physical operations, or support aliases in ORDER BY and GROUP BY; use a subquery or CTE when a computed column must be filtered.

### 8.2 Predicates and NULL

```sql
SELECT title FROM videos
WHERE duration_seconds BETWEEN 120 AND 900
  AND channel_id IN (1, 2);

SELECT title FROM videos
WHERE (channel_id = 1 OR channel_id = 2)
  AND duration_seconds IS NOT NULL;
```

BETWEEN is inclusive. AND requires both conditions true; OR accepts either true. AND binds tighter than OR, so parentheses make intent clear. Use IS NULL and IS NOT NULL — never = NULL.

| Expression | Result |
|---|---|
| NULL = NULL | UNKNOWN |
| NULL > 90 | UNKNOWN |
| NULL IS NULL | TRUE |
| FALSE AND UNKNOWN | FALSE |
| TRUE OR UNKNOWN | TRUE |

WHERE only retains TRUE. NULL represents missing or unknown information, not the numeric zero or empty string. NOT IN can unexpectedly exclude everything when its list/subquery contains NULL; consider NOT EXISTS with appropriate correlation.

### 8.3 Pattern searching

```sql
SELECT title, duration_seconds
FROM videos
WHERE title LIKE '%basics'
  AND duration_seconds IS NOT NULL
ORDER BY duration_seconds DESC, video_id DESC
LIMIT 2 OFFSET 0;
```

Expected: Node basics (900), SQL basics (600).

| Pattern | Meaning | Example match |
|---|---|---|
| 'SQL%' | Starts with SQL | SQL advanced |
| '%basics' | Ends with basics | React basics |
| '%SQL%' | Contains SQL | PostgreSQL crash course |
| '_at' | Exactly one character then at | cat, bat |
| '%at' | Zero or more characters before at | cat, chat, at |

PostgreSQL ILIKE performs case-insensitive matching; ~ matches POSIX regular expressions; ~* is case-insensitive regex. LIKE case behavior elsewhere can depend on collation. Example: title ~ 'basics$' matches the end. Escape literal wildcard characters when search terms should be interpreted literally.

**Additional Engineering Insight:** Leading wildcards often cannot use ordinary B-tree range lookup. If full substring search is a frequent workload, measure and consider an appropriate trigram or full-text index rather than fetching every row into Node.js.

### 8.4 Sorting and pagination

ORDER BY duration_seconds DESC puts larger durations first (PostgreSQL may place NULL first in descending order; choose NULLS LAST if needed). ASC is ascending. Without ORDER BY no stable output order is promised.

```sql
SELECT video_id, title
FROM videos
WHERE channel_id = 1
ORDER BY video_id DESC
LIMIT 2 OFFSET 0;
-- IDs 6, 2

SELECT video_id, title
FROM videos
WHERE channel_id = 1
ORDER BY video_id DESC
LIMIT 2 OFFSET 2;
-- ID 1
```

Offset pagination is simple but deep offsets can discard many rows; inserts/deletes between requests may cause skips or duplicates.

**Keyset/cursor pagination — Additional Engineering Insight:**

```sql
SELECT video_id, title, created_at
FROM videos
WHERE channel_id = 1
  AND (created_at, video_id) <
      ('2026-12-08T12:00:00Z'::timestamptz, 6)
ORDER BY created_at DESC, video_id DESC
LIMIT 20;
```

The cursor values represent the last row of the previous page (illustrative, not the seed's actual timestamp). The unique tie-breaker prevents ambiguous boundaries. Use an opaque cursor holding both fields and validate it. Keyset works well for next/previous feeds, not arbitrary page jumps; concurrent updates can still move rows between pages. Match the index to filters and ordering.

## 9. Transforming and aggregating results

### 9.1 Expressions, aliases, COALESCE and CASE

```sql
SELECT
    UPPER(title) AS title,
    COALESCE(duration_seconds, 0) / 60.0 AS minutes,
    CASE
        WHEN duration_seconds >= 900 THEN 'long'
        WHEN duration_seconds < 900 THEN 'short'
        ELSE 'unknown'
    END AS size
FROM videos
ORDER BY video_id;
```

Sample result (rounded for display):

| title | minutes | size |
|---|---:|---|
| SQL BASICS | 10 | short |
| SQL ADVANCED | 12.5 | short |
| REACT BASICS | 2 | short |
| NODE BASICS | 15 | long |
| DRAFT VIDEO | 0 | unknown |
| POSTGRESQL CRASH COURSE | 31.67 | long |

UPPER transforms the returned string. AS gives a result column a readable name. COALESCE returns the first non-null argument. CASE chooses a result using the first matching WHEN, or ELSE.

**Technical Correction:** Integer/integer division can truncate fractions in PostgreSQL. Use 60.0 for a decimal result. The original strict >900 and <900 conditions leave exactly 900 in the ELSE branch; this reconstruction explicitly defines 900 as long. COALESCE to zero is a display decision: avoid confusing unknown duration with actual zero in analytics. These expressions do not change the stored rows.

### 9.2 Aggregation: many rows, one summary

```sql
SELECT COUNT(*) AS total,
       COUNT(duration_seconds) AS measured,
       SUM(duration_seconds) AS total_seconds,
       AVG(duration_seconds) AS average_seconds,
       MIN(duration_seconds) AS shortest,
       MAX(duration_seconds) AS longest,
       COUNT(DISTINCT channel_id) AS channels
FROM videos;
```

Expected: total 6, measured 5, total_seconds 4270, average_seconds 854, shortest 120, longest 1900, channels 2.

COUNT(*) counts rows; COUNT(column) ignores NULL. AVG/SUM/MIN/MAX ignore NULL inputs. COUNT for zero rows returns zero; most other aggregates return NULL. COUNT(DISTINCT expression) counts different non-null values.

### 9.3 GROUP BY and HAVING

```sql
SELECT channel_id,
       COUNT(*) AS video_count,
       COUNT(duration_seconds) AS measured,
       AVG(duration_seconds) AS average_seconds
FROM videos
GROUP BY channel_id
ORDER BY channel_id NULLS LAST;
```

| channel_id | video_count | measured | average_seconds |
|---:|---:|---:|---:|
| 1 | 3 | 3 | 1083.33… |
| 2 | 2 | 2 | 510 |
| NULL | 1 | 0 | NULL |

Think of sorting videos into buckets by channel, then calculating one result per bucket. No GROUP BY with aggregates means treat the qualifying data as one group. GROUP BY can also form distinct groups without aggregate functions.

```sql
-- Channels with at least two videos of 10 minutes or longer.
SELECT channel_id, COUNT(*) AS long_video_count,
       AVG(duration_seconds) AS average_seconds
FROM videos
WHERE duration_seconds >= 600
GROUP BY channel_id
HAVING COUNT(*) >= 2;
```

Expected: channel 1, count 3, average 1083.33… . Channel 2 has two videos overall, but only one qualifying video, so HAVING rejects it.

**Technical Correction:** The transcript says aggregates and row-level columns cannot mix. They can when columns are grouped (or PostgreSQL can establish a supported functional dependency, such as grouping by a table's primary key). A window function such as COUNT(*) OVER (PARTITION BY channel_id) is another way to retain individual rows while showing group counts.

| WHERE | HAVING |
|---|---|
| Filters input rows before grouping | Filters groups after aggregates |
| duration_seconds >= 600 | COUNT(*) >= 2 |
| Removes nonqualifying videos | Removes channels with too few qualifying videos |

## 10. Joins — combining relational data

A foreign key enforces the relationship; a JOIN reads related data together. Both are useful independently: SQL can join on expressions without a foreign key, but validity is no longer guaranteed by that relationship.

```sql
SELECT c.name AS channel, v.title
FROM channels AS c
JOIN videos AS v ON c.channel_id = v.channel_id
ORDER BY c.channel_id, v.video_id;
```

The result includes five matched videos. The draft has no channel, and Empty Channel has no videos, so both are absent in an INNER JOIN.

```sql
SELECT c.name AS channel, v.title
FROM channels c
LEFT JOIN videos v ON c.channel_id = v.channel_id
ORDER BY c.channel_id, v.video_id;
```

| channel | title |
|---|---|
| Code Lab | SQL basics |
| Code Lab | SQL advanced |
| Code Lab | PostgreSQL crash course |
| Web Studio | React basics |
| Web Studio | Node basics |
| Empty Channel | NULL |

Swap the table order and use FROM videos v LEFT JOIN channels c to include the channel-less draft. RIGHT JOIN preserves the right side; FULL OUTER JOIN preserves unmatched rows from both; CROSS JOIN forms every pair.

| Join | Preserved rows |
|---|---|
| INNER | Matching pairs only |
| LEFT | All left rows plus matching right rows |
| RIGHT | All right rows plus matching left rows |
| FULL | Matches and unmatched rows from both sides |
| CROSS | All left × right combinations |

### 10.1 Why outer joins are easy to get wrong

```sql
-- Incorrect if you need all channels, even without long videos.
SELECT c.name, v.title
FROM channels c
LEFT JOIN videos v ON c.channel_id = v.channel_id
WHERE v.duration_seconds >= 600;

-- Preserve channels while joining only qualifying videos.
SELECT c.name, v.title
FROM channels c
LEFT JOIN videos v
  ON c.channel_id = v.channel_id
 AND v.duration_seconds >= 600;
```

The first WHERE removes NULL-extended rows. The second ON predicate restricts matching children while preserving each parent.

```sql
SELECT c.name, COUNT(v.video_id) AS video_count
FROM channels c
LEFT JOIN videos v ON c.channel_id = v.channel_id
GROUP BY c.channel_id, c.name
ORDER BY c.channel_id;
```

Expected counts: 3, 2, 0. COUNT(*) would incorrectly count the NULL-extended placeholder for Empty Channel as 1.

### 10.2 Many-to-many and self-referencing relationships

Users can follow many creators; creators can have many followers. Both roles reference the users table.

```sql
CREATE TABLE users (
    user_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username text NOT NULL UNIQUE
);
CREATE TABLE subscriptions (
    subscriber_id integer REFERENCES users(user_id) ON DELETE CASCADE,
    creator_id integer REFERENCES users(user_id) ON DELETE CASCADE,
    PRIMARY KEY (subscriber_id, creator_id),
    CHECK (subscriber_id <> creator_id)
);
INSERT INTO users (username) VALUES ('Anna'), ('Ben'), ('Cam');
INSERT INTO subscriptions (subscriber_id, creator_id)
VALUES (1, 2), (1, 3), (2, 1);

SELECT a.username AS subscriber, b.username AS creator
FROM subscriptions s
JOIN users a ON a.user_id = s.subscriber_id
JOIN users b ON b.user_id = s.creator_id
ORDER BY s.subscriber_id, s.creator_id;
```

| subscriber | creator |
|---|---|
| Anna | Ben |
| Anna | Cam |
| Ben | Anna |

There are two physical tables but three logical table references. Aliases identify the two user roles. The composite PK prevents duplicate follows. The CHECK prevents self-subscriptions. These integrity rules extend the transcript's conceptual design.

**Additional Engineering Insight:** Beware of row multiplication when joining unrelated one-to-many collections. Joining a channel's 3 videos and 4 followers without preaggregation can produce 12 pairs. Count distinct keys or aggregate each collection to the required grain first. Joins produce matching rows, not nested object graphs automatically.

## 11. Views and CTEs — make complicated SQL readable

### 11.1 A view is a named query

```sql
CREATE VIEW subscription_list AS
SELECT a.user_id AS subscriber_id,
       a.username AS subscriber,
       b.user_id AS creator_id,
       b.username AS creator
FROM subscriptions s
JOIN users a ON a.user_id = s.subscriber_id
JOIN users b ON b.user_id = s.creator_id;

SELECT creator
FROM subscription_list
WHERE subscriber_id = 1
ORDER BY creator;
```

Expected: Ben, Cam. Filter by stable IDs, particularly when display names can be duplicated. A normal view stores the query definition rather than precomputed rows. Some simple views are updatable; complex joins generally need special handling for writes.

### 11.2 CTEs separate query stages

A common table expression (CTE) is a named result within one statement. It is useful for reading complex queries step by step.

```sql
WITH long_videos AS (
    SELECT channel_id, duration_seconds
    FROM videos
    WHERE duration_seconds >= 600
),
channel_stats AS (
    SELECT channel_id, COUNT(*) AS video_count
    FROM long_videos
    GROUP BY channel_id
)
SELECT c.name, s.video_count
FROM channel_stats s
JOIN channels c ON c.channel_id = s.channel_id
WHERE s.video_count >= 2;
```

Expected: Code Lab, 3.

| Construct | Scope | Main use |
|---|---|---|
| Subquery | One statement | Local nested computation |
| CTE (WITH) | One statement | Readable stages, recursion |
| View | Persistent definition | Shared read logic |
| Materialized view | Persistent stored result | Expensive reports tolerating refresh lag |

**Additional Engineering Insight:** PostgreSQL may inline or materialize nonrecursive CTEs based on query characteristics and version; a CTE is not guaranteed to speed up queries. A materialized view needs an explicit refresh strategy. An ordinary view is not automatically a security boundary; verify privileges and view security semantics.

## 12. Transactions — protect multi-step operations

A database transaction is a unit of work. Either every required change succeeds together, or none of those changes should become permanent.

Imagine an account transfer: debit one account, credit another. Committing the debit and crashing before the credit would corrupt the business state. Another example is creating a video and its related audit entry in the same operation.

```mermaid
flowchart TD
    A[BEGIN] --> B[Debit sender]
    B --> C[Credit recipient]
    C --> D{All checks passed?}
    D -->|Yes| E[COMMIT]
    D -->|No| F[ROLLBACK]
```

### 12.1 Transaction commands

```sql
BEGIN;
UPDATE videos SET title = 'Revised title' WHERE video_id = 1;
SELECT title FROM videos WHERE video_id = 1;
ROLLBACK; -- discard your change
-- Original title remains SQL basics.
```

COMMIT persists the changes; ROLLBACK abandons the transaction before commit. Many clients use autocommit, meaning individual successful statements commit unless grouped explicitly. Use the same session for the full transaction.

**Technical Correction:** An error in an explicit PostgreSQL transaction generally leaves it in a failed state until rollback (or rollback to a suitable savepoint). The application must handle it. An UPDATE matching zero rows may succeed at the SQL level even though the business operation failed. Check affected rows and roll back when invariants are not met.

### 12.2 ACID — the guarantees behind a transaction

**Additional Engineering Insight**

| Property | Meaning | Example |
|---|---|---|
| Atomicity | Required writes succeed or fail as a unit | Both account updates or neither |
| Consistency | Correct transactions preserve enforced invariants | Balance constraint remains valid |
| Isolation | Concurrent transactions interact under a defined visibility model | Another writer cannot see dirty uncommitted changes |
| Durability | Acknowledged commits survive failures within configured guarantees | Restart does not normally lose a committed transfer |

ACID does not mean every transaction runs alone or that application business rules are magically correct. PostgreSQL uses multi-version concurrency control (MVCC): queries see row versions according to snapshots. Locks coordinate conflicting changes; write-ahead logging (WAL) supports crash recovery. Durability depends on settings, storage and replication architecture.

### 12.3 Node.js transaction example

**Additional Engineering Insight:** A compact learning example using node-postgres (pg). Create an accounts table in a disposable database. Amounts are hypothetical integer minor units.

```sql
CREATE TABLE accounts (
    account_id integer PRIMARY KEY,
    balance_minor bigint NOT NULL CHECK (balance_minor >= 0)
);
INSERT INTO accounts VALUES (1, 1000), (2, 300);
```

```ts
import { Pool } from 'pg';
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function transfer(from: number, to: number, amount: number) {
  if (!Number.isSafeInteger(amount) || amount <= 0 || from === to ||
      !Number.isSafeInteger(from) || !Number.isSafeInteger(to)) {
    throw new Error('Invalid transfer');
  }

  const client = await pool.connect();
  let discard = false;
  try {
    await client.query('BEGIN');

    // Lock both existing accounts in consistent order.
    const locked = await client.query(
      'SELECT account_id FROM accounts WHERE account_id IN ($1, $2) ORDER BY account_id FOR UPDATE',
      [from, to],
    );
    if (locked.rowCount !== 2) throw new Error('Account not found');

    const debit = await client.query(
      'UPDATE accounts SET balance_minor = balance_minor - $1 WHERE account_id = $2 AND balance_minor >= $1',
      [amount, from],
    );
    if (debit.rowCount !== 1) throw new Error('Insufficient balance');

    const credit = await client.query(
      'UPDATE accounts SET balance_minor = balance_minor + $1 WHERE account_id = $2',
      [amount, to],
    );
    if (credit.rowCount !== 1) throw new Error('Credit failed');

    await client.query('COMMIT');
  } catch (error) {
    try {
      await client.query('ROLLBACK');
    } catch {
      discard = true; // do not reuse a potentially broken connection
    }
    throw error;
  } finally {
    client.release(discard);
  }
}
```

Expected behavior: transfer(1, 2, 500) changes balances to 500 and 800; a transfer of 1001 from account 1 on the initial seed fails without changing either balance.

Why this works:
- Each command uses the same checked-out client. Running BEGIN and later commands through separate pool.query calls is unsafe.
- Locks and conditional update coordinate concurrent transfers. A consistent lock order reduces deadlock risk but cannot eliminate all deadlocks.
- The row-count checks distinguish successful SQL from successful business outcomes.
- finally returns the connection, including on failures.

**Not production-ready financial software:** Real systems also need authentication and ownership checks, a currency-aware ledger, auditable immutable entries, idempotency keys, safe retry strategy, reconciliation, and careful handling of an unknown commit outcome (network failure after commit may leave the client unsure). Never retry a possibly committed business operation blindly.

Keep transactions short. Do not make slow third-party calls inside them. For reliably publishing events after a database write, learn the transactional outbox pattern.

### 12.4 Isolation and common anomalies

| Concept | Meaning |
|---|---|
| Dirty read | Seeing another transaction's uncommitted changes |
| Nonrepeatable read | A row changes between two reads in one transaction |
| Phantom read | Re-running a predicate finds a different qualifying set |
| Lost update | One writer unintentionally overwrites another writer's result |
| Deadlock | Transactions wait on each other's locks |

PostgreSQL Read Committed (usual default) has a fresh snapshot per statement; Repeatable Read uses a stable transaction snapshot and can reject conflicting writes; Serializable additionally detects unsafe serialization patterns and may abort a transaction for retry. PostgreSQL treats Read Uncommitted like Read Committed. No isolation level replaces correct constraints and business logic.

## 13. Indexes — performance comes from access patterns

Imagine finding every video for a channel among millions of rows. Without a suitable index, the database may scan the table. An index stores searchable key information and references to rows, making many selective lookups cheaper.

```sql
CREATE INDEX idx_videos_channel
ON videos (channel_id);

SELECT title FROM videos WHERE channel_id = 1;
```

```mermaid
flowchart TD
    A[Filter channel_id = 1] --> B[Index key lookup]
    B --> C[Matching row references]
    C --> D[Retrieve visible rows]
    A --> E[Alternative sequential scan]
    E --> D
```

PostgreSQL B-tree indexes support many equality, range, and ordering queries. A normal heap index lookup often visits the underlying table to retrieve remaining columns and verify visibility.

### 13.1 Which indexes exist automatically?

- PRIMARY KEY and UNIQUE create supporting unique indexes.
- A foreign key does **not** automatically create an index on the referencing child column in PostgreSQL. The referenced key already has a suitable uniqueness guarantee. Index the child when joins or parent updates/deletes benefit.
- Custom indexes should reflect actual WHERE, JOIN, and ORDER BY patterns.

**Trade-off:** Indexes consume storage, add write work, increase maintenance and may slow INSERT/UPDATE/DELETE. Do not index every column. A sequential scan can be cheaper when the table is tiny or a large fraction of rows is selected.

### 13.2 Covering indexes and index-only scans

```sql
CREATE INDEX idx_videos_channel_title
ON videos (channel_id) INCLUDE (title);
```

This stores title as a payload alongside the searchable channel_id. It can support an index-only scan for SELECT title FROM videos WHERE channel_id = 1.

**Technical Correction:** INCLUDE does not guarantee a heap-free execution. In PostgreSQL, the visibility map must indicate that relevant heap pages are all-visible; otherwise the engine checks table rows. Index type and query columns must also support index-only scans. The included title is not a search key. Evaluate whether the covering index should replace an overlapping simpler index.

### 13.3 Composite index for a feed

**Additional Engineering Insight**

```sql
CREATE INDEX idx_videos_channel_feed
ON videos (channel_id, created_at DESC, video_id DESC)
INCLUDE (title);
```

This aligns with channel equality, descending creation time and the unique paging tie-breaker. A B-tree's leading columns are usually important for restricting searchable ranges; don't assume a query on only the final column will be equally efficient. Included columns make the index larger, so measure whether they help.

| Index type | Common PostgreSQL use |
|---|---|
| B-tree | Equality, ordered ranges, sorting |
| GIN | Appropriate JSONB, array, text-search operators |
| GiST / SP-GiST | Specialized operator classes, spatial/range/search use cases |
| BRIN | Very large, physically correlated tables (e.g. append-oriented time data) |

### 13.4 EXPLAIN: learn how SQL actually runs

```sql
EXPLAIN
SELECT title FROM videos WHERE channel_id = 1;

EXPLAIN (ANALYZE, BUFFERS)
SELECT title FROM videos WHERE channel_id = 1;
```

EXPLAIN provides a plan with estimates. ANALYZE executes the query and records real timings and row counts; BUFFERS helps interpret page reads/hits. Use caution: EXPLAIN ANALYZE on modifying statements really performs the modification, and even read queries may be costly on production.

Read a plan from its leaf operations upward:

- Sequential Scan: reads a relation's pages and applies filters.
- Index Scan: locates matching index entries and reads needed tuples.
- Bitmap Heap Scan: combines candidate locations and reads corresponding heap pages.
- Nested Loop: may be good for a small outer input and indexed inner lookups.
- Hash Join: builds a hash table on an input; useful for many equality joins.
- Merge Join: uses ordered inputs.
- Sort, Aggregate, HashAggregate: organize/reduce intermediate rows.

Look at estimated versus actual rows, loops, I/O, expensive sorts, filter removals and execution latency. Costs are optimizer units, not milliseconds. Do not claim an index improved latency without measuring on realistic data. The six-row teaching table may naturally produce a sequential scan.

## 14. Production backend engineering: connect the pieces

**Additional Engineering Insight**

### 14.1 A safe read repository in Node.js

This is a learning-level repository function, not a full endpoint. The caller must authenticate the user and check permission to access the channel.

```ts
async function listChannelVideos(channelId: number, pageSize = 20) {
  if (!Number.isSafeInteger(channelId) || channelId <= 0 ||
      !Number.isInteger(pageSize) || pageSize < 1 || pageSize > 100) {
    throw new Error('Invalid filter');
  }

  const result = await pool.query(
    `SELECT video_id, title, duration_seconds, created_at
     FROM videos
     WHERE channel_id = $1
     ORDER BY created_at DESC, video_id DESC
     LIMIT $2`,
    [channelId, pageSize],
  );
  return result.rows;
}
```

Expected: at most pageSize records for the requested channel, deterministic ordering and no string-concatenated user input. Pass primitive values separately through placeholders. Dynamic SQL identifiers (like sort column names) should come from an explicit allowlist; placeholders normally represent values, not SQL syntax.

### 14.2 Production architecture and ownership

```mermaid
flowchart TD
    A[HTTP request] --> B[Controller and validation]
    B --> C[Service and authorization]
    C --> D[Repository and SQL]
    D --> E[Database constraints]
    E --> F[Response or error mapping]
```

- Validate input at API boundaries and enforce invariant rules in the database.
- Use least-privileged roles. An API runtime role should not normally own schema objects or have unrestricted DDL rights. A separate migration role can manage DDL.
- Use parameterized values rather than SQL interpolation. ORM usage alone does not secure raw query fragments.
- Scope authorization in queries too, e.g. WHERE video_id = $1 AND channel_id = $2 after validating access. Never trust a caller-supplied organization ID as proof of authorization.
- Reuse a bounded connection pool; avoid one new connection per request and size pools across all replicas.
- Map validation, uniqueness, missing resources and unexpected database failures to suitable API errors. Keep credentials and sensitive SQL parameter data out of logs.

Illustrative permissions (roles must already exist; review schema and sequence privileges separately):

```sql
GRANT SELECT ON videos TO api_reader;
REVOKE SELECT ON videos FROM api_reader;
```

### 14.3 Real-world performance troubleshooting checklist

1. Identify slow endpoints through latency/error metrics and traces; separate application time, pool wait and database execution.
2. Inspect actual SQL from the driver/ORM. Watch for N+1 calls, SELECT *, unnecessary joins, missing predicates and oversized results.
3. Inspect a representative query plan safely using EXPLAIN; use ANALYZE only when suitable.
4. Validate table statistics, row distributions, indexes, lock wait time, connection saturation and storage latency.
5. Change one factor; measure again at a realistic scale and compare correctness.
6. Keep query budgets, timeouts and monitoring in place.

Useful PostgreSQL observability concepts: pg_stat_activity for active sessions/waits, pg_stat_statements (when enabled) for workload summaries, slow-query logging, and table/index statistics. Pair these with API traces. Redact sensitive values.

### 14.4 Schema changes, testing and recovery

When adding a mandatory column to a large existing table, decide how old and new application versions coexist. An expand/backfill/contract sequence may be better than an immediate invasive change:

- Add a backward-compatible column or table.
- Deploy code that can handle both shapes.
- Backfill in manageable batches and verify results.
- Enforce constraints after validation and remove old structures only after compatibility is no longer needed.

DDL may acquire locks and interfere with production traffic. Assess locking behavior, migration time, disk space and rollback strategy on a realistic copy of data. PostgreSQL CREATE INDEX CONCURRENTLY reduces write blocking in applicable cases but has operational restrictions (including not running inside an explicit transaction block); test that migration separately.

Test both happy and failure paths:
- Unique slug collision and foreign key violation.
- Null/missing data, zero rows, repeated requests, cascades.
- Concurrent transfers and duplicate subscriptions.
- Migration on the previous schema and rollback/recovery.
- Pagination with equal timestamps and changing data.
- Real PostgreSQL integration tests rather than relying on an in-memory substitute for dialect-specific behavior.

Backups are only useful with tested restoration. Make recovery objectives explicit: RPO is acceptable data loss (time); RTO is acceptable recovery time. Monitor replica lag; replicas may not immediately contain a just-committed primary write.

## 15. Common mistakes and misconceptions

| Mistake | Why it breaks | Better approach |
|---|---|---|
| UPDATE/DELETE without WHERE | Changes all eligible rows | Preview, scope by key, transaction and verify |
| WHERE column = NULL | Unknown rather than true | IS NULL |
| Treating NULL as 0 | Corrupts interpretation | Choose COALESCE only deliberately |
| Using floating point for exact amounts | Representation/rounding differences | numeric or integer minor units |
| Ambiguous plain timestamp for an instant | Time zone confusion | timestamptz; store zone separately if needed |
| Filtering right-side rows in WHERE after LEFT JOIN | Drops unmatched parents | Put matching filter in ON |
| COUNT(*) for children of a LEFT JOIN | Counts placeholder | COUNT(child_pk) |
| Aggregating in WHERE | Wrong logical phase | HAVING or preaggregate |
| No ORDER BY or no tie-breaker | Unstable pages | Deterministic order |
| OFFSET at very deep pages | Extra work; changing rows shift pages | Keyset when suitable |
| Index all columns | Write/storage overhead | Index proven access patterns |
| Assuming FK indexes automatically | Child lookup may be expensive | Evaluate/create child index |
| Assuming identity IDs never skip | Sequences can leave gaps | Treat as identifiers, not counts |
| DEFAULT on updated_at means auto-update | It runs only when requested/default inserted | Explicit update or trigger |
| SQL strings with user input | Injection vulnerability | Parameters; allowlist identifiers |
| Relying only on frontend validation | Other clients bypass rules | Database constraints plus API validation |
| Assuming ORM eliminates SQL knowledge | Hidden inefficient SQL | Inspect queries and plans |
| Catching transaction error then committing | Incomplete/failed business work | Rollback; retry only safely |

## 16. Senior, lead and architect judgment

| Decision | Choose based on |
|---|---|
| Normalize vs JSONB/denormalize | Integrity and stable relationships vs flexibility and read cost |
| Integer vs UUID identity | Allocation topology, index footprint, locality, external exposure |
| Foreign-key policy | Actual ownership and retention requirements |
| Raw SQL vs ORM | Complexity, team fluency, performance visibility, migration workflows |
| Offset vs keyset | Arbitrary page navigation vs stable efficient feed traversal |
| View vs materialized view | Fresh result requirement vs report latency and refresh cost |
| Stronger isolation vs locks | Business invariants, contention, retry complexity |
| Read replicas vs primary | Read scalability vs freshness/read-your-write requirements |

A staff-level engineer asks:
- What are the invariants? Who can write this data? What happens if the request is duplicated?
- What are the dominant access patterns, their cardinalities, and expected growth?
- Will this schema allow a safe deployment without stopping traffic?
- Can the team debug problems through actual queries, plans and application traces?
- Can the service recover after a crash or unknown commit outcome?

Avoid premature partitioning, sharding, complex caches or generalized JSON schemas. First establish a correct relational model, useful indexes, latency objectives, and operational evidence. Then consider additional complexity when a demonstrated bottleneck warrants it.

## 17. Interview preparation and hands-on practice

### Junior interview questions

**1. What is SQL, and how is it different from PostgreSQL?**

SQL is a language for describing relational data operations. PostgreSQL is a database system that implements SQL along with its own extensions. Follow-up: what are SQL dialects?

**2. What is the difference between DDL and DML?**

DDL modifies schema objects (CREATE TABLE, ALTER, DROP). DML modifies stored rows (INSERT, UPDATE, DELETE). SELECT is classified as DQL or sometimes DML. Follow-up: What is the difference between deleting rows and dropping a table?

**3. What is a primary key versus a foreign key?**

A primary key uniquely identifies rows and disallows NULL in its columns. A foreign key protects references to an existing key. Follow-up: Can a foreign key be NULL? Yes, if allowed by its definition.

**4. What is the difference between NULL and zero?**

NULL represents missing/unknown information, while zero is a known numeric value. Use IS NULL for tests. Follow-up: how do COUNT(*) and COUNT(column) treat NULL?

**5. Why does WHERE differ from SELECT?**

WHERE selects qualifying rows. SELECT chooses output expressions/columns. Follow-up: write a query returning only video titles over 90 seconds.

### Mid-level interview questions

**6. Explain WHERE versus HAVING with an example.**

WHERE filters video durations before grouping. HAVING COUNT(*) >= 2 filters the resulting groups. Use WHERE duration_seconds >= 600 GROUP BY channel_id HAVING COUNT(*) >= 2 to find channels with two qualifying videos.

**7. Why did a LEFT JOIN stop returning parents with no children?**

A WHERE clause referencing the nullable right side may reject the NULL-extended rows. Place child-match predicates in ON to preserve unmatched parents. Follow-up: how do you get a child count of zero? COUNT(child_id).

**8. How would you design subscriptions between users?**

Use a junction table with subscriber_id and creator_id foreign keys, a composite primary key to prevent duplicates, and a CHECK to forbid self-follow if required. Join users twice using aliases. Follow-up: reverse lookups by creator might need an additional index.

**9. How do you secure an API that searches videos?**

Validate input, bind query values as parameters, allowlist dynamic identifiers, enforce channel/tenant authorization and limit result size. Avoid interpolating values into raw SQL. Follow-up: does a parameterized query enforce authorization? No.

**10. What happens when a transaction statement fails?**

PostgreSQL marks the explicit transaction failed until rollback or recovery with a savepoint. Use a single connection and catch errors; check affected-row counts for business failures too. Follow-up: can all database DDL be rolled back? Not universally.

**11. Why choose cursor pagination over offset?**

A suitable ordered index and cursor predicate can avoid scanning/skipping deep pages; deterministic ordering handles ties. Offset is simple and enables arbitrary page jumps. Cursor pagination is not an immutable snapshot.

### Senior interview questions

**12. Why does PostgreSQL choose a sequential scan despite an index?**

The estimated total cost may be lower for a sequential scan, especially for small tables or unselective predicates. Inspect actual cardinalities, page access and statistics rather than forcing an index blindly.

**13. Why do index-only scans still sometimes fetch heap pages?**

The index may contain every required value but the database still needs visibility information for the current MVCC snapshot. PostgreSQL can avoid heap access if relevant pages are marked all-visible.

**14. Two requests both try to debit the same balance. How do you preserve correctness?**

Use a short transaction with conditional atomic updates and/or selective locks, verify affected rows and maintain a database nonnegative constraint. Choose isolation and retry policy based on invariants. A frontend check cannot protect competing writes.

**15. How do you diagnose an ORM query that became slow as data grew?**

Capture SQL and round trips, inspect plan estimates and actual row counts, check N+1 execution, overfetching, missing index alignment, locks and pool pressure; compare a measured change, not just a rewritten query.

**16. Why might a reporting query count twelve items instead of three?**

Joining two independent child collections (3 videos × 4 followers) multiplies rows. Preaggregate each collection at the required grain or count distinct identities when appropriate. Do not add DISTINCT everywhere without understanding the required semantics.

### Lead and architect interview questions

**17. How would you deploy a required field to an existing large table?**

Assess table locks and old/new compatibility. Add a compatible field, deploy code, backfill, validate and enforce the rule, then remove deprecated structures. Plan recovery and observe migration progress.

**18. How would you design a high-volume activity feed?**

Establish tenant/ownership filters, stable unique ordering, index aligned with filters and sort, validated keyset cursor and bounded page size. Measure latency and write costs; consider caching/replicas with a clear consistency policy only if justified.

**19. When is denormalizing into JSONB reasonable?**

For variable metadata or snapshots whose lifecycle is separate from stable business invariants. Keep important queryable identities, relationships and constraints relational. Evaluate indexing, validation, migrations, and reporting needs.

**20. What if an API timed out immediately after committing a write?**

The result may be unknown. Treat repeat requests as potentially duplicates. Use durable idempotency keys and lookup/reconciliation before retrying, especially for irreversible external effects.

### Practice labs — attempt before reading solutions

Use the disposable baseline data. Roll back or reset between exercises.

| Lab | Objective and success criteria |
|---|---|
| 1: Basic query | Find the two longest non-null videos; exact IDs: 6 and 4 |
| 2: Safe update | Change one title inside a transaction, inspect it, then undo it |
| 3: Reporting | Return every channel with counts of videos and mean duration, including channels with no videos |
| 4: Search & pagination | Build a channel-filtered feed; iterate page size 2 without duplicate IDs for a static data set |
| 5: Relationships | Find users Anna follows; prevent duplicate and self follows |
| 6: Debugging | Generate a larger synthetic data set in a sandbox; compare EXPLAIN (ANALYZE, BUFFERS) before and after an appropriate index |
| 7: Mini-project | Create a Node/TypeScript video catalog API with create, list, search, update, delete, channel stats, and subscription endpoints |

Mini-project acceptance criteria:
- Unique slugs, foreign keys, timestamps, and duration constraint.
- Parameterized values, explicit response fields and server-side authorization.
- Stable paginated listing with bounded sizes.
- Reports include empty channels.
- Subscription duplicates handled correctly under concurrent requests.
- Integration tests for missing IDs, invalid duration, FK violations, and rollback behavior.
- A README with the schema, query examples and expected behaviors.

#### Lab hints and solutions

**Lab 1:**

```sql
SELECT video_id, title, duration_seconds
FROM videos WHERE duration_seconds IS NOT NULL
ORDER BY duration_seconds DESC, video_id DESC LIMIT 2;
```

**Lab 2:**

```sql
BEGIN;
UPDATE videos SET title = 'Practice' WHERE video_id = 1
RETURNING title;
ROLLBACK;
```

**Lab 3:**

```sql
SELECT c.name, COUNT(v.video_id) AS video_count,
       ROUND(AVG(v.duration_seconds), 2) AS average_seconds
FROM channels c
LEFT JOIN videos v ON v.channel_id = c.channel_id
GROUP BY c.channel_id, c.name
ORDER BY c.channel_id;
```

Expected 3 / 1083.33, 2 / 510.00, 0 / NULL. The draft has no channel and is therefore not counted.

**Lab 4:** For the baseline, filter channel_id = 1, ORDER BY video_id DESC LIMIT 2. The first page has IDs 6 and 2. Next page adds AND video_id < 2, returning 1. For time sorting, use the composite cursor from §8.4.

**Lab 5:** Use subscription_list WHERE subscriber_id = 1. Attempt duplicate INSERT (1,2) and self INSERT (1,1) in separate rollback-enabled tests. Both must fail.

**Lab 6:** Create an independent synthetic table rather than altering the seed:
```sql
CREATE TABLE bench_videos AS
SELECT i AS video_id, i % 1000 AS channel_id, 'Video ' || i AS title
FROM generate_series(1, 100000) AS t(i);
ANALYZE bench_videos;
EXPLAIN (ANALYZE, BUFFERS)
SELECT title FROM bench_videos WHERE channel_id = 42;
CREATE INDEX bench_channel ON bench_videos (channel_id);
EXPLAIN (ANALYZE, BUFFERS)
SELECT title FROM bench_videos WHERE channel_id = 42;
```
Compare actual rows, plan, buffers and execution time across repeated runs; no benchmark result is claimed here. Caching and workload affect results.

**Lab 7:** Build one repository function per use case, keep service logic and authorization above the database layer, define migrations and integration tests. Start with channel/video CRUD, then add reports and subscriptions.

## 18. Quick revision cheat sheet

### Query templates

```sql
-- Typical SELECT syntax
SELECT columns, aggregate(expression) AS metric
FROM table1
JOIN table2 ON table1.key = table2.key
WHERE row_condition
GROUP BY grouped_columns
HAVING aggregate_condition
ORDER BY sort_key DESC
LIMIT 20 OFFSET 0;

-- Create / update / delete
INSERT INTO table_name (col) VALUES (value) RETURNING id;
UPDATE table_name SET col = value WHERE id = target_id;
DELETE FROM table_name WHERE id = target_id;

-- Transaction
BEGIN;
-- statements
COMMIT; -- or ROLLBACK

-- Index and plan
CREATE INDEX idx_name ON table_name (column_name);
EXPLAIN SELECT col FROM table_name WHERE column_name = value;
```

These templates contain illustrative placeholder identifiers/expressions, not directly runnable queries.

| Remember | Rule |
|---|---|
| SQL | Describe what; optimizer selects how |
| Logical order | FROM/JOIN → WHERE → GROUP → HAVING → SELECT → DISTINCT → ORDER → LIMIT/OFFSET |
| NULL | IS NULL; comparisons can be unknown |
| COUNT | COUNT(*) all rows; COUNT(col) non-null; COUNT(DISTINCT col) unique non-null |
| LIKE | % = zero/many chars; _ = exactly one char |
| CASE | Branching expression; handle boundaries and ELSE |
| COALESCE | First non-null value |
| INNER vs LEFT | Only matches vs preserve all left rows |
| PK | Unique and non-null, possibly composite |
| FK | References existing key unless allowed NULL |
| CHECK | FALSE rejected; UNKNOWN allowed |
| DEFAULT | Insert fallback, not automatic update |
| Index | Faster suitable reads; added write/storage cost |
| Transaction | Same connection; validate business outcomes |
| Parameterization | Values via $1, $2; allowlist identifiers |

### Active recall — no peeking

1. Explain SQL's declarative nature without using the word declarative.
2. Which rows does WHERE duration_seconds > 90 remove?
3. What happens to existing data after ADD COLUMN description text?
4. Why can a duration CHECK allow NULL?
5. Why might AVG and COUNT ignore a draft with no duration?
6. What does GROUP BY channel_id do to individual rows?
7. Why did the empty channel vanish after adding a WHERE child predicate?
8. Why is COUNT(child_id) different from COUNT(*) after a LEFT JOIN?
9. What must be true for a covering index to avoid a heap access?
10. What makes a cursor with only a non-unique timestamp unsafe?
11. Why is generated SQL from an ORM worth inspecting?
12. If INSERT succeeds and a later UPDATE affects zero rows, is the business operation necessarily successful?
13. How would you prevent SQL injection in a search endpoint?
14. Why can timestamp without time zone be inappropriate for login events?
15. What happens if the connection dies during COMMIT?

### Answer key

1. Specify the needed data and let the engine choose retrieval steps.
2. Durations of 90 or less and NULL; only TRUE survives.
3. All rows logically have the column; without a default existing values are NULL.
4. CHECK rejects false but not unknown; add NOT NULL if required.
5. Most column aggregates skip NULL; COUNT(*) would still count the row.
6. Forms groups; aggregates yield one row per qualifying group.
7. WHERE rejects the unmatched NULL-extended row.
8. COUNT(child_id) ignores that NULL placeholder.
9. Suitable index covers all requested values and the visibility map permits skipping heap visits.
10. Equal timestamps create ambiguous boundaries; add a unique tie-breaker.
11. Its execution can involve inefficient SQL, too many queries, or incorrect transaction use.
12. No; check row counts and business conditions, then rollback if needed.
13. Parameterize values, validate inputs, allowlist dynamic identifiers and enforce authorization.
14. It represents local/civil values without resolving them to a unique instant.
15. Outcome may be unknown; reconcile via durable idempotency/operation records rather than blind retry.

## 19. Key takeaways and knowledge connections

**Must understand:** relational model, row/column distinction, keys, NULL, logical query order, CRUD safety, constraints, transactions and join cardinality.

**Must practice:** writing queries against reproducible data, expressing aggregation questions in English, testing edge cases, modeling relationships, parameterized Node queries, and inspecting actual execution plans.

**Learn later:** MVCC internals, window functions, recursive CTEs, replication, partitioning, migration strategies, monitoring, isolation and recovery. Do not postpone core SQL practice until you know every specialized data type.

Connections for a React developer:

| Familiar frontend idea | Backend/database counterpart |
|---|---|
| TypeScript / Zod | DB types and constraints, complementary rather than replacements |
| Array.filter / map | WHERE / SELECT expressions |
| UI reports | GROUP BY and aggregation |
| URL cursor or page parameter | Database pagination predicate |
| API JSON | Result set serialized by backend |
| UI optimistic update | Durable transaction and concurrency policy |
| Route guard | API authorization and least-privilege DB role |

**Final mental model:** Constraints protect the truth, transactions protect changes, joins reconstruct relationships, indexes protect access efficiency, and SQL ties all of them together.

## 20. Revision plan for a busy developer

| Day | Time | Task |
|---|---:|---|
| 0 | 45 min | Read fundamentals; create baseline tables |
| 1 | 15 min | Recall CRUD, NULL, types and constraints from memory |
| 3 | 30 min | Complete labs 1–3 |
| 7 | 30 min | Practice joins, grouping and stable pagination; answer interview questions |
| 14 | 45 min | Build a repository function and transaction; test a failure case |
| 30 | 30 min | Review cheat sheet, explain concepts aloud, inspect an execution plan |

Use a three-pass habit: explain the concept in plain language, write a query without notes, then predict and verify the output.

## 21. Further learning and references

The primary source is the supplied transcript. The following authoritative documentation was consulted for corrections and version-sensitive SQL/driver guidance (PostgreSQL 18 is the chosen reference, not a claim about the latest version):

- [PostgreSQL: SELECT](https://www.postgresql.org/docs/18/sql-select.html) — logical query clauses, grouping, SELECT syntax and functional dependencies.
- [PostgreSQL: Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) — data integrity, null behavior, PK/UNIQUE and FK rules.
- [PostgreSQL: Date/time types](https://www.postgresql.org/docs/18/datatype-datetime.html) — correct timestamp and time-zone semantics.
- [PostgreSQL: UUID functions](https://www.postgresql.org/docs/18/functions-uuid.html) — v4/v7 generation.
- [PostgreSQL: Transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html) — transaction boundaries and rollback.
- [PostgreSQL: Index-only scans and covering indexes](https://www.postgresql.org/docs/18/indexes-index-only-scans.html) — visibility map and INCLUDE implications.
- [node-postgres: Queries](https://node-postgres.com/features/queries) and [Transactions](https://node-postgres.com/features/transactions) — parameterized values and connection ownership.

Next learning direction: practice SQL independently first. Then build a small Express or NestJS API using PostgreSQL, learn migrations and transactions, and move into execution plans and concurrency with real integration tests.
