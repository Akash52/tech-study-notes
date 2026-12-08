# Database Design Mastery

> From first principles to practical backend engineering, architectural decisions and interview readiness.

**Level:** Beginner → intermediate, with senior/lead/architect extensions  
**Prerequisites:** Basic programming, familiarity with HTTP/API requests, and a willingness to read simple SQL. No prior database design knowledge is required.  
**Reading:** 2-minute overview; 10-minute focused revision; approximately 35–50 minutes for a deep read (depending on experience).  
**Practice:** 2–3 hours for the core mini-project; longer for advanced exercises.  
**Primary source:** Caleb Curry's database design course transcript supplied by the learner (approximately 14,262 words). The full supplied transcript is covered by topic. It has no timestamps, original diagrams, exact video URL or executable demonstrations. Diagrams and SQL below are illustrative reconstructions, not reproductions of the video.  
**Implementation:** PostgreSQL; examples use widely supported PostgreSQL syntax. Other RDBMSs vary. Production extensions are labeled, not attributed to the speaker.

## A. Understand in 60 seconds

A database design is a model of the facts your application needs to remember, how those facts relate, and which states must never be allowed.

Imagine a video platform. Users publish videos, follow channels, comment, build playlists and react to videos. If you store all their information in one table, a channel name gets repeated for every video, comments and playlists become difficult to represent, and a change to one row can leave other rows inconsistent.

Instead, create entities such as users, channels, videos and comments. Use keys to identify each row, foreign keys to connect rows, and constraints to make illegal states impossible.

Five core ideas:

- **Entities and attributes:** What facts need to be stored?
- **Relationships:** How are those facts associated?
- **Keys:** How can we uniquely identify a fact?
- **Constraints:** How do we prevent invalid data?
- **Normalization:** Where does each fact belong so it need not be maintained repeatedly?

The lesson is not “create as many tables as possible.” It is **make each fact have a clear home; enforce business invariants at the right boundary; optimize only when the workload justifies it.**

## B. Learning roadmap and reading paths

| Path | Read |
|---|---|
| 2 minutes | A, O |
| 10 minutes | A, D2–D5 (rules and tables), I, N |
| Deep learning | All sections, then practice in F and L |

1. **Fundamentals:** persistence, tables, entities, relationships and integrity.
2. **Modeling:** start with business requirements; choose cardinality and optionality.
3. **Implementation:** primary/foreign keys, unique/check constraints, junctions.
4. **Normalization:** identify anomalies and functional dependencies; reach 1NF–3NF.
5. **Production:** query patterns, concurrency, migrations, access control and recovery.
6. **Later:** advanced normal forms, replication, partitioning, sharding and distributed IDs.

## C. Prerequisites and background

### C1. Persistence and the relational model

Application memory usually disappears when the process restarts. For example, React state is suitable for UI state, not the authoritative list of registered users. A database stores data for later retrieval; durability depends on the database configuration and successful commits.

A **database** is an organized collection of data. A **database management system (DBMS)** is the software that manages it. **Technical Correction:** The course uses “database” colloquially for the software. PostgreSQL, MySQL, SQL Server and Oracle are DBMSs; SQLite is commonly embedded in applications.

| Term | Mental model |
|---|---|
| Entity type | A concept, e.g. User |
| Entity | One instance of that concept |
| Attribute / column | A property, e.g. email |
| Tuple / row / record | One instance's stored facts |
| Relation | Formal tabular structure (not the same as a relationship) |
| Relationship | An association between instances |
| Schema | Structure, types and constraints |
| Cardinality | Maximum number of associated instances |
| Optionality | Whether an association is required |

SQL tables resemble spreadsheets, but a relational DBMS supports formal relationships, constraints, query planning, indexes, concurrent transactions and controlled access. A spreadsheet is convenient for direct manual analysis; it is usually not the foundation for a multi-user backend.

SQL is the language used to define, read and modify relational data. Start with CREATE TABLE, INSERT, SELECT, JOIN, UPDATE and DELETE. Different DBMSs implement dialects. The course introduces design rather than teaching comprehensive SQL, views or stored procedures.

### C2. Where the database lives

```mermaid
flowchart TD
    A[Web client] --> B[Backend API]
    C[Mobile client] --> B
    B --> D[(Shared database)]
```

The backend authenticates the request, authorizes the action, validates input, executes queries and returns appropriate results. Never expose privileged connection strings in client code. A user can inspect browser JavaScript even if it is minified. Database administrators and engineers should also avoid routine access to production through highly privileged accounts.

A centralized deployment can run the database on a separate machine or share hardware with the app; the workload decides. Embedded databases such as SQLite can run directly in a local application, video editor, device or offline app. Each device can have an independent database; synchronization, if needed, is a separate design problem.

**Additional Engineering Insight:** Restricted client-facing data APIs using row-level policies are not the same as giving browsers administrative DB access. Embedded databases may hold sensitive local data and need suitable storage protections too.

## D. Core concepts

### D1. Data integrity: the database must defend its own facts

| Integrity | Question | Protection |
|---|---|---|
| Entity | Can I reliably identify this row? | Primary key; appropriate business uniqueness |
| Referential | Does this reference point to an existing fact? | Foreign key |
| Domain | Does the value make sense? | Types, CHECK, NOT NULL, lookup tables, enums |

A comment with id 7 links to video 72. If no video 72 exists, the foreign key rejects the write. A marathon-duration field with value -71 is invalid even if it is a legal integer, so declare a positive-value check.

```sql
CREATE TABLE marathon_results (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  duration_seconds integer NOT NULL CHECK (duration_seconds > 0)
);
```

**Important:** A primary key guarantees identity, not all forms of semantic duplication. Surrogate IDs do not stop two accounts with the same email. A check predicate alone may allow NULL, so combine it with NOT NULL where required.

Validation layers:

- Frontend (e.g. React/Zod): fast, useful feedback; never a trusted security boundary.
- Backend: authenticate, authorize, validate request semantics, coordinate actions.
- Database: enforce structural and durable invariants regardless of which writer calls it.
- A shared database access service can centralize rules across several backends, but does not eliminate the usefulness of database constraints.

The course suggests many domain rules may be kept in the application. **Additional Engineering Insight:** durable, expressible invariants belong in the DB too, even if there is only one application today. Background jobs, admin scripts and migrations can bypass normal request validation. More complex rules involving multiple rows, external services or changing policies need other mechanisms.

### D2. Convert requirements into a data model

Start from the business behavior, not columns or the ORM.

