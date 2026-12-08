# PostgreSQL Mastery — From First SQL Query to Production Engineering

> A practical study guide for software developers who want to understand PostgreSQL, write reliable SQL, and build production-ready backend applications.

| Learning information | Details |
|---|---|
| Topic | PostgreSQL, relational modeling, SQL and query performance |
| Level | Beginner → intermediate → senior engineering foundations |
| Prerequisites | Basic programming, terminal basics; no prior database experience required |
| Estimated study time | 75–100 minutes, split across short sessions |
| Hands-on practice | 2–4 hours |
| Source | Supplied PostgreSQL course transcript (complete available text) |
| Version | Course uses PostgreSQL 19; the SQL examples use established PostgreSQL features |
| Source limitations | No video timestamps, screenshots, original SQL files or generated seed dataset were supplied. Examples are illustrative reconstructions, not exact copies or measured benchmark results. |

## How to use these notes

- **2-minute mode:** Read A and O.
- **10-minute mode:** Read A, B, the key takeaways in D, the mistakes in I, and the cheat sheet in N.
- **Deep learning mode:** Work through D and F in a local practice database; then study G–J and try K–M.
- For a frontend developer transitioning into backend development: focus especially on joins, constraints, transactions, pagination, indexes and parameterized queries. These are concepts you will encounter behind almost every REST API.

## A. Quick overview — Understand in 60 seconds

PostgreSQL (often called **Postgres**) is an open-source relational database management system. It is the software responsible for storing data, enforcing relationships, processing queries and handling concurrent changes safely.

Imagine a video-sharing website. Users create channels, upload videos, and post comments. A React application displays that data. A backend receives requests and speaks SQL to PostgreSQL, which retrieves or changes the data.

```mermaid
flowchart TD
    UI["React frontend"] -->|"HTTP request"| API["Node.js API"]
    API -->|"Parameterized SQL"| DB["PostgreSQL"]
    DB -->|"Rows or status"| API
    API -->|"JSON response"| UI
```

You will learn to:

- Design tables and enforce data integrity.
- Create, read, update and delete records safely.
- Combine related information through joins.
- Reuse complex queries through views and common table expressions (CTEs).
- Produce reports using aggregation, conditional logic and date grouping.
- Measure query performance, select useful indexes and implement pagination.

**The central mental model:** SQL describes the result you want. PostgreSQL decides how to obtain that result. Your job is to express the correct business rules and give the database a good structure and access paths.

Postgres also supports JSON documents, key-value-like access, full-text search, and extensions for spatial and time-series workloads. It can support queue-like workloads and analytics. Starting with one reliable database often avoids unnecessary distributed complexity, but it does not automatically replace every specialized system.

## B. Learning roadmap

```mermaid
flowchart TD
    A["Database and SQL basics"] --> B["Tables, types and constraints"]
    B --> C["CRUD and transactions"]
    B --> D["Relationships and joins"]
    C --> E["Backend data access"]
    D --> F["Views and aggregation"]
    F --> G["CTEs and reporting"]
    E --> H["Production engineering"]
    G --> H
    H --> I["Indexes and query plans"]
```

| Stage | What to learn | Why |
|---|---|---|
| 1 — Foundation | Database, schema, table, SQL, primary keys, NULL | Understand what data means |
| 2 — Practical | CRUD, transactions, foreign keys, joins | Build actual backend features |
| 3 — Reporting | GROUP BY, HAVING, FILTER, CASE, CTE | Power dashboards and analytics |
| 4 — Performance | Indexes, EXPLAIN, pagination | Diagnose slow applications |
| 5 — Advanced | MVCC, migrations, pooling, backups, concurrency | Operate databases safely |

## C. Prerequisites and background

### Database vocabulary

| Term | Plain English | Example |
|---|---|---|
| Database server | Running program that manages data and accepts connections | PostgreSQL listening on port 5432 |
| Database | Named collection of data and objects | `vids` |
| Schema | Namespace within a database | `public` |
| Table | Structured collection of one type of record | `videos` |
| Row | One record | A video with ID 1 |
| Column | One attribute | `title` |
| Query | A request written in SQL | Find comments for video 1 |
| Constraint | A rule the database enforces | Every video must have a title |
| Index | An auxiliary data structure that helps find rows | Index on comment video ID |
| Transaction | A unit of work with a commit or rollback boundary | Transfer between accounts |

SQL is a language; PostgreSQL is one database engine that implements SQL. They are not interchangeable terms. Different SQL databases share many concepts but have their own dialects and behaviors.

### SQL categories

| Category | Purpose | Examples |
|---|---|---|
| DDL — Data Definition Language | Change structures | CREATE, ALTER, DROP |
| DML — Data Manipulation Language | Change records | INSERT, UPDATE, DELETE |
| DQL — Data Query Language (informal category) | Read data | SELECT |
| TCL — Transaction Control Language | Control transactions | BEGIN, COMMIT, ROLLBACK |
| DCL — Data Control Language | Manage access | GRANT, REVOKE |

These labels are useful for organizing learning material; some references classify SELECT under DML.

---

## D. Core concepts — Detailed study notes

### D1. Setup and database connections

PostgreSQL runs as a server. A client sends commands over a connection. The server and the command-line client may be installed separately or have different versions.