1. Write user stories as sentences.
2. Identify nouns (candidate entities) and their details (attributes).
3. Identify actions (candidate relationships).
4. Clarify both directions, optionality and lifecycle.
5. Establish keys, uniqueness, referential actions and domain rules.
6. Validate with real examples and exceptions before implementing.

The transcript uses a video platform:

| Requirement | Model |
|---|---|
| User creates channels | Users 1:N channels, if single owner |
| Channel uploads videos | Channels 1:N videos |
| User subscribes to channels | N:M through subscriptions |
| User comments on videos | Comments link both entities |
| A comment replies to another | Self-referencing parent_comment_id |
| User creates playlists | Users 1:N playlists |
| Playlist contains videos | N:M through playlist_videos |
| User likes/dislikes a video | Reactions join user and video |

Nouns are a starting heuristic, not a rule: “reply” is represented by a relationship on comments, and “like/dislike” becomes a reaction with a type. The course considers multiple channel managers as an alternative model. We implement one owner for the mini-project, then extend it separately.

Ask: Can an account exist without a channel? Can a channel have no owner? Are duplicate videos in a playlist allowed? Can users post multiple comments? Is a user allowed multiple permission roles?

The answers are **business decisions**, not universally correct database designs.

### D3. Relationships and cardinality

#### One-to-one (1:1)

A user has at most one profile, and each profile belongs to one user.

If the data is simple and always fetched together, use columns on users. Separate a profile table when it has an independent lifecycle, optional information, unusually wide attributes, or requires deliberately different access privileges.

```sql
CREATE TABLE user_profiles (
  user_id bigint PRIMARY KEY REFERENCES users(id),
  display_name text NOT NULL,
  bio text
);
```

The foreign key is also the primary key: a user gets no more than one profile. Alternatively, use a profile id and UNIQUE(user_id). The parent can still have zero profiles. A unique FK does not guarantee every parent has a child.

**Technical Correction:** splitting a 1:1 table is not automatically normalization. Sometimes it is vertical partitioning for access or performance. Separating sensitive fields without granting appropriate permissions is not a security boundary. Avoid storing raw payment-card or national-ID data without a justified requirement and appropriate controls.

#### One-to-many (1:N)

One channel may publish many videos; each video belongs to one channel. Place the foreign key on the many side.

| channels.id | handle |
|---|---|
| 1 | codehub |

| videos.id | channel_id | title |
|---|---:|---|
| 10 | 1 | Git Basics |
| 11 | 1 | Docker Basics |

```sql
CREATE TABLE videos (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  channel_id bigint NOT NULL REFERENCES channels(id),
  title text NOT NULL
);
```

Remove uniqueness from a unique FK to permit multiple children if requirements change. Conversely, adding UNIQUE requires cleaning existing duplicates first. Parent existence and child optionality are different issues: NOT NULL plus FK ensures each video has a channel, but a channel can have zero videos.

#### Many-to-many (N:M)

Can one playlist include several videos? Yes. Can one video appear in several playlists? Yes. Use a third table, called a **junction**, bridge, link or associative table.

```mermaid
erDiagram
    PLAYLISTS ||--o{ PLAYLIST_VIDEOS : contains
    VIDEOS ||--o{ PLAYLIST_VIDEOS : included_in
```

| playlist_id | video_id | position |
|---:|---:|---:|
| 1 | 10 | 1 |
| 1 | 11 | 2 |
| 3 | 10 | 1 |

The same video appears independently in two playlists. The association is its own row, so relationship-specific facts belong here (position, date added, permissions, status). Do not duplicate the video row just to represent another association.

```sql
CREATE TABLE playlist_videos (
  playlist_id bigint NOT NULL REFERENCES playlists(id) ON DELETE CASCADE,
  video_id bigint NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
  position integer NOT NULL CHECK (position > 0),
  PRIMARY KEY (playlist_id, video_id),
  UNIQUE (playlist_id, position)
);
```

This example forbids duplicate videos within a playlist and concurrent duplicate positions. If repeated videos are allowed, model playlist entries with separate IDs and a uniqueness rule for the position only. Adding a surrogate id without retaining necessary pair uniqueness is a bug.

**Ordering:** contiguous positions are easy to understand but moving one item can update many rows. Gapped positions leave insert space, but eventually need rebalancing. Reordering and insertion must be coordinated in a transaction, often by locking the playlist row; no assumption of physical SQL row order is safe. Always use ORDER BY.

**Alternative:** store video IDs in an array in the playlist row. It may be convenient for an isolated, small list, but PostgreSQL's ordinary foreign key does not validate each array element. You lose simple reverse lookups, per-link attributes and built-in link uniqueness. Triggers can add custom guarantees at extra complexity. Do not assume arrays are faster; measure reads and updates.

#### Relationship-specific uniqueness: comments, reactions and subscriptions

Do not mechanically use a unique pair for every bridge:

- Subscriptions: UNIQUE(user_id, channel_id) if one active subscription per pair.
- Reactions: UNIQUE(user_id, video_id) if a user has only one reaction at a time.
- Comments: user may comment multiple times on the same video. Give each comment an id, don't make (user_id, video_id) unique.
- Playlist order: uniqueness depends on whether repeated entries are allowed.

#### Self-referencing relationships

A comment can reply to another comment. Store a nullable parent_comment_id that references comments.id. A parent may receive many replies, so the general structure is 1:N, not 1:1.

```mermaid
flowchart TD
    A["Comment 10 (root)"] --> B["Comment 11"]
    A --> C["Comment 12"]
    B --> D["Comment 13"]
```

**Technical Correction:** the course calls reply linkage a one-to-one attribute; it is one parent per child but normally many children per parent. A simple foreign key also does not prevent a cycle or a reply to a comment on the wrong video. The project uses a composite same-video FK; a self-check prevents direct self-reference. Longer cycle prevention needs additional logic, e.g. immutable parent assignment for new comments, or transactional cycle detection for edits.

#### Three-way associations and lookup tables

A channel may have multiple collaborators, each with a role. Model users, channels, permissions and channel_memberships.

| user_id | channel_id | permission_id |
|---:|---:|---:|
| 1 | 10 | 2 |
| 1 | 10 | 3 |
| 2 | 10 | 1 |

For additive roles, make the triple unique. For exclusive roles, make only user_id + channel_id unique so a second role for the same pair is rejected.

A lookup table stores allowable values (e.g. owner, admin, editor) with a stable id, unique code, display name and optional other metadata. A foreign key connects members to it.

| Approach | Best fit |
|---|---|
| CHECK value IN (...) | Small local invariant, few stable values |
| DB enum | Closed, strongly typed vocabulary |
| Lookup table | Values with metadata, administration, evolving configuration |

A lookup makes renaming display labels and adding entries easier, but adds a relationship and does not implement authorization by itself. Use immutable codes for application behavior; avoid relying on mutable labels.

### D4. Keys: identity, not presentation

| Key | Definition |
|---|---|
| Superkey | Any set of columns uniquely identifying a row |
| Candidate key | Minimal superkey |
| Primary key | Chosen candidate key |
| Alternate key | Candidate key not chosen as primary |
| Natural key | Meaningful business value, such as a stable assigned code |
| Surrogate key | Generated identity without business meaning |
| Composite key | Key with multiple columns |
| Foreign key | Reference to a parent candidate/unique key |

Course preference: use surrogate IDs even for junction tables, and enforce natural uniqueness separately. This is a reasonable default, not a universal requirement. Composite keys are excellent when the association itself is naturally identified by its parts.

**Technical Correction:** primary keys must be unique and non-null, and should remain stable. SQL permits updates unless prevented; immutability is a design choice. SQL allows tables without declared PKs, though most application entity tables should have one. “Compound” and “composite” are often used interchangeably; terminology varies. A natural/business key is a candidate key only if minimal, non-null and genuinely unique.

Examples:
- Users: id PK, email unique (according to account identity policy).
- Daily stats: (video_id, stat_date) can be the primary key.
- Comments: a timestamp added to (user_id, video_id) is not a reliable deduplication key. Two requests can arrive at different times but represent one operation.
- A separate idempotency key for a create request handles retry duplicates, not a ban on identical legitimate comment content.

#### Auto-generated integer vs UUID

| Aspect | BIGINT identity | UUID |
|---|---|---|
| Typical use | Centralized write authority | Distributed/offline generation |
| PostgreSQL value size | 8 bytes | 16 bytes |
| Index locality | Usually favorable for ascending IDs | Random UUIDs may spread writes; time-ordered IDs can help |
| Coordination | Sequence per database | Can generate independently |
| Public exposure | Often guessable | Less predictable, not authorization |
| Limitations | Sequence gaps and independent node collisions | Larger keys, theoretical collisions |

A PostgreSQL identity column generates values from a sequence; PK or UNIQUE is still needed to enforce uniqueness. Do not assume IDs are contiguous or exactly chronological; rolled-back transactions can leave gaps. UUIDs are not all random; time-based formats exist. For distributed IDs, think about multiple writers, data imports, merge behavior and indexing. A centralized allocator is another option.