Use the [official PostgreSQL download page](https://www.postgresql.org/download/) for a native installer, or a local container if you prefer an isolated setup. pgAdmin provides a graphical interface; `psql` is the interactive command-line client; SQL files are convenient for longer operations.

**Version note:** The course says PostgreSQL 19 was released recently. The [official version policy](https://www.postgresql.org/support/versioning/) confirms that major version 19 was released November 19, 2026. Pick a supported version and install its latest minor release. You do not need the newest major version to learn these fundamentals.

Default port: `5432`. A typical local administrative role is `postgres`, although installation methods and operating systems differ. Authentication is configured on the server.

```bash
# Client version (not necessarily the running server version)
psql --version

# Connect explicitly
psql -h localhost -p 5432 -U postgres -d postgres
```

Inside psql:

```sql
SELECT version();
CREATE DATABASE vids;
```

```text
\c vids
```

Or reconnect directly from your terminal:

```bash
psql -h localhost -U postgres -d vids
```

By default psql can use your OS username and a database with the same name. This explains many initial role/database-not-found errors. A database password is not necessarily the OS account password. Check the actual connection target before running SQL. Never use a shared superuser or a weak local demo password for a production application.

#### Essential psql commands

| Command | Purpose |
|---|---|
| `\?` | List client commands |
| `\h CREATE TABLE` | SQL syntax help |
| `\l` | List databases |
| `\c vids` | Connect to another database |
| `\conninfo` | Show connection details |
| `\dn` | List schemas |
| `\dt` / `\dt+` | List tables / more information |
| `\d videos` | Describe columns, constraints, indexes and references |
| `\di` | List indexes |
| `\dv` | List views |
| `\x auto` | Automatically expand wide result rows |
| `\i db.sql` | Execute a local SQL file |
| `\! clear` | Run a shell command (Unix-like systems) |
| `\q` | Exit |

SQL statements normally end in semicolons in psql; backslash commands are client commands and do not use SQL semicolons. Press `q` to exit a pager showing lengthy output, not to quit psql itself.

**Key takeaway:** Learn to identify your database, role, schema, and server version. Many apparent query failures are actually connection or configuration mistakes.

### D2. Data types, table definitions and ALTER

A table is not just a spreadsheet. Its structure determines which values are legal and gives the database rules it can enforce even with multiple applications writing simultaneously.

Practice this first within a fresh, disposable `vids` database, before using the full schema in F.

```sql
CREATE TABLE videos_demo (
    video_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title text NOT NULL
);

ALTER TABLE videos_demo ADD COLUMN description text;
```

- `integer`: whole numbers within a fixed range. Use `bigint` for potentially very large identifiers or counts.
- `text`: variable-length text. `varchar(n)` can express a length limit.
- `boolean`: true or false (nullable unless NOT NULL).
- `timestamptz`: represents a point in time; input/output are interpreted or rendered with time-zone settings. It does not keep the original zone name.
- `timestamp` without time zone: a wall-clock date and time, with no zone interpretation.
- `numeric`: exact decimal values, useful for money or quantities requiring fixed precision.

`GENERATED ALWAYS AS IDENTITY` lets PostgreSQL generate an integer identifier using a sequence. `PRIMARY KEY` requires that the value be unique and non-null and supplies a unique index.

**Technical correction:** The identity declaration does not itself ensure uniqueness. The primary key does. Sequences can have gaps after rollbacks, conflicts or deletes. IDs are identifiers, not guaranteed gapless counters.

**Additional engineering insight:** A modern application may use bigint identity keys, UUIDs, or natural keys. Identity keys are simple and compact; UUIDs are useful when multiple systems need to create IDs independently, at the cost of larger keys. Neither choice should substitute for authorization.

### D3. CRUD and NULL

CRUD = Create, Read, Update, Delete. These are the fundamental operations beneath APIs.

```sql
-- Create two records
INSERT INTO videos_demo (title, description)
VALUES ('SQL Basics', 'Learn the fundamentals'),
       ('Docker Basics', 'Run apps in containers');

-- Omitted nullable column becomes NULL
INSERT INTO videos_demo (title) VALUES ('Software Engineering');

-- Read all rows (only convenient for small exploratory data)
SELECT * FROM videos_demo;

-- Read specific columns and filter
SELECT video_id, title
FROM videos_demo
WHERE description IS NOT NULL;

-- Update one record
UPDATE videos_demo
SET description = 'Introduction to engineering'
WHERE video_id = 3
RETURNING video_id, description;

-- Delete one record
DELETE FROM videos_demo WHERE video_id = 2 RETURNING video_id;
```

Fresh-database expected behavior: three inserted rows, two with descriptions initially; row 3 receives a description, row 2 is removed. The numeric IDs in this example assume the new demo table has not been used before.

`INSERT 0 2` in psql indicates two inserted rows; the first number is a legacy field. `UPDATE 1` and `DELETE 1` show affected-row counts. RETURNING gives values from affected records without a separate select.

#### NULL is not zero or an empty string

NULL represents missing or unknown information. SQL has three-valued logic: TRUE, FALSE and UNKNOWN.

| Expression | Result |
|---|---|
| `NULL = NULL` | UNKNOWN |
| `NULL = 5` | UNKNOWN |
| `NULL IS NULL` | TRUE |
| `'' IS NULL` | FALSE |
| `COALESCE(NULL, 'Unknown')` | Unknown (text value) |
| `NULL IS NOT DISTINCT FROM NULL` | TRUE |

WHERE keeps only conditions that evaluate to TRUE. Thus `WHERE description = NULL` does not find missing values. Use IS NULL, IS NOT NULL, or IS [NOT] DISTINCT FROM when null-safe equality is intended.

SQL uses single quotes for string literals, double quotes for quoted identifiers, and `=` for equality or assignment in SET. `==` is not the normal SQL equality operator. Unquoted PostgreSQL identifiers are folded to lowercase; snake_case helps avoid a lifetime of quoting.

Compare a React form that sends an empty string with one that omits a field or sends null. A backend must define whether those represent clearing a value, leaving it unchanged, or invalid input.

**Key takeaway:** Treat NULL as a deliberate modeling choice; never assume that missing data equals an empty string.

### D4. Transactions — Prevent partial failures

Suppose a bank transfers money. The debit and credit must both succeed or neither should remain. A transaction groups operations into one atomic unit.

```sql
BEGIN;
DELETE FROM videos_demo; -- intentionally destructive experiment on demo table
SELECT * FROM videos_demo; -- empty within this transaction
ROLLBACK;
SELECT * FROM videos_demo; -- original rows restored
```

To make intended changes durable:

```sql
BEGIN;
UPDATE videos_demo SET title = 'SQL Fundamentals' WHERE video_id = 1;
COMMIT;
```

Additional commands: `SAVEPOINT name` and `ROLLBACK TO SAVEPOINT name` for partial recovery within a transaction. Outside explicit transactions, psql normally commits successful standalone statements automatically.

```mermaid
flowchart TD
    A["BEGIN"] --> B["Execute related operations"]
    B --> C{"All operations valid?"}
    C -->|Yes| D["COMMIT"]
    C -->|No| E["ROLLBACK"]
```

#### ACID

| Property | Meaning |
|---|---|
| Atomicity | All changes in the transaction succeed together, or are rolled back |
| Consistency | Committed data must satisfy enforced rules |
| Isolation | Concurrent transactions interact according to the selected isolation level |
| Durability | Committed changes survive failures according to configured durability guarantees |

A transaction is not a time machine after COMMIT. If you committed an accidental delete, recovery requires another mechanism such as backups, point-in-time recovery or explicit compensating operations. Sequence increments are not rolled back. PostgreSQL supports transactional behavior for much DDL, but certain commands (such as CREATE DATABASE) cannot run inside a transaction block.

**Additional engineering insight:** PostgreSQL's default isolation level is Read Committed. Reads can observe different committed states across statements. Repeatable Read uses a stable transaction snapshot; Serializable prevents serialization anomalies but can require retrying an entire transaction. Business invariants under concurrency often need unique constraints, atomic updates, row locks or a suitable isolation strategy, not just BEGIN and COMMIT.

### D5. Designing the video platform

The course uses three entities:

- **Channel:** Represents a user account or creator identity in this simplified example.
- **Video:** Belongs to one uploader channel.
- **Comment:** Belongs to a video, optionally to a commenter channel and optionally replies to another comment.

```mermaid
erDiagram
    CHANNELS ||--o{ VIDEOS : uploads
    CHANNELS o|--o{ COMMENTS : authors
    VIDEOS ||--o{ COMMENTS : receives
    COMMENTS o|--o{ COMMENTS : parent_of
    CHANNELS {
        int channel_id PK
        text handle UK
        text email UK
        timestamptz created_at
    }
    VIDEOS {
        int video_id PK
        int channel_id FK
        text title
        text slug UK
        text description
        int duration_sec
    }
    COMMENTS {
        int comment_id PK
        int video_id FK
        int channel_id FK
        int reply_to FK
        text body
        timestamptz created_at
    }
```

One channel may upload zero or many videos; every video has exactly one uploader. In a one-to-many relationship, the foreign key lives on the many side.

Channels and videos also have a many-to-many relationship via comments. A channel can comment on many videos, and a video can receive comments from many channels. The comment is an association entity with extra attributes: body, timestamp and a reply relationship.

#### Constraints express the rules

| Constraint | Meaning | Example |
|---|---|---|
| PRIMARY KEY | Unique and required row identity | comment_id |
| NOT NULL | Value is mandatory | title |
| UNIQUE | Prevents duplicate values or combinations | slug, email |
| FOREIGN KEY | Requires a matching referenced key unless nullable | videos.channel_id |
| CHECK | Rejects values violating a condition | duration_sec > 0 |
| DEFAULT | Supplies value when omitted | created_at DEFAULT now() |

The same rules matter whether the input comes from your React app, Node service, a migration or an administrative script. Frontend validation improves UX; database constraints protect persisted truth.

`CHECK (duration_sec > 0)` rejects 0 and negative numbers, but accepts NULL because CHECK rejects FALSE, not UNKNOWN. Add NOT NULL if duration must be known. A DEFAULT does not override an explicit NULL.

#### Foreign key delete policies

| Policy | Parent deletion behavior | Example |
|---|---|---|
| NO ACTION (default) | Rejects deletion if a violating reference remains at constraint check time | Don't delete a category that is still used |
| RESTRICT | Rejects deletion with dependent references without deferring the check | Strict parent protection |
| CASCADE | Deletes dependent rows | Deleting a video removes its comments |
| SET NULL | Removes the reference, keeps dependent row | Deleted commenter, retained comment |
| SET DEFAULT | Sets dependent key to its default; resulting reference must still be valid | Reassign to an allowed fallback |

The transcript demonstrates CASCADE and SET NULL. Choose them based on actual product requirements. A comment's author may be nullable if you wish to preserve the comment after an account deletion. This does not automatically make the retained content anonymous or compliant with a privacy policy.

#### Composite uniqueness and duplicate comments

The speaker explores UNIQUE(channel_id, video_id), then adding created_at. The former would allow only one comment per channel per video, which may make sense for a like or membership but not comments.

**Technical correction:** UNIQUE(channel_id, video_id, created_at) is not reliable duplicate-request prevention. PostgreSQL's now() is constant within a transaction, and different requests may get different timestamps. Nullable author IDs also normally do not conflict under UNIQUE. Do not add artificial uniqueness unless it reflects a real business invariant.

**Additional engineering insight:** An idempotency key identifies a logical request, e.g. a retry of a comment POST, and can enforce uniqueness separately from comment identity. If the same account legitimately posts two identical comments, a body-based uniqueness constraint might incorrectly block it.

A self-referencing foreign key for reply_to ensures a parent exists. It does not by itself ensure the parent is on the same video or prevent cycles. The practice schema below uses a composite foreign key to enforce same-video replies; an immutable parent choice or explicit cycle validation is needed if arbitrary edits are allowed.

### D6. SQL scripts and seed data

The course separates files into DDL (`db.sql`), sample records (`seed.sql`) and queries (`dml.sql`). Use a text editor rather than typing long, fragile commands interactively.

```bash
psql -h localhost -U postgres -d vids -v ON_ERROR_STOP=1 -f db.sql
psql -h localhost -U postgres -d vids -v ON_ERROR_STOP=1 -f seed.sql
```

`CREATE TABLE IF NOT EXISTS` can make a demo script safe to rerun for creation, but it does not update the definition of an existing table. Similarly, `CREATE INDEX IF NOT EXISTS` does not verify that the existing index is equivalent. For real schema changes, use versioned migrations.

```sql
-- Single-line comment
/* Multi-line comment */
SELECT 5 + 5 AS answer; -- expected: 10
```

Good test data is intentionally varied: channels with no videos, videos with no comments, NULL authors, top-level posts, replies, duplicate titles, and dates on month/year boundaries. Test data must obey relationships and should not include real confidential records.

### D7. Joins — Turn IDs into meaningful information

A video table stores the uploader's ID. The UI needs the handle, not just a numeric key. Without joins, an application might issue one query per row, which becomes costly as the number of rows grows.

```sql
SELECT v.title AS video, c.handle AS uploader
FROM videos AS v
JOIN channels AS c ON c.channel_id = v.channel_id;
```

A table alias provides a short, unambiguous name. A column alias controls the output name. Use distinct aliases when joining the same table more than once.

#### Example input

| channels.channel_id | handle |
|---:|---|
| 1 | alpha |
| 2 | alex |
| 3 | idle |

| videos.video_id | channel_id | title |
|---:|---:|---|
| 1 | 1 | SQL Basics |
| 2 | 1 | Docker Basics |
| 3 | 2 | SQL Basics |

INNER JOIN returns three matching rows. Channel idle is absent because it has no video.

```sql
SELECT c.handle, v.title
FROM channels c
LEFT JOIN videos v ON v.channel_id = c.channel_id
ORDER BY c.channel_id, v.video_id;
```

| handle | title |
|---|---|
| alpha | SQL Basics |
| alpha | Docker Basics |
| alex | SQL Basics |
| idle | NULL |

A LEFT JOIN preserves every left-hand row and attaches matching right-hand rows. If none match, the right-hand output is NULL. It is defined by the FROM/JOIN operands, not SELECT's column order.

```sql
SELECT c.handle, COALESCE(v.title, 'No videos') AS video
FROM channels c
LEFT JOIN videos v ON v.channel_id = c.channel_id;
```

COALESCE returns the first non-null input. It changes the displayed result, not the stored data.

| Join type | Which rows survive? |
|---|---|
| INNER JOIN | Only matching rows |
| LEFT JOIN | All left rows and matching right rows |
| RIGHT JOIN | All right rows and matching left rows |
| FULL JOIN | All rows from both sides, matched where possible |
| CROSS JOIN | Every combination of rows |

A SELF JOIN is not a separate keyword. It is an ordinary join between two aliases of the same table.

#### Multi-table and self joins: comment threads

```sql
SELECT
    co.comment_id,
    v.title AS video,
    uploader.handle AS uploader,
    COALESCE(author.handle, 'Deleted channel') AS commenter,
    co.body AS comment,
    parent.body AS parent_comment,
    parent_author.handle AS parent_commenter
FROM comments co
JOIN videos v ON v.video_id = co.video_id
JOIN channels uploader ON uploader.channel_id = v.channel_id
LEFT JOIN channels author ON author.channel_id = co.channel_id
LEFT JOIN comments parent ON parent.comment_id = co.reply_to
LEFT JOIN channels parent_author ON parent_author.channel_id = parent.channel_id;
```

Read this as: start with one comment, find its video and uploader; optionally find its own author, parent comment, and parent author. Required associations use INNER JOIN; optional associations use LEFT JOIN so that missing data does not eliminate valid comments.

A common bug: filtering the optional table in WHERE after a LEFT JOIN can discard unmatched rows.

```sql
-- Preserve all videos, but only join recent comments
SELECT v.video_id, co.comment_id
FROM videos v
LEFT JOIN comments co
    ON co.video_id = v.video_id
   AND co.created_at >= now() - interval '7 days';
```

Putting the date predicate in WHERE would discard videos without recent comments. That may be correct for a different question, but not this one.

**Key takeaway:** Decide which entity each result row represents before writing joins. One-to-many joins can multiply rows; unexpected duplicates often reveal a mistake in the result's granularity.

### D8. Views — Give complex queries a name

A normal view is a stored query definition exposed like a table. It makes repeating complicated joins more manageable.

```sql
CREATE OR REPLACE VIEW comment_threads AS
SELECT
    co.comment_id,
    v.title AS video,
    uploader.handle AS uploader,
    COALESCE(author.handle, 'Deleted channel') AS commenter,
    co.body AS comment,
    parent.body AS parent_comment,
    parent_author.handle AS parent_commenter,
    v.video_id,
    co.channel_id AS commenter_id,
    co.reply_to,
    co.created_at
FROM comments co
JOIN videos v ON v.video_id = co.video_id
JOIN channels uploader ON uploader.channel_id = v.channel_id
LEFT JOIN channels author ON author.channel_id = co.channel_id
LEFT JOIN comments parent ON parent.comment_id = co.reply_to
LEFT JOIN channels parent_author ON parent_author.channel_id = parent.channel_id;

SELECT * FROM comment_threads WHERE comment_id = 1;
```

Keep stable IDs in the view so that downstream queries can group and filter reliably. Use raw nullable commenter_id, not the fallback display label, when distinguishing known authors from absent authors.

**Technical correction:** PostgreSQL uses CREATE OR REPLACE VIEW, not CREATE VIEW IF NOT EXISTS. Replacing an ordinary view requires its existing column names, data types and order to remain compatible; new columns may be appended. To rename a column use ALTER VIEW ... RENAME COLUMN. More disruptive changes may require a migration handling dependent objects.

| Object | Stored result? | Lifetime |
|---|---|---|
| View | No, query definition is stored | Until dropped |
| Materialized view | Yes, result is persisted and can become stale | Until dropped; needs refresh |
| CTE | Not necessarily materialized | One statement |
| Temporary table | Rows stored in temporary relation | Usually session or transaction |

A view is not automatically faster; the planner still has work to do. Materialized views are useful for expensive reports where controlled staleness is acceptable. Security and grants on views need deliberate treatment rather than assuming a view automatically enforces tenant isolation.

### D9. Filtering, ordering and pagination

```sql
SELECT comment_id, body
FROM comments
WHERE channel_id IS NOT NULL
ORDER BY comment_id
LIMIT 10 OFFSET 0;
```

Page 2 uses OFFSET 10. Page N with page size P uses OFFSET (N - 1) × P. The limit is the number of returned rows, not a range of IDs; missing IDs do not break this calculation.

Always use ORDER BY for predictable results. Add a unique tie-breaker if sorting by nonunique data.

```sql
ORDER BY created_at DESC, comment_id DESC
```

**Technical correction:** Even a deterministic ORDER BY cannot prevent all duplicates or omissions if rows are inserted/deleted between offset-paginated requests. It guarantees order for a given result/snapshot. Offset also becomes increasingly expensive at large page numbers because earlier rows must be skipped.

**Additional engineering insight:** Cursor (keyset) pagination uses the last row's sorting values:

```sql
-- Next page after the previous last comment_id (example: 3)
SELECT comment_id, body
FROM comments
WHERE comment_id > 3
ORDER BY comment_id
LIMIT 10;
```

For newest-first data with timestamp ties, use a composite cursor matching the sort and an appropriate index:

```sql
SELECT comment_id, body, created_at
FROM comments
WHERE video_id = $1
  AND (created_at, comment_id) < ($2::timestamptz, $3::integer)
ORDER BY created_at DESC, comment_id DESC
LIMIT $4;
```

This is a parameterized query intended for a driver (or prepared statement), not a bare psql command. Keyset pagination is good for feeds and infinite scrolling; offset remains reasonable for small administrative tables and arbitrary page jumps.

#### Text matching

```sql
SELECT video_id, title FROM videos WHERE title ILIKE '%sql%';
```

LIKE matches patterns; ILIKE performs PostgreSQL case-insensitive matching, subject to locale/collation behavior. % matches zero or more characters; _ matches one character. Escape wildcard characters if a user's input should be interpreted literally. A leading wildcard often prevents a simple B-tree index from helping; for real substring search, investigate pg_trgm or full-text search depending on the semantics.

### D10. Aggregation — Turn rows into information

Aggregation reduces multiple input rows to a summary. The course uses comment counts and engagement metrics.

```sql
SELECT COUNT(*) AS total_comments FROM comments;
SELECT COUNT(*) AS deleted_author_comments
FROM comments WHERE channel_id IS NULL;
```

| Aggregate | What it measures |
|---|---|
| COUNT(*) | Number of input rows |
| COUNT(column) | Number of non-null column values |
| COUNT(DISTINCT column) | Number of different non-null values |
| SUM / AVG | Sum or mean of non-null inputs |
| MIN / MAX | Minimum or maximum non-null value |

COUNT returns zero on empty input. Many other aggregates return NULL on empty input. Use COALESCE if zero is the intended business meaning.

```sql
SELECT video_id,
       COUNT(*) AS comment_count,
       COUNT(DISTINCT channel_id) AS commenter_count
FROM comments
GROUP BY video_id;
```

This groups comments by video ID. Three comments from the same channel count as three comments but one known commenter. NULL author IDs count toward COUNT(*) but not COUNT(DISTINCT channel_id).

Grouping by title alone is dangerous: different videos can have the same title.

```sql
SELECT video_id, video, COUNT(*) AS comment_count
FROM comment_threads
GROUP BY video_id, video;
```

**Technical nuance:** Nonaggregated selected columns generally must be grouped, or functionally dependent on the grouping keys in a way PostgreSQL recognizes (such as selecting a base table column when grouping by that table's primary key). Grouping via a view may not provide that inference.

#### WHERE vs FILTER vs HAVING

```sql
SELECT video_id,
       COUNT(*) AS comment_count,
       COUNT(*) FILTER (WHERE reply_to IS NOT NULL) AS replies,
       COUNT(*) FILTER (WHERE reply_to IS NULL) AS top_level
FROM comments
GROUP BY video_id
HAVING COUNT(*) >= 2
ORDER BY comment_count DESC, video_id ASC;
```

| Clause | Acts on | Purpose |
|---|---|---|
| WHERE | Input rows before grouping | Only consider rows matching a condition |
| FILTER | Inputs of a single aggregate | Compute multiple differently filtered counts |
| GROUP BY | Rows | Form one group per key |
| HAVING | Groups after aggregation | Keep groups matching a summary condition |

An illustration: find duplicate video titles containing SQL.

```sql
SELECT title, COUNT(*) AS video_count
FROM videos
WHERE title ILIKE '%sql%'
GROUP BY title
HAVING COUNT(*) > 1
ORDER BY video_count DESC, title;
```

WHERE removes non-SQL titles, then GROUP BY groups matching titles, then HAVING removes groups with only one record.

#### Include videos with zero comments

```sql
SELECT v.video_id, v.title,
       COUNT(co.comment_id) AS comment_count,
       COUNT(DISTINCT co.channel_id) AS commenter_count
FROM videos v
LEFT JOIN comments co ON co.video_id = v.video_id
GROUP BY v.video_id, v.title
ORDER BY comment_count DESC, v.video_id;
```

COUNT(*) would count the placeholder row created by the LEFT JOIN even when a video has no comments. Counting the non-null primary key of the matched child avoids that mistake.

### D11. CASE — Conditional values inside SQL

```sql
SELECT video_id,
       COUNT(*) AS comment_count,
       CASE
           WHEN COUNT(*) >= 30 THEN 'hot'
           WHEN COUNT(*) >= 10 THEN 'warm'
           ELSE 'cold'
       END AS activity
FROM comments
GROUP BY video_id;
```

CASE returns a value according to the first true condition. The order of conditions matters: checking >= 10 before >= 30 would label a 50-comment video warm.

This is a classification example, not a meaningful universal definition of popularity. Real analytics may use views, time windows, unique commenters and other metrics.

### D12. CTEs — Split a complicated query into steps

Attempting `WHERE activity = 'hot'` or `HAVING activity = 'hot'` in the query that defines that SELECT alias fails. PostgreSQL does not expose those output aliases to WHERE or HAVING at the same query level.

Options:

1. Repeat the aggregate condition in HAVING.
2. Wrap the query in a subquery.
3. Use a Common Table Expression to give intermediate results a name.

```sql
WITH video_stats AS (
    SELECT video_id,
           COUNT(*) AS comment_count,
           CASE
               WHEN COUNT(*) >= 30 THEN 'hot'
               WHEN COUNT(*) >= 10 THEN 'warm'
               ELSE 'cold'
           END AS activity
    FROM comments
    GROUP BY video_id
)
SELECT *
FROM video_stats
WHERE activity = 'hot'
ORDER BY comment_count DESC, video_id
LIMIT 10;
```

```mermaid
flowchart TD
    A["Comments"] --> B["Group by video ID"]
    B --> C["Calculate count and activity"]
    C --> D["Filter hot videos"]
    D --> E["Sort and limit"]
```

A CTE is a named, statement-scoped query expression, not necessarily a physical temporary table. PostgreSQL can inline eligible nonrecursive, side-effect-free CTEs; MATERIALIZED or NOT MATERIALIZED and reference count may affect the decision. A CTE makes a query easier to reason about, not automatically faster. Recursive CTEs are useful for hierarchical data, such as arbitrary-depth comment threads; manage cycles and depth.

#### Logical query processing

```mermaid
flowchart TD
    A["FROM and JOIN / ON"] --> B["WHERE"]
    B --> C["GROUP BY and aggregation"]
    C --> D["HAVING"]
    D --> E["SELECT expressions"]
    E --> F["DISTINCT"]
    F --> G["ORDER BY"]
    G --> H["LIMIT / OFFSET"]
```

This is a learning model for understanding semantics; PostgreSQL's physical execution plan can reorder safe operations. ORDER BY can use output aliases, and PostgreSQL also permits some SELECT aliases in GROUP BY with name-resolution rules. WHERE and HAVING generally cannot.

### D13. Date and time reporting

The course groups comments per day and per month.

```sql
-- Session time zone determines the calendar-date interpretation
SELECT created_at::date AS day, COUNT(*) AS comment_count
FROM comments
GROUP BY day
ORDER BY day;

SELECT date_trunc('month', created_at)::date AS month,
       COUNT(*) AS comment_count
FROM comments
GROUP BY month
ORDER BY month;
```

CAST expressions (`::date` or `CAST(... AS date)`) drop time information after interpretation in the appropriate time zone. date_trunc rounds down to a time boundary; for a month it returns the first day at midnight.

**Additional engineering insight:** Dashboards must choose a reporting time zone deliberately. A UTC event at 20:30 on December 1 is December 2 locally in India. To explicitly group by local calendar day:

```sql
SELECT (created_at AT TIME ZONE 'Asia/Kolkata')::date AS day,
       COUNT(*) AS comment_count
FROM comments
GROUP BY day
ORDER BY day;
```

For index-friendly time filtering use a half-open range [start, end) rather than applying date conversion to an indexed timestamp in WHERE:

```sql
WHERE created_at >= TIMESTAMPTZ '2026-12-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2027-01-01 00:00:00+00'
```

Missing dates do not automatically appear with zero counts. Use a generated calendar (e.g. generate_series) and LEFT JOIN the aggregates if a chart requires continuous time buckets.

### D14. Indexes — Find data efficiently

Think of a book index: rather than reading every page to locate a topic, you find the relevant page numbers first. Unlike a book index, a database index is updated when relevant data changes and it consumes disk and memory.

PostgreSQL stores table records in a heap (a collection of pages) and commonly uses B-tree indexes to locate records by key. A B-tree stores ordered keys and references to underlying records. This is useful for equality, ranges and certain ordering patterns.

```sql
EXPLAIN ANALYZE
SELECT * FROM comments WHERE video_id = 1;

CREATE INDEX comments_video_id_idx ON comments (video_id);

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM comments WHERE video_id = 1;
```

A primary key creates an index automatically. Unique constraints also provide index-backed uniqueness. Foreign keys do not automatically create an index on the referencing columns, so evaluate whether one is needed for lookups, joins or parent updates/deletes.

#### Common query plans

| Plan | What happens | Typical use |
|---|---|---|
| Sequential Scan | Reads table pages and checks rows | Small tables or a large fraction of rows |
| Index Scan | Finds candidates through index and visits heap records | Selective queries |
| Bitmap Index + Heap Scan | Collects candidate locations, then reads relevant heap pages | Moderate number of matching rows |
| Index Only Scan | Uses index values with visibility checks | Covered queries where pages are sufficiently all-visible |

The course demonstrates a sequential scan for an unindexed video_id, an index lookup via comment_id, and a bitmap scan after adding an index. Those outcomes depend on data distribution, table size, cache, statistics and cost; they are not promised.

```sql
CREATE INDEX comments_video_cover_idx
    ON comments(video_id) INCLUDE (body);

EXPLAIN (ANALYZE, BUFFERS)
SELECT video_id, body FROM comments WHERE video_id = 1;
```

**Technical correction:** Even if needed columns exist within the index, an index-only scan may still need heap visits to establish row visibility. PostgreSQL uses its visibility map to determine when it can avoid them. INCLUDE adds payload, not another search key; including wide comment bodies can bloat the index and may exceed index tuple-size limits.

For a common feed query:

```sql
SELECT comment_id, created_at
FROM comments
WHERE video_id = 1
ORDER BY created_at DESC, comment_id DESC
LIMIT 20;
```

a candidate composite index is:

```sql
CREATE INDEX comments_feed_idx
ON comments (video_id, created_at DESC, comment_id DESC);
```

It aligns equality on video_id with the sort order and a deterministic tie-breaker. A multicolumn B-tree is usually most effective when predicates constrain its leading columns; exact optimizer behavior depends on version and distribution. Don't keep redundant indexes without a demonstrated benefit.

#### EXPLAIN vs EXPLAIN ANALYZE

EXPLAIN displays the plan and estimated costs/rows. EXPLAIN ANALYZE actually runs the statement and reports observed execution statistics; BUFFERS reveals page activity. Estimated planner costs are not milliseconds.

Read the plan from the innermost nodes upward. Inspect:

- Estimated versus actual rows (large differences can suggest stale statistics or correlations).
- Actual time, loops, rows removed by filter, heap fetches, sorts and temporary I/O.
- Planning and execution time.
- Buffer hits/reads; warm and cold cache runs can differ.

Never casually use EXPLAIN ANALYZE on a destructive write in production: it executes the write. For safe testing prefer a disposable database; if using a rollback boundary, remember that sequences and external effects may not roll back.

**Key takeaway:** An index is not an unconditional speed switch. Start from a measured slow access pattern, choose the index, compare the plan and workload, and monitor the write/storage cost.

---

## E. Visual explanations — Connect the mental models

### E1. What happens when a query reaches PostgreSQL?

```mermaid
flowchart TD
    A["SQL statement"] --> B["Parse and analyze"]
    B --> C["Rewrite"]
    C --> D["Plan and optimize"]
    D --> E["Execute"]
    E --> F["Read or modify heap and indexes"]
    F --> G["Return rows or command status"]
```

1. Parsing checks syntax. Analysis resolves names and data types.
2. Rewriting handles mechanisms such as view expansion.
3. The planner estimates the cost of candidate execution strategies using statistics.
4. The executor runs the chosen plan, applying visibility and transaction rules.
5. The engine returns rows or command status to the client.

SQL is declarative: specifying a join does not tell the engine whether it must use a nested-loop join, hash join or merge join. The optimizer can choose among those strategies.

### E2. How a join differs from a lookup via an index

A foreign key answers **whether a relationship is valid**. A join answers **which related data should be returned**. An index answers **how the engine may locate matching data efficiently**.

These are complementary, not interchangeable. A foreign key does not automatically join related tables, and a join does not require a foreign key to exist. An index alone does not guarantee referential integrity.

### E3. A transaction through a backend connection

```mermaid
sequenceDiagram
    participant API as Backend service
    participant DB as PostgreSQL
    API->>DB: BEGIN
    API->>DB: Validate and write record
    API->>DB: Write related record
    alt Both operations succeed
        API->>DB: COMMIT
        DB-->>API: Success
    else Constraint or other failure
        DB-->>API: Error
        API->>DB: ROLLBACK
    end
```

Use the same connection for all statements in a transaction. A pool may otherwise send successive statements to different connections.

---

## F. Practical code — Build the study database

This small dataset deliberately covers the edge cases discussed in the transcript. **Illustrative reconstruction:** it is not the course's original generated SQL or dataset. It uses a separate demo table in D2–D4 and the following full schema thereafter.

Run these in a new empty practice database, not production. Do not rerun the seed block on existing data without resetting intentionally. The SQL has been reviewed for consistency but was not executed against a PostgreSQL instance in this environment.

### F1. Create the schema — db.sql

```sql
BEGIN;

CREATE TABLE channels (
    channel_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    handle text NOT NULL UNIQUE CHECK (length(handle) > 0),
    email text NOT NULL UNIQUE,
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE videos (
    video_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    channel_id integer NOT NULL
        REFERENCES channels(channel_id) ON DELETE CASCADE,
    title text NOT NULL,
    slug text NOT NULL UNIQUE
        CHECK (length(slug) BETWEEN 1 AND 50),
    description text,
    duration_sec integer CHECK (duration_sec > 0)
);

CREATE TABLE comments (
    comment_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    channel_id integer
        REFERENCES channels(channel_id) ON DELETE SET NULL,
    video_id integer NOT NULL
        REFERENCES videos(video_id) ON DELETE CASCADE,
    reply_to integer,
    body text NOT NULL CHECK (length(btrim(body)) > 0),
    created_at timestamptz NOT NULL DEFAULT now(),
    -- Extra integrity beyond the basic transcript:
    UNIQUE (comment_id, video_id),
    CHECK (reply_to IS NULL OR reply_to <> comment_id),
    FOREIGN KEY (reply_to, video_id)
        REFERENCES comments(comment_id, video_id) ON DELETE CASCADE
);

COMMIT;
```

The unique pair supports the composite self-reference. It ensures that the replied-to comment exists on the same video. The direct self-reply check prevents only self-loops, not longer cycles. This schema chooses to delete a comment's descendant replies with CASCADE, matching the course's cascade approach; alternatives include preserving replies with a tombstone or deliberately nulling the parent association.

Note that the email constraint enforces exact uniqueness, not necessarily case-insensitive uniqueness or format validity. For real accounts, define normalization and verification rules explicitly. The example treats one channel as one account for simplicity; production applications may need separate user and channel tables.

### F2. Insert predictable seed data — seed.sql

```sql
BEGIN;

INSERT INTO channels (handle, email)
VALUES ('alpha', 'alpha@example.test'),
       ('alex', 'alex@example.test'),
       ('idle', 'idle@example.test');

INSERT INTO videos
    (channel_id, title, slug, description, duration_sec)
VALUES
    (1, 'SQL Basics', 'sql-basics', 'Intro SQL', 300),
    (1, 'Docker Basics', 'docker-basics', NULL, 240),
    (2, 'SQL Basics', 'sql-basics-2', '', NULL),
    (2, 'Cooking Tips', 'cooking-tips', 'A recipe', 120);

-- IDs assume a fresh database and the inserts above.
INSERT INTO comments (video_id, channel_id, body, created_at)
VALUES
    (1, 2, 'Excellent explanation!', '2026-11-30 10:00:00+00'),
    (2, 1, 'Docker is useful.', '2026-12-01 10:00:00+00'),
    (1, NULL, 'This is a retained comment.', '2026-12-01 20:30:00+00');

INSERT INTO comments (video_id, channel_id, reply_to, body, created_at)
VALUES
    (1, 1, 1, 'Thank you!', '2026-12-02 09:00:00+00'),
    (1, 2, 1, 'I have a follow-up.', '2026-12-02 10:00:00+00'),
    (1, 2, 4, 'That helped.', '2026-12-03 10:00:00+00');

COMMIT;
```

Expected rows: 3 channels, 4 videos, 6 comments. Insert the view from D8 after creating the tables, and try the earlier queries against this data.

### F3. Build a complete engagement dashboard query

Requirement: Return every video, count comments and distinct known commenters, count replies and top-level comments, classify activity and sort hottest first.

```sql
WITH video_stats AS (
    SELECT
        v.video_id,
        v.title,
        COUNT(co.comment_id) AS comment_count,
        COUNT(DISTINCT co.channel_id) AS commenter_count,
        COUNT(co.comment_id)
            FILTER (WHERE co.reply_to IS NOT NULL) AS reply_count,
        COUNT(co.comment_id)
            FILTER (WHERE co.reply_to IS NULL) AS top_level_count
    FROM videos v
    LEFT JOIN comments co ON co.video_id = v.video_id
    GROUP BY v.video_id, v.title
),
classified AS (
    SELECT *,
        CASE
            WHEN comment_count >= 30 THEN 'hot'
            WHEN comment_count >= 10 THEN 'warm'
            ELSE 'cold'
        END AS activity
    FROM video_stats
)
SELECT *
FROM classified
ORDER BY comment_count DESC, commenter_count DESC, video_id
LIMIT 10;
```

Expected result for the sample dataset:

| video_id | title | comments | unique known authors | replies | top level | activity |
|---:|---|---:|---:|---:|---:|---|
| 1 | SQL Basics | 5 | 2 | 3 | 2 | cold |
| 2 | Docker Basics | 1 | 1 | 0 | 1 | cold |
| 3 | SQL Basics | 0 | 0 | 0 | 0 | cold |
| 4 | Cooking Tips | 0 | 0 | 0 | 0 | cold |

Why the query works:

1. The LEFT JOIN preserves all four videos.
2. The grouping key is the ID, so the duplicate titles remain separate.
3. COUNT(co.comment_id) excludes the synthetic unmatched row.
4. COUNT(DISTINCT co.channel_id) ignores NULL and counts known creators once.
5. The two aggregates for replies and top-level comments partition real comments.
6. The second CTE computes the label, and the outer query can easily filter it.

Try adding WHERE activity = 'hot' to the final query before ORDER BY. This small seed set will return zero rows, as expected. Use a larger synthetic dataset to test the real thresholds.

### F4. Verify integrity and deletion behavior safely

Execute this in the isolated practice database:

```sql
BEGIN;

-- Channel 2 owns videos 3 and 4, which will be deleted.
-- Its comments on videos owned by channel 1 will retain NULL author IDs.
DELETE FROM channels WHERE channel_id = 2;

SELECT channel_id, handle FROM channels;
SELECT video_id, title FROM videos;
SELECT comment_id, channel_id, body FROM comments ORDER BY comment_id;

ROLLBACK;
```

Expected inside the transaction: 2 channels, 2 videos, 6 comments; channel 2's retained comments have NULL authors. After ROLLBACK all original records return. This demonstrates multi-table consequences of referential actions.

Now independently try each invalid insert. Each should fail, independently of UI validation:

```sql
-- Missing required title
INSERT INTO videos(channel_id, title, slug) VALUES (1, NULL, 'broken');

-- Nonexistent owner
INSERT INTO videos(channel_id, title, slug) VALUES (999, 'Broken', 'broken');

-- Invalid duration
INSERT INTO videos(channel_id, title, slug, duration_sec)
VALUES (1, 'Broken', 'broken', 0);

-- Cross-video reply: parent comment 1 is on video 1, not video 2
INSERT INTO comments(video_id, channel_id, reply_to, body)
VALUES (2, 1, 1, 'Wrong video');
```

Run separately or use savepoints: after a failed statement in an explicit transaction, PostgreSQL normally requires rollback or rollback to a savepoint before continuing.

### F5. Backend integration with TypeScript and node-postgres

**Additional engineering insight:** The course recommends moving from SQL to application code using a database driver or ORM. The following example is adapted to a TypeScript/Node.js developer.

A React client should call a backend; it should not connect directly to PostgreSQL using shared credentials. Keep connection details server-side.

```bash
npm install pg
npm install -D @types/pg
```

```ts
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10, // illustrative: budget across all replicas
});

export async function listComments(videoId: number, limit = 20) {
  if (!Number.isSafeInteger(videoId) || videoId <= 0) {
    throw new Error("Invalid video ID");
  }
  if (!Number.isInteger(limit) || limit < 1 || limit > 100) {
    throw new Error("Invalid limit");
  }

  const result = await pool.query(
    `SELECT co.comment_id, co.body, co.created_at,
            COALESCE(c.handle, 'Deleted channel') AS commenter
     FROM comments co
     LEFT JOIN channels c ON c.channel_id = co.channel_id
     WHERE co.video_id = $1
     ORDER BY co.created_at DESC, co.comment_id DESC
     LIMIT $2`,
    [videoId, limit]
  );

  return result.rows;
}
```

Parameters separate values from executable SQL. Never interpolate raw request values into SQL. Parameters cannot replace arbitrary identifiers (such as ORDER BY column names); map those to allowlisted SQL fragments.

Production omissions from this learning example: authenticated/authorized video access, request schemas (e.g. Zod), domain-specific error handling, rate limits, environment-specific TLS setup, timeouts, observability and graceful pool shutdown.

#### Transaction pattern

```ts
export async function createChannelWithVideo(
  handle: string,
  email: string,
  title: string,
  slug: string
) {
  const client = await pool.connect();

  try {
    await client.query("BEGIN");

    const channel = await client.query(
      `INSERT INTO channels (handle, email)
       VALUES ($1, $2)
       RETURNING channel_id`,
      [handle, email]
    );

    const channelId = channel.rows[0].channel_id;
    const video = await client.query(
      `INSERT INTO videos (channel_id, title, slug)
       VALUES ($1, $2, $3)
       RETURNING video_id`,
      [channelId, title, slug]
    );

    await client.query("COMMIT");
    return { channelId, videoId: video.rows[0].video_id };
  } catch (error) {
    await client.query("ROLLBACK");
    throw error;
  } finally {
    client.release();
  }
}
```

If the slug is already taken, the channel insert is rolled back too. Validate and authorize inputs before this function; an actual service should classify database errors, handle rollback/connection failures without masking the original error, and discard unusable connections. Consider idempotency for retries following uncertain commit outcomes.

---

## G. Real-world and production engineering

**Additional engineering insight:** The course identifies administration and performance as next learning areas. The following expands those recommendations into a production checklist.

### G1. Design the API and its database together

| Backend feature | SQL or design decision |
|---|---|
| User registration | Unique normalized email, transaction if creating associated records |
| Video listing | JOIN uploader, deterministic pagination, narrow projection |
| Comment creation | FK validity, authorization, idempotency for retryable requests |
| Dashboard | Grouped aggregates, date-window filtering, possibly materialized view |
| Account deletion | Deliberate FK policy, audit/retention design, privacy review |
| Search | Equality or prefix index, trigram or full-text search as appropriate |

A well-designed schema makes invalid persistent states difficult. Application validation alone can fail under races or when another service writes directly.

### G2. N+1 query problem

Imagine returning 100 videos and their uploader names:

- One query fetches videos.
- A loop queries each uploader separately.
- The API may issue 101 queries for one request.

A join can fetch the 100 video rows with uploader handles in one database round trip. Batching or ORM eager-loading is another option. Joins can also multiply rows when you fetch several to-many associations, so compare the payload and query plan instead of assuming a single enormous join is always better.

### G3. Concurrency, MVCC and locks

Multi-Version Concurrency Control (MVCC) lets readers see appropriate row versions while writers make changes. PostgreSQL maintains visibility information and retains old row versions while they may still be needed by active snapshots.

A typical read does not block a typical concurrent write, but writers can conflict with other writers and explicit locks or DDL may block reads or writes.

For an inventory/seat reservation race, two requests might both read available_quantity = 1 and both attempt to reserve it. A safer pattern can make validation and modification one atomic operation:

```sql
UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE item_id = $1 AND available_quantity > 0
RETURNING available_quantity;
```

This illustrative query assumes a separate inventory table. No returned row means the item may be missing or already sold out. For more complex invariants, consider row locks, unique constraints, transactions and serialization retry strategies. Do not perform a long external HTTP call while holding a database lock.

Deadlocks can occur when transactions acquire resources in conflicting order. PostgreSQL aborts a participant; applications should handle suitable retryable failures with bounded retry and consistent lock ordering.

### G4. Storage, vacuum and statistics

Updates and deletes leave obsolete row versions. VACUUM helps reclaim reusable space and maintain visibility metadata; ANALYZE collects statistics for query planning. Autovacuum normally handles much of this work.

Long-running transactions can delay cleanup. Monitor dead tuples, table/index growth, blocking transactions, autovacuum progress and stale statistics. Avoid assuming VACUUM immediately reduces the operating-system file size.

### G5. Index planning and troubleshooting

1. Identify the slow endpoint and exact SQL including representative input sizes.
2. Capture baseline latency, database time, row counts and execution plan.
3. Check query shape, data distribution, existing indexes and statistics.
4. Eliminate unnecessary fields or N+1 access patterns.
5. Choose an index that matches filters, joins or sort order; retest.
6. Measure both read gains and write/storage cost.
7. Roll out safely. Large index builds can block writes; investigate CREATE INDEX CONCURRENTLY and its restrictions, including that it cannot run inside a normal transaction block.

A sequential scan can be optimal. Indexes are useful only when they improve the actual workload. Consider partial indexes for frequently queried subsets, expression indexes for matching expressions, GIN for some JSONB/full-text/trigram workloads, and BRIN for some large physically correlated datasets.

### G6. Security and privacy

- Use least-privileged roles for application reads/writes; separate migration roles from runtime roles.
- Avoid logging credentials or sensitive query parameters.
- Use parameterized SQL and authorization checks, including ownership or tenant identity.
- Enforce important invariants in the database; a Zod schema is an additional layer, not a substitute.
- Configure network restrictions, secure connections and secrets rotation for deployed environments.
- Establish deletion and retention policies. Preserving comments when a channel is deleted can retain personal information in the content itself.
- Validate tenant isolation with cross-tenant negative tests. Row-level security can be an additional defense when correctly configured.

### G7. Reliability and deployment

| Concern | Practical approach |
|---|---|
| Schema evolution | Versioned, reviewed migrations; additive changes and staged rollouts where possible |
| Deployment compatibility | Ensure old and new application versions can coexist during rolling deployment |
| Connection limits | Pool connections; budget across all service replicas, workers and administrative sessions |
| Timeouts | Set sensible connection, statement and transaction timeouts |
| Failure recovery | Handle constraint errors, deadlocks and connection errors appropriately |
| Backups | Automate backups; test restores; decide RPO/RTO and WAL archiving needs |
| High availability | Replicas/failover with explicit replication-lag and consistency assumptions |
| Observability | Query latency, slow plans, locks, pool utilization, disk, CPU, WAL, replication lag |

Do not equate replication with backup; an accidental delete can replicate. Recovery point objective (RPO) is tolerable data loss; recovery time objective (RTO) is tolerable downtime. A tested restore is stronger evidence than a successful backup job.

PostgreSQL's write-ahead log (WAL) enables crash recovery and supports replication and point-in-time recovery. Acknowledge durability and replication policies when making guarantees to clients.

### G8. Test strategy

- Unit test pure validation and business decisions.
- Integration test actual PostgreSQL constraints, joins, migrations and transactions against a disposable database.
- Include empty relations, NULLs, duplicate titles, FK failures, pagination ties, cross-video replies, timezone boundaries and concurrent writes.
- Test failure paths: duplicate key, timeout, cancellation, database disconnect and transaction rollback.
- Keep seed fixtures deterministic and do not assert an exact scan type for tiny test datasets.
- Use representative data and measured plans for performance tests.

---

## H. Comparisons and engineering trade-offs

| Choice | Choose first when | Watch out for |
|---|---|---|
| Relational rows vs JSONB | Stable relationships and invariants vs flexible attributes | JSONB does not eliminate the need for schema design |
| Identity key vs UUID | Central generation and compact keys vs distributed ID generation | Identity gaps; UUID size and access pattern |
| JOIN vs multiple round trips | Related records needed together vs complex batched access | Row multiplication; N+1 queries |
| Ordinary view vs materialized view | Fresh data and reusable query vs expensive read with tolerated staleness | Query cost vs refresh/extra storage |
| CTE vs subquery | Readable intermediate stages vs compact local expression | Planner behavior and unnecessary materialization |
| Offset vs keyset pagination | Small admin lists/page jumps vs large ordered feeds | Deep-offset cost and changing results vs cursor complexity |
| B-tree vs GIN vs BRIN | Equality/range vs appropriate multi-value/document searches vs correlated large tables | Match index type to operators and workload |
| Driver vs ORM | Fine SQL control vs convenient mappings and migrations | ORM abstraction can hide inefficient SQL; raw SQL needs disciplined management |

PostgreSQL is often a sensible default for a backend that needs relational integrity, transactions, and moderate additional search/document/reporting capabilities. A specialized search engine, cache, message broker or analytical database can make sense when requirements for relevance, latency, delivery semantics, throughput, isolation or scale justify additional operational complexity. Start from concrete requirements and measured bottlenecks, not a technology checklist.

---

## I. Common mistakes and misconceptions

| Mistake | Why it fails | Better approach |
|---|---|---|
| UPDATE/DELETE without WHERE | All rows may be affected | Preview selection, restrict predicate, use controlled transaction |
| Comparing with = NULL | UNKNOWN does not satisfy WHERE | IS NULL or IS NOT DISTINCT FROM |
| Assuming identity guarantees uniqueness/gaplessness | Sequence values can skip; identity alone is not a uniqueness rule | PRIMARY KEY; don't infer counts from IDs |
| Treating CHECK as automatically required | CHECK accepts UNKNOWN | Add NOT NULL when needed |
| UNIQUE(channel_id, video_id) for ordinary comments | Prevents legitimate multiple comments | Surrogate key; constrain actual business invariant |
| Timestamp as deduplication key | Retries can have different times; now() is transaction-stable | Request idempotency key |
| Assuming FK automatically indexes child column | Child-side index is not automatic | Measure and create appropriate indexes |
| Incorrect INNER JOIN for optional author | Deleted or absent author drops valid comment | LEFT JOIN |
| WHERE filters optional child after LEFT JOIN | May discard unmatched parents | Put child condition in ON if preserving parents |
| COUNT(*) on unmatched LEFT JOIN | Counts placeholder row | COUNT(child primary key) |
| Grouping by human-readable title | Merges separate entities with same title | Group by stable ID and needed label |
| Counting display labels as authors | Placeholder or duplicate labels distort analytics | COUNT(DISTINCT nullable author ID) |
| WHERE on aggregate or same-level alias | Filters input, not aggregate output | HAVING or outer query |
| CASE conditions in wrong order | First matching branch wins | Specific thresholds before broad ones |
| LIMIT without deterministic ordering | Results can vary | ORDER BY with a unique tie-breaker |
| Adding index to every column | Write amplification, storage, maintenance cost | Measure actual access patterns |
| Assuming EXPLAIN ANALYZE previews writes | It executes the statement | Plain EXPLAIN first; isolate destructive experiments |
| CREATE TABLE IF NOT EXISTS for migration | Existing schema stays unchanged | Versioned ALTER migrations |
| Treating CTE as always materialized | Planner can inline eligible CTEs | Inspect execution plan |
| Assuming timestamptz stores original time-zone name | It represents an instant | Store zone separately when necessary |
| Unbounded SELECT * in API | Excess data transfer and memory | Explicit columns and limit |
| String interpolation into SQL | SQL injection and quoting bugs | Parameters and allowlisted identifiers |

---

## J. Senior, lead and architect insights

### J1. Start with correctness, then optimize

Strong engineers model invariants before reviewing performance. Ask: What must never happen even if two requests execute simultaneously? Which relations are required? What data should survive deletion? Can a reporting metric be wrong because of joins, NULL semantics or grouping?

Example: In a multi-tenant API, a foreign key to an existing video does not prove that the video belongs to the authenticated tenant. Use tenant-scoped authorization and, where appropriate, composite constraints to protect cross-tenant relationships.

### J2. Understand workload, not just row count

For an index decision, ask:

- What's the filter selectivity and ordering?
- How many rows does the endpoint actually need?
- How often is the table modified?
- Are access patterns skewed toward a few very popular videos?
- Is the query slow in CPU, disk I/O, locks, pool waits or network round trips?

A low average latency can hide extremely slow p99 requests. Monitor tail latency and performance under realistic concurrency.

### J3. Decouple transactional writes from expensive reporting when necessary

A simple grouped query may be entirely sufficient for a small dashboard. At larger scale, repeatedly computing all engagement statistics from the comment table can contend with user writes.

Options include a materialized view with refresh lag, maintained aggregate tables, incremental reporting pipelines or a separate analytical store. Each adds complexity and introduces new failure/reconciliation modes. Make the data freshness requirement explicit.

### J4. Manage changes safely

For a populated table, adding a required column may need a phased approach: add a compatible column, deploy writers, backfill in batches, validate, then enforce requiredness. Lock and rewrite behavior depends on the exact operation and PostgreSQL version. Review it before deployment, including rollback/forward-fix plans.

### J5. Scale deliberately

A good index and bounded queries can remove bottlenecks without architecture changes. A read replica may offload eligible reads but can return stale data. Partitioning can help maintenance and pruning for certain data distributions; it is not an automatic scaling fix. Sharding across servers adds cross-shard relationships, routing and operations costs. Choose a solution only when the workload and constraints justify it.

**Architect's checklist:** What are the retention, availability, consistency, durability, recovery, latency, tenant isolation, cost and operational staffing requirements? Choose PostgreSQL features and any additional systems based on these answers.

---

## K. Interview preparation

Try answering aloud before reading the answers. Junior questions test fundamentals; advanced questions test judgment.

### Junior-level

**1. What is the difference between SQL and PostgreSQL?**

SQL is the language used to express operations on relational data. PostgreSQL is an engine that interprets SQL, stores data and executes operations. Follow-up: Why might SQL syntax differ across database engines? Dialect-specific extensions and implementations.

**2. Primary key vs foreign key?**

A primary key uniquely identifies a row and cannot be NULL. A foreign key enforces a relationship to a valid referenced key when applicable. Example: video's channel_id refers to the uploader. Follow-up: Does PostgreSQL automatically index the referencing foreign key? No.

**3. What is NULL and how do you filter it?**

NULL represents absent/unknown information rather than zero or empty text. Use IS NULL because ordinary equality can return UNKNOWN. Follow-up: Does CHECK (duration > 0) reject NULL? No; add NOT NULL.

**4. INNER JOIN vs LEFT JOIN?**

INNER JOIN keeps matches; LEFT JOIN also preserves unmatched left rows, filling right-side columns with NULL. Example: show channels even when they have never uploaded a video. Follow-up: What happens if the optional video's filter is placed in WHERE? It may remove unmatched rows.

**5. What does a transaction solve?**

It provides an atomic unit of work and isolation guarantees. For example, if creating a channel and its first video, both commit or both roll back. Follow-up: Can rollback undo a committed change? Not directly.

**6. WHERE vs HAVING?**

WHERE filters input rows; HAVING filters aggregate groups. For duplicate titles containing SQL, use WHERE title ILIKE '%sql%' and HAVING COUNT(*) > 1 after grouping.

### Mid-level

**7. A dashboard shows one comment for videos with none. Why?**

COUNT(*) counts the placeholder row from a LEFT JOIN. Use COUNT(comments.comment_id), which ignores NULL. Follow-up: How do you count unique nondeleted authors? COUNT(DISTINCT comments.channel_id).

**8. How would you paginate a list ordered by creation time?**

For small admin lists use LIMIT/OFFSET with ORDER BY created_at DESC, comment_id DESC. For a large feed use keyset pagination with the last timestamp and ID, supported by a matching composite index. Follow-up: Is ORDER BY enough to avoid duplicates under concurrent inserts for offset pages? No.

**9. Why might you use a view?**

To share a reusable query definition and stable result interface, such as a joined comment thread. It is not a cached result by default. Follow-up: What if a dashboard tolerates stale data? Consider materialization and a refresh strategy.

**10. How does a CTE help you filter a calculated column?**

It provides a named intermediate query whose output columns are available to an outer SELECT. Filtering the same-level SELECT alias with WHERE/HAVING is normally invalid. Follow-up: Is a CTE always materialized? No.

**11. Why is parameterization important?**

It separates executable SQL from values, protecting against injection and quoting mistakes. Parameters do not substitute for table/column identifiers; allowlist dynamic identifiers instead. Follow-up: Why is escaping strings not the preferred general strategy? It is fragile and context-specific.

**12. What's the difference between COUNT(*) and COUNT(column)?**

COUNT(*) includes all input rows; COUNT(column) excludes rows where column is NULL. COUNT(DISTINCT column) counts unique non-null values. Follow-up: How do you get two counts using different conditions? FILTER.

### Senior-level

**13. Why can a query use a sequential scan despite an index?**

A small table or nonselective predicate may make scanning cheaper than random heap lookups. Statistics and cost estimates matter. Inspect EXPLAIN (ANALYZE, BUFFERS), compare estimates and actuals, and consider representative workloads. Incorrect answer: an available index must always be used.

**14. How do index-only scans work?**

An eligible index provides required values, but PostgreSQL still needs to establish visibility. All-visible heap pages can avoid heap visits through visibility-map checks. Follow-up: Why can frequent updates reduce the benefit? Newly changed pages may not be all-visible.

**15. How would you prevent overselling the last item?**

Avoid an unsafe read-then-write pattern. Use a conditional atomic update, unique reservation constraint, row locks or a stronger isolation strategy as required. Check affected rows and handle concurrency errors. Follow-up: Can a transaction alone prevent all races? No.

**16. Why might long transactions cause database problems?**

They can hold locks, consume connections and keep snapshots that delay reclamation of old row versions, contributing to bloat. Monitor transaction age and blocking, and avoid long external calls inside transactions.

**17. How do you choose the order of a composite index for a feed?**

Start from actual predicates and sort: video_id equality followed by created_at and comment_id for descending keyset pagination. Validate with EXPLAIN and production-like data. Follow-up: Does INCLUDE make included columns search keys? No.

**18. A comment replies to a comment on another video. Why didn't the FK catch it?**

A simple FK on reply_to only verifies that the parent ID exists. A composite FK on (reply_to, video_id) to a matching unique pair can enforce same-video replies. It still cannot by itself forbid cycles.

### Lead and architect-level

**19. Should PostgreSQL replace your cache, search engine and queue?**

Not universally. PostgreSQL can cover many workloads and reduce operational complexity; evaluate specialized systems when requirements for throughput, query features, delivery semantics, latency or isolation justify them. Ask for concrete SLOs and workload evidence.

**20. How would you deploy a schema change without breaking a running application?**

Use reviewed, versioned migrations and backward-compatible stages where necessary. Consider locks, backfill cost, old/new application coexistence, monitoring and a recovery plan. Follow-up: Is CREATE TABLE IF NOT EXISTS a migration system? No.

**21. How would you protect and recover a production database?**

Use least privilege and secure connections, backups and WAL-based recovery where required, monitor replication and regularly test restores. Define RPO/RTO. Follow-up: Why isn't a replica a backup? It can replicate mistakes.

**22. A dashboard is slow and blocks user traffic. What would you do?**

Measure the exact query/plan and resource contention; add appropriate indexes or optimize the query first. Based on freshness and scale, consider pre-aggregated results, materialized views or a reporting system. Evaluate consistency and recovery of derived data, not just read latency.

**23. How do you handle retries after the client times out during a write?**

The client might not know whether the commit succeeded. Use business-level idempotency keys and atomic uniqueness where appropriate. Return an existing successful result for the same logical request. Avoid relying on timestamps or blind retries.

---

## L. Hands-on practice

Do these in a disposable database. Try the tasks before reading the hints.

### Exercise 1 — CRUD and data integrity (20 minutes)

Create a `courses` table with identity primary key, required title, unique slug and optional positive duration. Insert three courses; omit duration for one. Update exactly one course and delete another inside a rollback transaction.

**Success:** Constraints reject duplicate slugs and zero durations; the omitted duration is NULL; the delete can be rolled back.

### Exercise 2 — Joins and reporting (30 minutes)

Using F's schema, return all channels and their number of uploaded videos, including idle. Then return videos with total/unique comment counts. Report duplicate titles separately.

**Success:** idle appears with count 0; video 3 and 4 appear with 0 comments; SQL Basics is not merged across IDs except in the intentional duplicate-title report.

### Exercise 3 — Debug a correctness bug (20 minutes)

What is wrong?

```sql
SELECT v.title, COUNT(*) AS total
FROM videos v
LEFT JOIN comments co ON v.video_id = co.video_id
WHERE co.channel_id IS NOT NULL
GROUP BY v.title;
```

Requirements: preserve every video, count known-author comments only and keep duplicate titles separate.

**Success:** Fix both row preservation and grouping; use the seed data to predict counts before executing.

### Exercise 4 — Compare query plans (30–45 minutes)

Create a much larger synthetic dataset in a separate practice table, e.g. 100,000–200,000 comments distributed across many video IDs. ANALYZE the table, measure an equality lookup, create an index and compare EXPLAIN (ANALYZE, BUFFERS). Try a highly selective and a nonselective predicate.

**Success:** Explain why a scan was chosen from the observed plan, actual/estimated row counts and buffer activity. Do not treat a specific time or scan type as guaranteed.

### Mini-project — Video engagement API (60–120 minutes)

Implement in Express or NestJS with node-postgres or an ORM of your choice:

- GET /videos — list with uploader and comment count, deterministic pagination.
- GET /videos/:id/comments — keyset-paginated comments with nullable author handling.
- POST /videos/:id/comments — validate body and authorized author; optional same-video reply.
- GET /reports/engagement — aggregate comments by video, include zero-comment videos, choose time zone/date range.

Test missing rows, invalid FKs, duplicate titles, empty results, tie-breaking, unauthorized actions, and transaction failure. Add at least one measured index optimization. Document a migration and deletion policy.

**Success:** Correct responses without N+1 lookups, safe parameterized queries, appropriate constraints, integration tests, and a reasoned index choice.

### Hints and solutions

**Exercise 1:** Use GENERATED ALWAYS AS IDENTITY PRIMARY KEY, NOT NULL, UNIQUE and CHECK. Run BEGIN; DELETE ... WHERE ...; SELECT ...; ROLLBACK.

**Exercise 2:**

```sql
SELECT c.channel_id, c.handle, COUNT(v.video_id) AS video_count
FROM channels c
LEFT JOIN videos v ON v.channel_id = c.channel_id
GROUP BY c.channel_id, c.handle
ORDER BY c.channel_id;
```

Expected counts: alpha = 2, alex = 2, idle = 0. For video stats use F3; duplicate titles use GROUP BY title HAVING COUNT(*) > 1.

**Exercise 3:**

```sql
SELECT v.video_id, v.title, COUNT(co.comment_id) AS total
FROM videos v
LEFT JOIN comments co
    ON v.video_id = co.video_id AND co.channel_id IS NOT NULL
GROUP BY v.video_id, v.title
ORDER BY v.video_id;
```

Expected counts: 4, 1, 0, 0.

**Exercise 4:** Generate data with generate_series and a repeatable modulo-based distribution. Use a separate lab table to avoid corrupting the practice app. Run ANALYZE before measurement, compare the plans, then try a filter matching most rows.

---

## M. Active recall and knowledge check

Close the earlier sections before answering.

1. Draw the three-table schema from memory. Which columns can be NULL, and why?
2. Why does identity not replace a primary key?
3. Predict the behavior of CHECK (duration > 0) with NULL, 0 and 10.
4. What happens if you delete a channel whose videos use CASCADE and whose comments use SET NULL?
5. When is a composite unique constraint appropriate?
6. How would you retrieve every video even if no comments exist?
7. Explain why COUNT(*) and COUNT(child_id) produce different results after LEFT JOIN.
8. Why should dates and times be grouped in an explicitly selected reporting zone?
9. Why does WHERE activity = 'hot' fail if activity is a same-level SELECT alias?
10. Explain how an ordinary view differs from a materialized view and a CTE.
11. Can EXPLAIN ANALYZE modify data?
12. Why is a sequential scan sometimes the right execution plan?
13. What can a foreign key guarantee about a comment reply, and what can't it guarantee?
14. How can two concurrent booking requests oversell an item even if both use transactions?
15. How can a backend safely retry the same logical request?

### Answer key

1. Channel uploads many videos. Video receives many comments; a comment optionally has an author and parent. Nullable author supports deleted accounts; nullable parent represents a top-level comment.
2. Identity generates values; the primary key enforces uniqueness and non-nullness.
3. NULL passes; 0 fails; 10 passes.
4. Owned videos and their dependent comments are removed; authored comments on surviving videos retain their content with a NULL author. Exact effects follow all configured FK actions.
5. When the business invariant is about a combination, e.g. one membership per user/team.
6. LEFT JOIN from videos to comments.
7. COUNT(*) counts every row including an unmatched placeholder; COUNT(child_id) does not count NULL.
8. One instant can belong to different calendar days across zones.
9. WHERE operates before that output column exists at the query level; use an outer expression or HAVING with the actual aggregate condition.
10. View stores a definition; materialized view stores results; CTE is statement-scoped and may be inlined.
11. Yes. It actually executes the statement.
12. It may cost less than index traversal and heap access for small or high-match queries.
13. Parent exists; with a composite key it can also guarantee the same video. A basic FK does not guarantee acyclicity.
14. A separate read and later write may race under the selected isolation level; atomic conditions, locking or stronger guarantees are needed.
15. Store a unique idempotency key scoped to the logical request and make deduplication and writes atomic where appropriate.

---

## N. Quick revision cheat sheet

### Common commands

```bash
psql -h localhost -U postgres -d vids
psql -U postgres -d vids -v ON_ERROR_STOP=1 -f db.sql
```

```text
\l          List databases
\c vids     Switch database
\dt         List tables
\d comments Describe table/indexes/constraints
\di         List indexes
\dv         List views
\x auto     Expanded display
\h SELECT   Syntax help
\i file.sql Run script
\q          Quit
```

### Core SQL patterns

```sql
CREATE TABLE example (
    id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL UNIQUE
);

INSERT INTO example (name) VALUES ('alpha') RETURNING id;
SELECT id, name FROM example WHERE id = 1;
UPDATE example SET name = 'beta' WHERE id = 1;
DELETE FROM example WHERE id = 1;

BEGIN;
-- related statements
COMMIT; -- or ROLLBACK

SELECT v.video_id, COUNT(co.comment_id)
FROM videos v
LEFT JOIN comments co ON co.video_id = v.video_id
GROUP BY v.video_id;

SELECT title, COUNT(*) FROM videos
GROUP BY title HAVING COUNT(*) > 1;

SELECT COUNT(*) FILTER (WHERE reply_to IS NOT NULL)
FROM comments;

SELECT video_id, title FROM videos
ORDER BY video_id LIMIT 10 OFFSET 0;

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM comments WHERE video_id = 1;
```

### Must-remember rules

- Primary key identifies a row; foreign key enforces a relationship.
- CHECK accepts unknown (NULL); NOT NULL handles requiredness.
- SQL WHERE keeps TRUE, not UNKNOWN.
- Use single quotes for values and parameters for untrusted data.
- LEFT JOIN preserves the left side; filter the optional right side in ON if necessary.
- COUNT(*) counts rows; COUNT(column) counts non-null values.
- Group by identity, not presentation labels.
- WHERE before grouping; HAVING after grouping; FILTER is aggregate-specific.
- CASE uses first matching branch; CTEs organize query expressions.
- Ordinary views don't cache results.
- ORDER BY with unique ties; offset can skip/duplicate under concurrent changes.
- FK child indexes are not automatic. Measure before adding indexes.
- EXPLAIN ANALYZE executes; planner cost is not time.
- Always consider transaction scope, concurrency and failure recovery.

---

## O. Key takeaways and knowledge connections

### Must understand now

1. The schema expresses the meaning and integrity of data.
2. SQL describes desired results; the engine selects an execution strategy.
3. JOIN and GROUP BY determine the granularity of returned data.
4. NULL semantics, transaction boundaries and constraints explain many production bugs.
5. Indexes trade storage and write overhead for more efficient eligible reads.

### Must practice

- Use psql and create an isolated database from scratch.
- Design a schema, predict invalid inserts, and verify referential delete behavior.
- Write CRUD, INNER/LEFT joins, grouped reports and CTEs without searching syntax constantly.
- Read a query plan and compare a measured before/after experiment.
- Integrate a real database query into a Node.js API with parameterized SQL.

### Next learning

- Database design and normalization, including deliberate denormalization.
- Transactions, isolation, locking and concurrency scenarios.
- Index types, query tuning, and statistics.
- SQL window functions and recursive CTEs.
- Migrations, PostgreSQL roles, backup/restore, WAL and replication.
- ORM behavior and connection pooling.

Skip deep database-engine implementation, custom index internals and distributed sharding until you can reliably build and debug a small real backend feature. Prefer practical skills over prematurely memorizing every database option.

## P. Revision plan for a busy developer

| When | Time | Focus |
|---|---:|---|
| Day 0 | 25 min | A–D4; run CRUD and a rollback |
| Day 1 | 20 min | Constraints and joins; predict results before running |
| Day 3 | 25 min | Seed database; write dashboard query without copying |
| Day 7 | 30 min | EXPLAIN, index experiment, senior interview questions |
| Day 14 | 30 min | Implement a Node endpoint and explain one transaction aloud |
| Day 30 | 20 min | Cheat sheet, active recall, fix an intentionally broken query |

For complete mastery, spread the deep notes and mini-project over additional sessions. The goal is retrieval and application, not repeatedly rereading every paragraph.

## Q. Further learning and references

The supplied transcript is the primary source. The core demonstrations were reconstructed using a deterministic dataset. Corrections and production extensions are identified throughout; no video timestamps or original performance measurements were available.

Use these primary resources as your next reference rather than searching for many more courses:

1. [PostgreSQL current documentation](https://www.postgresql.org/docs/current/) and [version policy](https://www.postgresql.org/support/versioning/) — stable reference and supported-version choices.
2. [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) and [SELECT](https://www.postgresql.org/docs/current/sql-select.html) — verify integrity, grouping and query semantics.
3. [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) and [index-only scans](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) — investigate the actual planner and visibility behavior instead of relying on guesswork.
4. [CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html) and [WITH queries](https://www.postgresql.org/docs/current/queries-with.html) — understand view replacement and CTE materialization.
5. [LIMIT/OFFSET](https://www.postgresql.org/docs/current/queries-limit.html) and [date/time functions](https://www.postgresql.org/docs/current/functions-datetime.html) — check pagination and reporting details.

Further study direction: work through the official documentation's chapters on transactions and isolation, indexes, routine vacuuming, backup/restore, roles and permissions. Then use a PostgreSQL driver from your preferred backend framework and build the mini-project above.

---

> **Final mental model:** A production database is not just a place to save JSON from an API. It is a system for protecting the meaning of your data, coordinating concurrent changes, retrieving useful results efficiently, and recovering from failure.