**Version Note:** UUID generation functions and time-ordered UUID support differ with PostgreSQL version. Check your deployed version; use BIGINT identity for this lab. [Identity column reference](https://www.postgresql.org/docs/18/ddl-identity-columns.html).

#### Foreign keys and delete/update actions

A foreign key normally references the parent's PK or another suitable unique key. Child values may repeat, be updated, or be nullable if specifically allowed. Both sides need compatible types; a composite reference uses all its key columns.

| Action | Effect deleting a referenced parent |
|---|---|
| NO ACTION (default in PostgreSQL) | Reject if a violation remains at constraint check time |
| RESTRICT | Reject without allowing a deferred check |
| CASCADE | Remove dependent child rows |
| SET NULL | Preserve child; mark relationship absent |
| SET DEFAULT | Replace reference with valid default, or fail |

**Technical Corrections:**
- In PostgreSQL, NO ACTION does not automatically mean “check at commit.” Declare a deferrable FK and defer it if that behavior is needed; otherwise it is checked immediately at statement completion. RESTRICT cannot be deferred in that way.
- SET NULL does not produce a dangling foreign key: it represents the absence of an association. It requires nullable columns or compatible constraints.
- SET DEFAULT must still satisfy constraints, including a referenced parent if non-null.
- CASCADE is neither always best nor always unsafe. It fits dependent components; it can be disastrous across independent or historical entities.
- In PostgreSQL, PK/UNIQUE normally create supporting unique indexes; declaring an FK does NOT automatically index its child column. Other systems differ.

ON UPDATE controls what happens if the referenced key changes. Stable surrogate keys rarely need that action. Details in [PostgreSQL constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) and [CREATE TABLE](https://www.postgresql.org/docs/18/sql-createtable.html).

Deletion policy is a lifecycle decision. For videos, deleting link rows and comments may be intended. For historical records, retention may require preservation or anonymization. Soft deletion using deleted_at can support recovery for a defined period, but requires filters, decisions about uniqueness, storage cleanup and backup retention. It is not the same as erasure. Determine applicable privacy/retention obligations with the responsible specialists; do not assume soft deletion satisfies them.

### D5. Normalization: store each fact where it belongs

A functional dependency X → Y means that any valid rows agreeing on X must also agree on Y. Dependencies are statements about business rules, not coincidences in a sample dataset.

Original example (adapted):

| video | tags | channel | owner email | owner name |
|---|---|---|---|---|
| Git in an Hour | Git, GitHub, Version Control | CodeHub | alex@example.com | Alex |
| Docker Crash Course | Docker, Docker Compose | CodeHub | alex@example.com | Alex |

Three anomalies:

- Update: changing Alex's name in only one row creates contradictions.
- Insert: creating a channel without a video is awkward or impossible.
- Delete: removing its last video could remove the only record of a channel.

#### First normal form (1NF): one value per attribute from its domain

Replace an ad hoc repeating list with rows. Instead of treating a tag CSV as a field that must be split before each query, use separate video and tag association rows.

| video_id | tag |
|---:|---|
| 10 | Git |
| 10 | GitHub |
| 11 | Docker |

**Technical Correction:** atomicity is relative to the chosen domain. SQL arrays/JSON are supported in some DBMSs; their existence is not an automatic failure. But if elements are independent entities whose relationships must be queried and constrained, model them explicitly. Adding an id does not magically normalize repeated facts.

#### Second normal form (2NF): no partial dependency of non-prime attributes on a candidate key

Suppose video_tags has candidate key (video_id, tag_id) and contains tag_name and category.

- (video_id, tag_id) identifies the link.
- tag_id → tag_name, category.
- tag_name/category describe the tag, not the link.

Move tag-specific facts into tags, leave the pair inside video_tags. A surrogate id on video_tags does not fix the underlying partial dependency if the business pair is an alternate candidate key.

The rule applies to every candidate key, not just the chosen primary key. A table whose candidate keys are all single-column is automatically in 2NF once it satisfies 1NF.

#### Third normal form (3NF): remove inappropriate transitive dependencies

Suppose channels stores channel_id, owner_user_id, owner_email, owner_name. The dependencies are:

```mermaid
flowchart TD
    A[channel_id] --> B[owner_user_id]
    B --> C[owner_email]
    B --> D[owner_name]
```

User facts depend on user identity, not directly on the channel. Move email and name to users; reference the owner using owner_user_id.

Similarly, category metadata belongs in tag_categories; tag category_id belongs in tags, not repeated across video_tags.

Formal rule: for every nontrivial functional dependency X → A, X is a superkey or A is a prime attribute (part of a candidate key). The beginner mnemonic is useful: attributes depend on the key, the whole key, and nothing but the key. It is not the full formal definition.

#### Final model

```mermaid
erDiagram
    USERS ||--o{ CHANNELS : owns
    CHANNELS ||--o{ VIDEOS : publishes
    VIDEOS ||--o{ VIDEO_TAGS : labeled
    TAGS ||--o{ VIDEO_TAGS : associated
    TAG_CATEGORIES ||--o{ TAGS : groups
```

| Table | Facts |
|---|---|
| users | ID, user details |
| channels | ID, owner FK, handle |
| videos | ID, channel FK, title |
| tag_categories | ID, category name |
| tags | ID, name, category FK |
| video_tags | Video ID, tag ID |

Now a tag's category can be updated once. Repeated foreign keys are not problematic duplication: they express genuine relationships.

A useful decomposition preserves information, should permit a lossless join (reconstruct original facts without false combinations), and should preserve dependencies where practical. A well-designed join is not an indication of a bad schema.

**Additional Engineering Insight:** BCNF tightens 3NF by requiring every nontrivial determinant to be a superkey; 4NF addresses independent multivalued dependencies. Learn them after 3NF, not as mandatory optimizations for every table. Normalization is logical design; denormalization is deliberate duplication for a documented benefit with maintained consistency.

## E. Visual model — video platform

```mermaid
erDiagram
    USERS ||--o{ CHANNELS : owns
    CHANNELS ||--o{ VIDEOS : uploads
    USERS ||--o{ COMMENTS : writes
    VIDEOS ||--o{ COMMENTS : receives
    COMMENTS o|--o{ COMMENTS : parent_of
    USERS ||--o{ SUBSCRIPTIONS : follows
    CHANNELS ||--o{ SUBSCRIPTIONS : followed
    USERS ||--o{ REACTIONS : makes
    VIDEOS ||--o{ REACTIONS : receives
```

```mermaid
erDiagram
    USERS ||--o{ PLAYLISTS : creates
    PLAYLISTS ||--o{ PLAYLIST_VIDEOS : contains
    VIDEOS ||--o{ PLAYLIST_VIDEOS : included
```

Read || as exactly one, o| as zero or one, and o{ as zero or many. For example, each playlist entry has exactly one video, while a video may occur in zero or many entries.

## F. Hands-on SQL — build the schema

**Illustrative reconstruction and additional engineering material.** PostgreSQL, educational schema, not a full production video service. Run in a disposable database. The schema assumes one owner per channel, one active subscription and reaction per pair, no repeated video per playlist, no cross-video replies. Historical/audit retention, content moderation, authentication storage, operational limits and full cycle prevention are out of scope.

### F1. Create the tables in dependency order

```sql
CREATE TABLE users (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  display_name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE channels (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  owner_user_id bigint NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  handle text NOT NULL UNIQUE
);

CREATE TABLE videos (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  channel_id bigint NOT NULL REFERENCES channels(id) ON DELETE RESTRICT,
  title text NOT NULL CHECK (length(btrim(title)) > 0),
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE comments (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  video_id bigint NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
  user_id bigint REFERENCES users(id) ON DELETE SET NULL,
  parent_comment_id bigint,
  body text NOT NULL CHECK (length(btrim(body)) > 0),
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (video_id, id),
  CHECK (parent_comment_id <> id),
  FOREIGN KEY (video_id, parent_comment_id)
    REFERENCES comments(video_id, id) ON DELETE NO ACTION
    DEFERRABLE INITIALLY DEFERRED
);

CREATE TABLE subscriptions (
  user_id bigint NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  channel_id bigint NOT NULL REFERENCES channels(id) ON DELETE CASCADE,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, channel_id)
);

CREATE TABLE reactions (
  user_id bigint NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  video_id bigint NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
  reaction text NOT NULL CHECK (reaction IN ('like', 'dislike')),
  PRIMARY KEY (user_id, video_id)
);

CREATE TABLE playlists (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id bigint NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title text NOT NULL
);

CREATE TABLE playlist_videos (
  playlist_id bigint NOT NULL REFERENCES playlists(id) ON DELETE CASCADE,
  video_id bigint NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
  position integer NOT NULL CHECK (position > 0),
  PRIMARY KEY (playlist_id, video_id),
  UNIQUE (playlist_id, position) DEFERRABLE INITIALLY IMMEDIATE
);

CREATE TABLE tag_categories (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL UNIQUE
);

CREATE TABLE tags (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL UNIQUE,
  category_id bigint NOT NULL REFERENCES tag_categories(id)
);

CREATE TABLE video_tags (
  video_id bigint NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
  tag_id bigint NOT NULL REFERENCES tags(id) ON DELETE RESTRICT,
  PRIMARY KEY (video_id, tag_id)
);
```

Why some choices?

- Email's exact-string uniqueness is intentional for this exercise; define canonicalization/account identity rules before introducing case-insensitive uniqueness in production.
- Comments can retain an unidentified author after user deletion. This is not a complete privacy-erasure workflow; body content may still contain personal information.
- The composite reference requires a reply and its parent to belong to the same video. A NULL parent means a top-level comment. Deleting a parent with retained replies fails by default at commit; deleting all comments of a video is permitted.
- Playlist positions can have gaps. Constraint deferral allows a swap without violating uniqueness mid-transaction.
- Restriction on channel/video and user/channel deletion forces a deliberate lifecycle operation.

### F2. Add data and join it back together

For a **fresh schema with empty tables** (generated IDs start at one):

```sql
INSERT INTO users (email, display_name)
VALUES ('alex@example.com','Alex'), ('sam@example.com','Sam');

INSERT INTO channels (owner_user_id, handle) VALUES (1, 'codehub');
INSERT INTO videos (channel_id, title) VALUES (1,'Git Basics'), (1,'Docker Basics');
INSERT INTO playlists (user_id, title) VALUES (2,'Learn Backend');
INSERT INTO playlist_videos VALUES (1,1,1), (1,2,2);
INSERT INTO subscriptions (user_id, channel_id) VALUES (2,1);
INSERT INTO comments (video_id, user_id, body) VALUES (1,2,'Helpful!');
INSERT INTO comments (video_id,user_id,parent_comment_id,body)
VALUES (1,1,1,'Thanks!');

SELECT p.title AS playlist, pv.position, v.title AS video
FROM playlists p
JOIN playlist_videos pv ON pv.playlist_id = p.id
JOIN videos v ON v.id = pv.video_id
WHERE p.id = 1
ORDER BY pv.position;
```

Expected result:

| playlist | position | video |
|---|---:|---|
| Learn Backend | 1 | Git Basics |
| Learn Backend | 2 | Docker Basics |

An INNER JOIN returns matching rows; use LEFT JOIN to keep parent rows even when related children are absent. Aggregation requires care: joining comments and reactions at once can multiply rows, so pre-aggregate each child relation before joining.

In real application code use RETURNING id rather than assuming generated IDs.

### F3. Test the constraints

Run independently; do not place failed statements into the same unhandled transaction.

```sql
-- Duplicate subscription: unique violation.
INSERT INTO subscriptions (user_id, channel_id) VALUES (2,1);

-- Missing video: FK violation.
INSERT INTO reactions VALUES (2,999999,'like');

-- Invalid value: CHECK violation.
INSERT INTO reactions VALUES (2,1,'maybe');

-- Cross-video reply: FK violation at commit.
INSERT INTO comments (video_id,user_id,parent_comment_id,body)
VALUES (2,2,1,'Wrong video');
```

Expected: each write is rejected. After an error inside a transaction, roll back before continuing (or use a savepoint). PostgreSQL error codes commonly encountered: 23505 unique, 23503 foreign key, 23514 check, 23502 not-null.

### F4. Safe reaction upsert

```sql
INSERT INTO reactions (user_id, video_id, reaction)
VALUES (2, 1, 'like')
ON CONFLICT (user_id, video_id)
DO UPDATE SET reaction = EXCLUDED.reaction;
```

Repeating this request leaves one like. Sending dislike updates the same row. The unique pair is the concurrency-safe arbiter. For a real authenticated request the server determines user_id, rather than accepting an arbitrary identity from the client.

### F5. Change from one owner to multiple roles

This is an **alternative design**, not a requirement to apply to the mini-project immediately.

```sql
CREATE TABLE permissions (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  code text NOT NULL UNIQUE,
  label text NOT NULL
);

CREATE TABLE channel_memberships (
  user_id bigint REFERENCES users(id) ON DELETE CASCADE,
  channel_id bigint REFERENCES channels(id) ON DELETE CASCADE,
  permission_id bigint NOT NULL REFERENCES permissions(id),
  PRIMARY KEY (user_id, channel_id)
);
```

The pair enforces exactly one stored role per membership. Use a triple PK for additive roles. Decide whether the original owner remains special or all authority is migrated to memberships; do not create two conflicting sources of owner truth. Ensure every channel has at least one owner via transactional workflow and verify behavior under concurrent removal.

## G. Production engineering — beyond the transcript

### G1. Indexes and access patterns

An index is a data structure (commonly a B-tree) that lets the engine locate relevant records without examining every row. Think of a book index: lookup can be cheaper, but pages still take space and changes may require index maintenance.

A PK or UNIQUE constraint normally has an associated index in PostgreSQL. An FK does not automatically index the child. Add indexes based on joins, filters, sort orders and parent deletes, not indiscriminately.

```sql
CREATE INDEX channels_owner_idx ON channels(owner_user_id);
CREATE INDEX videos_channel_created_idx
  ON videos(channel_id, created_at DESC, id DESC);
CREATE INDEX comments_video_created_idx
  ON comments(video_id, created_at DESC, id DESC);
CREATE INDEX comments_parent_idx ON comments(video_id, parent_comment_id);
CREATE INDEX comments_user_idx ON comments(user_id);
CREATE INDEX subscriptions_channel_idx ON subscriptions(channel_id);
CREATE INDEX reactions_video_idx ON reactions(video_id);
CREATE INDEX playlists_user_idx ON playlists(user_id);
CREATE INDEX playlist_videos_video_idx ON playlist_videos(video_id);
CREATE INDEX tags_category_idx ON tags(category_id);
CREATE INDEX video_tags_tag_idx ON video_tags(tag_id);
```

B-tree multicolumn indexes generally work best with leading-column conditions. The pair PK (user_id, video_id) serves lookups by user and pair, not necessarily efficient video-only searches; hence a separate video index if warranted.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title
FROM videos
WHERE channel_id = 1
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Look at estimated vs actual rows, scan type, sorting, buffer reads and elapsed time. A sequential scan on a tiny table can be the optimal plan. ANALYZE executes the query; avoid running it on mutating production statements without understanding side effects. Indexes cost disk and increase write work. Use representative volumes and workloads rather than invented benchmark numbers.

### G2. Concurrency and transactions

A read-then-insert check can race:

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant D as Database
    A->>D: Check subscription
    B->>D: Check subscription
    D-->>A: Not found
    D-->>B: Not found
    A->>D: Insert pair
    B->>D: Insert same pair
    D-->>B: Conflict (if unique)
```

Both requests can see no row. A unique constraint still wins; one insert succeeds, the other waits and then fails or takes its ON CONFLICT branch if the first commits.

ACID:
- Atomicity: all changes in a transaction or none.
- Consistency: transactions maintain defined invariants when designed correctly.
- Isolation: control how concurrent transactions interact.
- Durability: successful committed changes survive specified failures, subject to configuration.

PostgreSQL uses MVCC (multi-version concurrency control) to provide transaction snapshots; old row versions require cleanup. Read Committed normally uses a fresh snapshot per statement, so a multi-step invariant can still race. Use an atomic statement, row locks in a consistent order, or appropriate isolation with retries. Do not hold a transaction open while waiting for remote API calls.

Example: swap two positions in the same playlist.

```sql
BEGIN;
SELECT id FROM playlists WHERE id = 1 FOR UPDATE;
SET CONSTRAINTS playlist_videos_playlist_id_position_key DEFERRED;
UPDATE playlist_videos
SET position = CASE position WHEN 1 THEN 2 WHEN 2 THEN 1 END
WHERE playlist_id = 1 AND position IN (1,2);
COMMIT;
```

This relies on the unique constraint's generated name from the lab schema and assumes all playlist writers take the same parent lock. Prefer explicitly named constraints in real migrations.

### G3. Backend integration for a React developer

Client sends intent, not trusted IDs/roles. Backend authenticates, authorizes the resource and validates input. Database enforces constraints. Return an appropriate API representation, not raw DB errors.

Illustrative Node-style function accepting a trusted authenticated ID and a parameterized PostgreSQL client:

```ts
async function subscribe(
  db: { query: (sql: string, params: unknown[]) => Promise<unknown> },
  authenticatedUserId: string,
  channelId: string
) {
  await db.query(
    `INSERT INTO subscriptions (user_id, channel_id)
     VALUES ($1, $2)
     ON CONFLICT (user_id, channel_id) DO NOTHING`,
    [authenticatedUserId, channelId]
  );
}
```

This is not a complete endpoint: validate identifiers, enforce permissions (e.g. private channels), map constraint errors, log safely and handle timeouts. Bind values instead of concatenating SQL. BIGINT can exceed JavaScript's safe integer range; use an agreed string or bigint representation and serialize accordingly. An ORM is useful but does not replace understanding the generated schema, indexes and SQL.

### G4. Security, data lifecycle and reliability

- Separate migration/admin credentials from application roles. Grant only required access.
- Enforce tenant boundaries in queries or appropriate RLS. A foreign key alone does not prove the requesting user owns the row. For multi-tenant data consider composite tenant-aware keys/FKs; audit policies and privileged-role bypass behavior.
- Store password hashes using approved password-hashing libraries, not plaintext; keep secrets server-side. Do not log full sensitive records.
- Define retention, restoration and purge workflows, with explicit handling of dependent rows, object storage, caches and backups. Keep a deletion audit where appropriate without retaining unnecessary private data.
- Test restoring backups; a backup that cannot be restored is not a recovery plan. Decide acceptable recovery point and time objectives.
- Use connection pools with bounded concurrency. Watch query latency, lock waits, deadlocks, slow queries, storage growth, replication lag if present, pool saturation and error rates.
- Store video media in suitable object storage/CDN, and store metadata and references in the relational DB. Coordinate side effects via a durable outbox or reconciliation rather than assuming an SQL transaction rolls back external uploads.

### G5. Migrations and schema evolution

For a new required column on a large live table:

1. Add a backward-compatible optional column.
2. Deploy code that can work with old/new schema and writes the new value.
3. Backfill historical rows in bounded batches.
4. Check missing/invalid values and enforce the constraint with an appropriate migration strategy.
5. Switch readers; remove obsolete data only after rollback windows.

Review locks and migration runtime on representative data; monitor and plan recovery. For online index creation, PostgreSQL supports concurrent creation with version-specific restrictions. Avoid direct changes in production and test forward/rollback or roll-forward steps. Do not assume schema change is safe just because the ORM migration succeeds on an empty development DB.

## H. Comparisons and trade-offs

| Decision | Default starting point | When to choose differently |
|---|---|---|
| One table vs 1:1 split | Keep cohesive facts together | Optional, separate lifecycle, privileges or wide data |
| Junction vs ID array | Junction with native constraints | Embedded value list without independent referential needs |
| Surrogate vs natural | Stable surrogate plus business uniqueness | Naturally immutable minimal key is preferable |
| Composite vs surrogate junction PK | Composite if association identifies row | Single-ID references are frequent or repeats allowed |
| Enum vs lookup | Small stable CHECK/enum | Metadata, frequent operational changes |
| Hard vs soft delete | Model lifecycle explicitly | Recovery window, retention and privacy policy |
| Normalized vs denormalized | Normalized source of truth | Measured read bottleneck; document consistency strategy |
| Centralized vs distributed IDs | Single identity sequence | Multiple independent writers or offline merge |

A materialized view, cache or derived counter can accelerate reads without making the main transactional schema ambiguous. They add refresh/lag or invalidation complexity. Do not add them before identifying the expensive access path.

## I. Common mistakes and misconceptions

| Mistake | Why it fails / remedy |
|---|---|
| Put every fact in one table | Redundant facts cause anomalies; decompose by dependencies |
| Duplicate a channel for co-owners | Two identities for one channel; use membership junction |
| Assume FK implies uniqueness | Child repetitions are normal; add UNIQUE for 1:1 |
| Assume every parent must have a child | FK only enforces child reference; additional invariant if required |
| Surrogate ID prevents all duplicates | Add domain-specific unique constraints |
| Unique user+video on comments | Blocks legitimate second comment; separate comment id |
| Timestamp deduplicates requests | Retried events may have different timestamps; use idempotency policy |
| CHECK alone requires a value | NULL may pass; add NOT NULL when needed |
| Rely on frontend validation | Concurrent or direct writes bypass it; apply backend + DB protections |
| FK always gets child index | PostgreSQL does not do so; assess queries |
| CASCADE everywhere | Unintended mass loss; define ownership and retention |
| SET NULL breaks referential integrity | Null is a permitted absent association when configured |
| Primary keys cannot change in SQL | They can; stable identity is a design principle |
| UUID grants access security | Identifiers are not authorization |
| Normalization always hurts performance | Depends on query patterns, data volume, indexes and plans |
| Soft delete equals erasure | Data is still stored; enforce appropriate purge and retention |
| SELECT results naturally ordered | Use ORDER BY with deterministic ties |
| N+1 ORM queries are joins | Batch or join as appropriate; inspect actual queries |

## J. Senior, lead and architect insights

**Additional Engineering Insight.**

- **Correctness at concurrency:** identify invariants before choosing locking/isolation. An example is preventing removal of the last channel owner when two admins act concurrently. Use a serialized per-channel workflow, validate state after locking, retry appropriately.
- **Read/write amplification:** deep join chains can increase read work; redundant copies increase write work and drift risk. Start normalized. Trace actual hot paths and choose targeted indexes or derived read models.
- **Bounded contexts:** not every service should own the same data. Across service/database boundaries, foreign keys may not be available; define ownership, stable identifiers and explicit eventual consistency/reconciliation. Within one database, use native constraints.
- **Scaling sequence:** measure first, fix query and indexes, pool connections, then consider vertical scaling, replicas, partitioning or sharding. Replication can introduce stale reads; partitioning is not automatically a speed improvement. Cross-shard relationships and distributed transactions increase complexity.
- **Evolution:** clarify cardinality changes early; one owner → many roles is a business and authorization migration, not just adding a table. Preserve backwards compatibility and validate the backfill.
- **Risk/cost:** excessive indexes, wide keys, unused retained data and large cascades have operational costs. Decide who owns schema changes, access policies and recovery procedures.

Review questions for a design: What are the invariants? Who is allowed to write? What happens under concurrent writes? How will deletes propagate? Which queries are on critical paths? Can we restore or migrate without unacceptable downtime? Which assumptions would change if customer count doubled?

The transcript introduces distributed IDs and mentions CAP theorem, consistent hashing and system design as follow-on topics. These are not taught in detail in the supplied material.

## K. Interview preparation

### Junior

1. **Database vs DBMS?** Data collection vs management software. PostgreSQL is the latter.
2. **What is a primary key?** A chosen unique, non-null row identifier, ideally stable. Example: users.id. Follow-up: does it ensure unique emails? No.
3. **What is a foreign key?** A constraint requiring a non-null child reference to match an eligible unique parent key. It can repeat on the child.
4. **How implement 1:N?** Put FK on the many side. Add NOT NULL if each child needs its parent.
5. **What is 1NF?** A relational representation with single domain values rather than ad hoc repeating groups. Follow-up: why separate tags?
6. **Why use a junction table?** It resolves N:M into two 1:N links and can store attributes about the association.

### Mid-level

7. **A user can like or dislike one video, not both. Design it.** reactions(user_id, video_id, type) with unique pair, FKs and allowed-value constraint. Upsert changes type. A triple key would wrongly permit both.
8. **How prevent duplicate subscriptions under simultaneous requests?** Unique pair plus conflict handling. A prior SELECT alone races.
9. **Where should playlist position live?** On the association, not on video. One video can have different positions in different lists. Protect position uniqueness per playlist and serialize reorders.
10. **Surrogate vs natural key?** Surrogate is stable and independent of business attributes; natural has domain meaning and may change. Use a surrogate with separate business uniqueness when appropriate. Composite natural keys can also make excellent keys.
11. **2NF vs 3NF?** 2NF removes non-prime facts depending on only part of a candidate key; 3NF removes inappropriate transitive dependencies. Tag category belongs to tag, user name belongs to user. A generated ID alone doesn't solve dependency problems.
12. **Why did deleting a referenced row fail?** FK action may intentionally reject deletion. Inspect dependencies; choose explicit lifecycle actions rather than dropping constraints.
13. **Why does LEFT JOIN show more rows than expected?** One parent can match multiple children; this is row multiplication, not automatically duplicate database data. Aggregate at the correct grain.

### Senior

14. **Slow query on videos filtered by channel, sorted by recent creation: what do you do?** Inspect plan and representative cardinalities; consider (channel_id, created_at DESC, id DESC). Check actual vs estimated rows and write cost. Never assume adding a random index helps.
15. **NO ACTION vs RESTRICT?** PostgreSQL NO ACTION can be deferred with a deferrable FK; RESTRICT cannot. Both ordinarily prevent invalid references. Check the target DBMS.
16. **How prevent replies across videos?** Composite FK referencing (video_id,id); store nullable parent id. Cycles require a separate rule. A simple FK alone cannot establish same-video membership.
17. **How model concurrent playlist reorder?** Define ordering and uniqueness, lock parent consistently, use a transaction with safe updates or deferrable constraint, test simultaneous writers and rollbacks.
18. **Does an ORM protect referential integrity?** Only if the DB constraints actually exist and are enforced. ORM validation is not sufficient for other writers.
19. **Why is a BIGINT PK not always best?** Multiple writers can independently generate conflicting IDs; UUIDs or coordinated allocation help. Consider storage, index locality and migrations.
20. **A normalized schema causes slow dashboard reads. Denormalize?** First inspect plans and indexes. Consider pre-aggregation/cache/materialized views; define freshness, repair and update responsibilities before duplication.

### Lead and architect

21. **How move one-owner channels to multiple collaborators?** Define exclusive/additive roles; introduce membership table, backfill owners, update reads/writes, verify permissions, safely retire old ownership source. Plan compatibility with old clients.
22. **How prevent one tenant accessing another's record?** Backend authorization, validated tenant context, tenant-aware constraints and potentially RLS with tested policies. An ID is not a permission.
23. **What if user A requests deletion?** Inventory dependencies, define permitted retention and purge, remove or anonymize data according to policy, reconcile external objects, preserve only justified audit data. Test recovery and ensure cascade scope is intentional.
24. **When shard a database?** After measured limitations cannot be solved economically with simpler optimizations. Examine query locality, shard key, hot partitions, cross-shard operations, ID generation, operational complexity. Do not start by sharding.
25. **How guarantee an owner exists after simultaneous requests remove owners?** Serialize at channel boundary and check invariant inside transaction or use suitable isolation with retries. A unique constraint alone cannot enforce minimum one child.
26. **How assess a schema design in code review?** Ask what business fact each row represents, key candidates, optionality, constraints, lifecycle, transactional boundaries, query patterns, migrations and privacy boundaries.

## L. Exercises — attempt before reading hints

| Exercise | Requirements and success criteria |
|---|---|
| 1. Model school enrollment (15 min) | Students, courses, enrollment date/status. Both sides many; prevent repeated active enrollment under your stated policy. Draw ERD |
| 2. Normalize a report (20 min) | Starting fields enrollment_id, student_id, student_name, course_id, course_title, educator_id, educator_name. State dependencies; split into entities; show lossless join |
| 3. Video platform lab (45–70 min) | Run F schema, insert data, retrieve playlist and comments, demonstrate four constraint failures, test deletion of association |
| 4. Concurrency challenge (30 min) | Use two SQL sessions to attempt same subscription; test unique constraint/upsert and rollback behavior |
| 5. Design evolution (30 min) | Add multiple channel roles, choose exclusive vs additive, migrate old owners without losing access; test last-owner removal |

### Hints / solutions

1. enrollments(student_id, course_id, enrolled_at, status). Unique pair if lifetime one enrollment; if repeated terms use a term/attempt key or active-only uniqueness with a defined history policy.
2. student_id → student_name; course_id → course_title and educator_id if one assigned educator; educator_id → educator_name. Keep students, educators, courses, enrollments. Adapt if educator-course is N:M. Do not infer business rules just from sample rows.
3. Use F2/F3. Delete a playlist and verify link rows disappear while videos remain. Attempt to delete a channel with videos and verify restriction. Run in disposable DB.
4. Session A begins and inserts pair, B attempts same pair, A commits/rolls back; observe B behavior. With DO NOTHING the conflicting operation should not insert a second row. Roll back all experiments.
5. Add permissions/memberships; backfill one owner per channel, audit counts, deploy compatibility code. Serialize ownership modifications on channel. Test two owners attempting removal concurrently.

**Mini-project extension for your backend learning:** expose POST /subscriptions, PUT /videos/:id/reaction and GET /playlists/:id/videos in Express or NestJS. Derive identity from auth, validate inputs, parameterize queries, return appropriate errors and add integration tests against a real database. Build React UI only after invariants work.

## M. Active recall

Answer without reading:

1. What failures can arise from one giant combined table?
2. Why is a relationship different from a relation?
3. How can we change 1:1 to 1:N?
4. Which key prevents duplicate playlist videos? Which prevents duplicate positions?
5. Why does a unique user/video key work for reactions but not comments?
6. Why might adding a surrogate id not fix a 2NF violation?
7. Why can a foreign key be nullable while a primary key cannot?
8. What happens if SET DEFAULT points to no parent?
9. Why is checking for existing subscriptions in backend code insufficient?
10. What is the difference between partitioning a table and normalizing it?
11. When should a retention policy be decided?
12. Explain how you would model the same video in five playlists, with different positions.

### Answer key

1. Insert, update and delete anomalies.
2. A relation is a formal tabular structure; relationship is an association.
3. Remove unique constraint on FK, retaining FK if children still require valid parents.
4. Pair (playlist_id,video_id); pair (playlist_id,position).
5. One reaction per pair is assumed; multiple comments are legitimate.
6. Dependencies on alternate candidate keys still exist.
7. Optional relationship may be absent; identity must exist.
8. The action fails if the resulting reference violates the constraint.
9. Concurrent requests can pass the prior check; DB uniqueness resolves the race.
10. Partitioning is physical/logical organization of rows or columns for operational reasons; normalization is dependency-based logical decomposition.
11. Before defining deletion actions, considering business obligations and recovery.
12. Five link rows referencing the same video id, each with its own playlist and position.

## N. Quick revision cheat sheet

- Entity = one real instance. Attribute = property. Table = relation representation.
- 1:1: UNIQUE FK, optionally shared PK. 1:N: FK on many side. N:M: junction with appropriate unique key.
- PK = UNIQUE + NOT NULL; FK = valid reference unless optional.
- CHECK does not automatically mean NOT NULL.
- Candidate key = minimal unique identifier; alternate keys matter even with surrogate IDs.
- 1NF: values from the intended domain; avoid repeating groups.
- 2NF: no partial non-prime dependency on a candidate key.
- 3NF: no disallowed transitive dependency. Key, whole key, nothing but key mnemonic.
- Referential actions: NO ACTION / RESTRICT / CASCADE / SET NULL / SET DEFAULT.
- Use JOIN to reconstruct facts, ORDER BY for guaranteed ordering.
- A check-before-insert can race: unique constraint plus upsert/transaction.
- Index for actual queries, not every column. PostgreSQL FKs do not automatically index children.
- Use parameterized queries; never expose privileged DB credentials.
- Soft delete is a lifecycle state, not erasure.
- Normalize first; denormalize deliberately with consistency and repair plan.

```sql
CREATE TABLE child (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  parent_id bigint NOT NULL REFERENCES parent(id),
  amount integer NOT NULL CHECK (amount > 0),
  UNIQUE (parent_id, id)
);
```

This pattern assumes a parent table exists. Unique(parent_id,id) is redundant for simple row uniqueness because id is already unique, but can support a matching composite foreign key if required.

## O. Key takeaways and knowledge connections

**Must understand:** cardinality, optionality, PK/FK, constraints, candidate keys, dependency-based normalization and anomalies.

**Must practice:** turn plain requirements into an ERD, create SQL tables with constraints, insert invalid data intentionally, join normalized data, test concurrent writes.

**Advanced:** MVCC, isolation, query plans, index selection, schema migration, tenant isolation, retention and distributed identity.

**Skip for now:** distributed databases, CAP nuances, consistent hashing, deep optimizer internals and advanced normal forms until you can design and query a correct relational schema.

For a React developer, schema design is the backend equivalent of making invalid application state impossible, except that multiple processes and concurrent requests can modify it. Your TypeScript types and Zod schemas help explain intent, while constraints protect the stored state. Learn SQL even if you plan to use an ORM.

## P. Revision plan for a busy developer

| Day | Time | Activity |
|---|---:|---|
| 0 | 35–50 min | Read core notes; draw video model from memory |
| 1 | 10 min | Recall 1:1 / 1:N / N:M and keys |
| 3 | 30 min | Run lab or normalize an existing schema |
| 7 | 15 min | Answer interview scenarios; review mistakes |
| 14 | 15 min | Teach normalization and concurrency without notes |
| 30 | 20 min | Model a new domain, review cheat sheet and test invariants |

If time is limited, split the day-zero reading across several short sessions.

## Q. Further learning and references

Primary source: supplied Caleb Curry transcript. No timestamps or video URL supplied, so no precise video citations are invented.

Technical verification and next steps:
- [PostgreSQL — Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html): PK, FK, uniqueness, checks, referential actions and null semantics.
- [PostgreSQL — CREATE TABLE](https://www.postgresql.org/docs/18/sql-createtable.html): concrete syntax, deferrable constraints and behavior.
- [PostgreSQL — Identity columns](https://www.postgresql.org/docs/18/ddl-identity-columns.html): generated IDs.
- [PostgreSQL — Multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html): building the right query-oriented indexes.
- [PostgreSQL — INSERT](https://www.postgresql.org/docs/18/sql-insert.html): conflict handling and upsert.
- [PostgreSQL — SQL language](https://www.postgresql.org/docs/18/sql.html): continue from design into queries, joins, EXPLAIN and concurrency.
- [PostgreSQL — Row security](https://www.postgresql.org/docs/18/ddl-rowsecurity.html): read after learning basic authorization, constraints and transactions.

**Scope and accuracy notes:** No original whiteboard images or timestamps were available. SQL schema, API example, interview questions and production practices are educational extensions. PostgreSQL-specific behavior is distinguished from portable relational design. The sample assumptions (single owner, unique reaction/subscription pair and playlist entry, tag globally unique, comment lifecycle) are design decisions, not claims about every video platform. Check applicable DBMS/version and measure production workloads.
