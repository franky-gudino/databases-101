---
theme: seriph
background: https://cover.sli.dev
title: "Databases 101"
info: |
  ## Databases 101
  An introduction to databases for front-end engineers moving into backend development.
class: text-center
transition: slide-left
drawings:
  persist: false
---

# Databases 101

A backend fundamentals course for front-end engineers

<div class="abs-br m-6 text-sm opacity-50">
  Lesson 1 of 4
</div>

---
layout: center
class: text-center
---

# Course Overview

<div class="grid grid-cols-2 gap-8 mt-8 text-left">
<div v-click>

**Lesson 1** — Foundations
- What is a database?
- Types of databases
- Relational fundamentals

</div>
<div v-click>

**Lesson 2** — SQL
- SQL basics & CRUD
- Relationships & JOINs

</div>
<div v-click>

**Lesson 3** — Performance & Reliability
- Indexes & performance
- Transactions & ACID

</div>
<div v-click>

**Lesson 4** — Design & Tooling
- Database design & normalization
- ORMs & how backends talk to DBs

</div>
</div>

---
layout: section
---

# Lesson 1

## Foundations

---

# Where Does a Database Fit?

You already know the front-end side. Here's the full picture:

<div class="mt-8">

```mermaid {scale: 0.75}
flowchart LR
  A["🌐 Browser\n(React / Vue)"] -->|HTTP request| B["⚙️ API Server\n(Node / Python)"]
  B -->|Query| C["🗄️ Database\n(Postgres / MySQL)"]
  C -->|Rows / Documents| B
  B -->|JSON response| A
```

</div>

<div class="mt-6 grid grid-cols-3 gap-4 text-center text-sm">
  <div v-click class="border border-gray-400 rounded p-3">
    <div class="font-bold">Front-end</div>
    <div class="opacity-70">Renders UI, sends requests</div>
  </div>
  <div v-click class="border border-gray-400 rounded p-3">
    <div class="font-bold">API / Back-end</div>
    <div class="opacity-70">Business logic, auth, routing</div>
  </div>
  <div v-click class="border border-gray-400 rounded p-3">
    <div class="font-bold">Database</div>
    <div class="opacity-70">Persistent, structured data storage</div>
  </div>
</div>

---

# What Is a Database?

<div class="grid grid-cols-2 gap-10 mt-6">
<div>

A **database** is an organized collection of data that can be:

<v-clicks>

- **Stored** persistently (survives restarts)
- **Retrieved** efficiently via queries
- **Updated** safely, even by multiple users at once
- **Protected** from corruption and unauthorized access

</v-clicks>

</div>
<div>

<div v-click class="mt-2">

**Without a database you'd have:**

- Flat files (CSV, JSON on disk)
- No concurrent access safety
- No fast searching or filtering
- Data lost on server restart

</div>

</div>
</div>

<div v-click class="mt-8 border-l-4 border-blue-400 pl-4 italic opacity-80">
Think of it like the difference between keeping notes in a text file vs. a spreadsheet with formulas, filters, and shared access.
</div>

---

# Types of Databases

<div class="grid grid-cols-2 gap-6 mt-6">

<div v-click class="border border-blue-400 rounded p-4">
  <div class="font-bold text-blue-400 mb-2">Relational (SQL)</div>
  <div class="text-sm mb-2">Data in tables with rows & columns. Strict schema. Relationships via foreign keys.</div>
  <div class="text-xs opacity-70">PostgreSQL, MySQL, SQLite, SQL Server</div>
</div>

<div v-click class="border border-green-400 rounded p-4">
  <div class="font-bold text-green-400 mb-2">Document</div>
  <div class="text-sm mb-2">Data stored as JSON-like documents. Flexible schema. Good for hierarchical data.</div>
  <div class="text-xs opacity-70">MongoDB, Firestore, CouchDB</div>
</div>

<div v-click class="border border-yellow-400 rounded p-4">
  <div class="font-bold text-yellow-400 mb-2">Key-Value</div>
  <div class="text-sm mb-2">Simple map of key → value. Extremely fast. Great for caching & sessions.</div>
  <div class="text-xs opacity-70">Redis, DynamoDB, Memcached</div>
</div>

<div v-click class="border border-purple-400 rounded p-4">
  <div class="font-bold text-purple-400 mb-2">Graph</div>
  <div class="text-sm mb-2">Data as nodes and edges. Ideal for highly connected data like social networks.</div>
  <div class="text-xs opacity-70">Neo4j, Amazon Neptune</div>
</div>

</div>

---

# SQL vs. NoSQL — When to Use Which

<div class="text-sm mt-2">

| | **Relational (SQL)** | **NoSQL** |
|---|---|---|
| Schema | Strict, defined upfront | Flexible, can vary per record |
| Relationships | Native (JOINs) | Manual or embedded |
| Scaling | Vertical (bigger machine) | Horizontal (more machines) |
| Consistency | Strong (ACID) | Often eventual |
| Best for | Structured business data | Flexible / high-scale data |

</div>

<div class="mt-3 grid grid-cols-2 gap-4 text-sm">
<div v-click class="border-l-4 border-blue-400 pl-4">

**Pick SQL when:**
- Data has clear structure and relationships
- You need strong consistency (finance, inventory)
- Queries are complex and varied

</div>
<div v-click class="border-l-4 border-green-400 pl-4">

**Pick NoSQL when:**
- Schema changes frequently
- You need horizontal scale at very high volume
- Data is naturally document-shaped

</div>
</div>

<div v-click class="mt-3 text-sm opacity-70 italic">
👉 Most apps start with a relational database. We'll focus on <strong>MySQL</strong> for the rest of this course.
</div>

---
layout: section
---

# Relational Database Fundamentals

---

# Tables, Rows, and Columns

A relational database organizes data into **tables** — you can think of them like spreadsheets.

<div class="mt-6">

**`users` table:**

| id | name | email | created_at |
|---|---|---|---|
| 1 | Alice | alice@example.com | 2024-01-10 |
| 2 | Bob | bob@example.com | 2024-02-14 |
| 3 | Carol | carol@example.com | 2024-03-01 |

</div>

<div class="grid grid-cols-3 gap-4 mt-6 text-sm text-center">
  <div v-click class="border rounded p-3">
    <div class="font-bold">Table</div>
    <div class="opacity-70">A collection of related records<br>(like a class in OOP)</div>
  </div>
  <div v-click class="border rounded p-3">
    <div class="font-bold">Row (Record)</div>
    <div class="opacity-70">One instance of that entity<br>(like an object instance)</div>
  </div>
  <div v-click class="border rounded p-3">
    <div class="font-bold">Column (Field)</div>
    <div class="opacity-70">One attribute of that entity<br>(like an object property)</div>
  </div>
</div>

---

# Mapping to What You Already Know

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

**TypeScript interface → Database table:**

```ts
interface User {
  id: number
  name: string
  email: string
  createdAt: string
}
```

```
┌────┬───────┬───────────────────┬────────────┐
│ id │ name  │ email             │ created_at │
├────┼───────┼───────────────────┼────────────┤
│  1 │ Alice │ alice@example.com │ 2024-01-10 │
└────┴───────┴───────────────────┴────────────┘
```

</div>

<div>

**`User[]` → Table rows:**

```ts
const users: User[] = [
  { id: 1, name: "Alice", email: "alice@example.com", createdAt: "2024-01-10" },
  { id: 2, name: "Bob",   email: "bob@example.com",   createdAt: "2024-02-14" },
]
```

<div v-click class="mt-3 border-l-4 border-blue-400 pl-3 text-sm opacity-80 italic">
A DB table is a typed, persistent, queryable array of objects.
</div>

<div v-click class="mt-3 border-l-4 border-yellow-400 pl-3 text-sm">
TypeScript enforces types at <em>compile time</em>. MySQL enforces them at <em>runtime</em> — a wrong type is rejected at the DB level, not just in your editor.
</div>

</div>

</div>

---

# Data Types

Every column has a **type** — the database enforces this automatically.

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">

<div>

**Common MySQL types:**

| Type | Examples |
|---|---|
| `INT` | 1, 42, -7 |
| `DECIMAL(p,s)` | 9.99, 3.14 |
| `VARCHAR(n)` | "Alice", "hello" |
| `TEXT` | Long strings |
| `TINYINT(1)` | 0 / 1 (boolean) |
| `DATE` | 2024-01-10 |
| `DATETIME` | 2024-01-10 14:30:00 |
| `CHAR(36)` | UUID string |

</div>

<div>

<div v-click class="border-l-4 border-yellow-400 pl-4 mb-4">

**Why types matter:**
- Prevents storing `"abc"` in a price column
- Enables efficient storage & indexing
- Enables date math, numeric operations
- Protects data integrity at the DB level

</div>

<div v-click class="border-l-4 border-blue-400 pl-4 text-xs">

Unlike JavaScript (dynamically typed), databases enforce types strictly — a column defined as `INTEGER` will reject a string.

</div>

</div>

</div>

---

# Primary Keys

Every table should have a **primary key** — a column (or set of columns) that **uniquely identifies each row**.

<div class="mt-6">

```sql
CREATE TABLE users (
  id    INT AUTO_INCREMENT PRIMARY KEY,  -- MySQL auto-increment
  name  VARCHAR(100),
  email VARCHAR(255) UNIQUE
);
```

</div>

<div class="grid grid-cols-2 gap-6 mt-6 text-sm">

<div v-click>

**Rules of a primary key:**
- Must be unique across all rows
- Cannot be NULL
- Should never change once assigned

</div>

<div v-click>

**Common patterns:**
- `INT AUTO_INCREMENT` — simple integer (1, 2, 3…) ← MySQL default
- `CHAR(36)` UUID — globally unique, harder to guess
- Natural key — e.g. email (use cautiously, it can change)

</div>

</div>

<div v-click class="mt-6 text-sm border-l-4 border-blue-400 pl-4 opacity-80">
Think of a primary key like `array[index]` — it's how you point to exactly one record in the table.
</div>

---

# Foreign Keys

A **foreign key** is a column that references the primary key of another table, creating a **relationship** between tables.

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

```sql
CREATE TABLE posts (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  title   VARCHAR(255),
  body    TEXT,
  user_id INT,
  FOREIGN KEY (user_id)
    REFERENCES users(id)
);
```

<div class="mt-4 text-sm border-l-4 border-blue-400 pl-3">

`user_id` in `posts` must match an existing `id` in `users`. The DB will reject an insert that references a non-existent user.

</div>

</div>

<div>

```mermaid {scale: 0.65}
erDiagram
  users {
    int id PK
    string name
    string email
  }
  posts {
    int id PK
    string title
    text body
    int user_id FK
  }
  users ||--o{ posts : "has many"
```

</div>

</div>

---

# Schema

A **schema** is the blueprint of your database — it defines all tables, columns, types, and constraints.

<div class="mt-6 grid grid-cols-2 gap-8">

<div>

```sql
-- MySQL schema definition
CREATE TABLE users (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  email      VARCHAR(255) UNIQUE NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE posts (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  title      VARCHAR(255) NOT NULL,
  body       TEXT,
  user_id    INT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

</div>

<div class="text-sm">

<div v-click class="mb-4">

**Common constraints:**

| Constraint | Meaning |
|---|---|
| `PRIMARY KEY` | Unique + not null |
| `NOT NULL` | Value is required |
| `UNIQUE` | No duplicates allowed |
| `DEFAULT` | Value if none provided |
| `REFERENCES` | Foreign key link |

</div>

<div v-click class="border-l-4 border-yellow-400 pl-4 text-xs">
Schema changes in production require **migrations** — we'll cover this in Lesson 4.
</div>

</div>

</div>

---
layout: center
class: text-center
---

# Lesson 1 — Recap

<div class="grid grid-cols-2 gap-6 mt-8 text-left text-sm">

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Databases in the stack</div>
  Browser → API Server → Database → API Server → Browser
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Types of databases</div>
  Relational, Document, Key-Value, Graph — use SQL for most apps
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Relational fundamentals</div>
  Tables = typed arrays of objects. Rows = records. Columns = fields.
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Keys & schemas</div>
  Primary keys uniquely identify rows. Foreign keys link tables. Schemas enforce structure.
</div>

</div>

<div v-click class="mt-8 opacity-60 text-sm">
Next up: <strong>Lesson 2 — SQL Basics & Relationships</strong>
</div>

---
layout: section
---

# Lesson 2

## SQL Basics & Relationships

---

# What Is SQL?

**SQL** (Structured Query Language) is how you talk to a relational database.

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

<v-clicks>

- Declarative — describe **what** you want, not **how** to get it
- Works across MySQL, Postgres, SQLite (mostly the same)
- Four core operations: **CRUD**

</v-clicks>

<div v-click class="mt-4 text-sm">

| Operation | SQL | REST |
|---|---|---|
| Create | `INSERT` | `POST` |
| Read | `SELECT` | `GET` |
| Update | `UPDATE` | `PUT / PATCH` |
| Delete | `DELETE` | `DELETE` |

</div>

</div>
<div v-click>

```sql
-- This is a SQL query
SELECT name, email
FROM   users
WHERE  id = 1;
```

<div class="mt-4 border-l-4 border-blue-400 pl-3 text-sm">
Read it like English:<br>"Give me the <em>name</em> and <em>email</em> from <em>users</em> where <em>id</em> is 1."
</div>

<div v-click class="mt-4 border-l-4 border-yellow-400 pl-3 text-sm">
Unlike TypeScript, SQL has no variables or loops — it's purely declarative. The DB engine figures out <em>how</em> to retrieve the data efficiently.
</div>

</div>
</div>

---

# Our Sample Dataset

We'll use these two tables for all Lesson 2 examples.

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

**`users`**

| id | name | email | created_at |
|---|---|---|---|
| 1 | Alice | alice@example.com | 2024-01-10 |
| 2 | Bob | bob@example.com | 2024-02-14 |
| 3 | Carol | carol@example.com | 2024-03-01 |

</div>
<div>

**`posts`**

| id | title | user_id | published |
|---|---|---|---|
| 1 | Hello World | 1 | 1 |
| 2 | My second post | 1 | 1 |
| 3 | Draft post | 2 | 0 |
| 4 | Carol's post | 3 | 1 |

</div>
</div>

<div class="mt-6 border-l-4 border-yellow-400 pl-3 text-sm">
Follow along at <strong>db-fiddle.com</strong> (MySQL 8.0) — next slide has the SQL to paste in.
</div>

---

# Setting Up db-fiddle

Paste this into the **left pane** at db-fiddle.com (MySQL 8.0), then hit **Run**:

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at DATE
);
CREATE TABLE posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  user_id INT,
  published TINYINT(1) DEFAULT 0,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
INSERT INTO users (name, email, created_at) VALUES
  ('Alice', 'alice@example.com', '2024-01-10'),
  ('Bob',   'bob@example.com',   '2024-02-14'),
  ('Carol', 'carol@example.com', '2024-03-01');
INSERT INTO posts (title, user_id, published) VALUES
  ('Hello World',    1, 1),
  ('My second post', 1, 1),
  ('Draft post',     2, 0),
  ('Carol\'s post',  3, 1);
```

---

# SELECT — Reading Data

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

**Select all columns:**
```sql
SELECT * FROM users;
```

**Select specific columns:**
```sql
SELECT name, email FROM users;
```

**Filter with WHERE:**
```sql
SELECT * FROM users
WHERE id = 2;
```

**Multiple conditions:**
```sql
SELECT * FROM posts
WHERE published = 1
  AND user_id = 1;
```

</div>
<div>

**Sort results:**
```sql
SELECT * FROM users
ORDER BY name ASC;
```

**Limit results:**
```sql
SELECT * FROM users
ORDER BY created_at DESC
LIMIT 2;
```

<div v-click class="mt-4 border-l-4 border-blue-400 pl-3">

`WHERE`, `ORDER BY`, and `LIMIT` can be combined freely. Think of them as array `.filter()`, `.sort()`, and `.slice()` chained together.

</div>

</div>
</div>

---

# SELECT — Interactive Exercise

<div class="mb-4">Given the <code>users</code> and <code>posts</code> tables, write a query for each question:</div>

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

<v-clicks>

**1. Get all users**

```sql
SELECT * FROM users;
```

**2. Get only names of users, A→Z**

```sql
SELECT name FROM users
ORDER BY name ASC;
```

**3. Get the 2 most recent users**

```sql
SELECT * FROM users
ORDER BY created_at DESC
LIMIT 2;
```

</v-clicks>

</div>
<div>

<v-clicks>

**4. Get all published posts**

```sql
SELECT * FROM posts
WHERE published = 1;
```

**5. Get Alice's posts (user_id = 1)**

```sql
SELECT * FROM posts
WHERE user_id = 1;
```

**6. Get Alice's published posts only**

```sql
SELECT * FROM posts
WHERE user_id = 1
  AND published = 1;
```

</v-clicks>

</div>
</div>

---

# INSERT — Creating Data

```sql
-- Insert a single row
INSERT INTO users (name, email, created_at)
VALUES ('Dave', 'dave@example.com', NOW());
```

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

**Insert multiple rows at once:**
```sql
INSERT INTO users (name, email, created_at)
VALUES
  ('Eve',   'eve@example.com',   NOW()),
  ('Frank', 'frank@example.com', NOW());
```

</div>
<div v-click>

**What MySQL returns:**

```
Query OK, 1 row affected
-- or for multi-row:
Query OK, 2 rows affected
```

The new row's auto-generated `id` is available via `LAST_INSERT_ID()`.

</div>
</div>

<div v-click class="mt-4 border-l-4 border-yellow-400 pl-3 text-sm">

**Note:** You don't insert `id` — MySQL generates it automatically via `AUTO_INCREMENT`. You also don't need `created_at` if the column has `DEFAULT CURRENT_TIMESTAMP`.

</div>

---

# UPDATE — Modifying Data

```sql
-- Update a specific row
UPDATE users
SET    name  = 'Alice Smith',
       email = 'alice.smith@example.com'
WHERE  id = 1;
```

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div v-click>

**Update multiple rows at once:**
```sql
-- Unpublish all of Bob's posts
UPDATE posts
SET    published = 0
WHERE  user_id = 2;
```

</div>
<div v-click>

**⚠️ The most dangerous mistake in SQL:**
```sql
-- WHERE-less UPDATE affects EVERY row
UPDATE users
SET name = 'Oops';
-- All users now named "Oops"
```

</div>
</div>

<div v-click class="mt-4 border-l-4 border-red-400 pl-3 text-sm">
Always include a <code>WHERE</code> clause on <code>UPDATE</code> and <code>DELETE</code> unless you truly mean to affect every row.
</div>

---

# DELETE — Removing Data

```sql
-- Delete a specific row
DELETE FROM users
WHERE id = 3;
```

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div v-click>

**Delete with a condition:**
```sql
-- Remove all unpublished posts
DELETE FROM posts
WHERE published = 0;
```

</div>
<div v-click>

**⚠️ Same danger as UPDATE:**
```sql
-- No WHERE = deletes everything
DELETE FROM users;
```

</div>
</div>

<div v-click class="mt-4 border-l-4 border-blue-400 pl-3 text-sm">

**Safe habit:** Run a `SELECT` with the same `WHERE` first to confirm what you're about to delete, then swap it for `DELETE`.

```sql
-- 1. Check first
SELECT * FROM posts WHERE published = 0;
-- 2. Then delete
DELETE FROM posts WHERE published = 0;
```

</div>


---
layout: section
---

# Relationships & JOINs

---

# Types of Relationships

<div class="grid grid-cols-3 gap-6 mt-6 text-sm text-center">

<div v-click class="border border-blue-400 rounded p-4">
  <div class="font-bold text-blue-400 mb-2">One-to-One</div>
  <div class="mb-3 opacity-70">Each row in A relates to exactly one row in B</div>

```mermaid {scale: 0.55}
erDiagram
  users ||--|| profiles : "has one"
```

  <div class="mt-2 opacity-60 text-xs">user → profile, person → passport</div>
</div>

<div v-click class="border border-green-400 rounded p-4">
  <div class="font-bold text-green-400 mb-2">One-to-Many</div>
  <div class="mb-3 opacity-70">One row in A relates to many rows in B</div>

```mermaid {scale: 0.55}
erDiagram
  users ||--o{ posts : "has many"
```

  <div class="mt-2 opacity-60 text-xs">user → posts, category → products</div>
</div>

<div v-click class="border border-purple-400 rounded p-4">
  <div class="font-bold text-purple-400 mb-2">Many-to-Many</div>
  <div class="mb-3 opacity-70">Many rows in A relate to many rows in B</div>

```mermaid {scale: 0.55}
erDiagram
  posts }o--o{ tags : "has many"
```

  <div class="mt-2 opacity-60 text-xs">posts → tags, students → courses</div>
</div>

</div>

<div v-click class="mt-6 border-l-4 border-yellow-400 pl-3 text-sm">
One-to-many is by far the most common. We'll look at all three with real examples.
</div>

---

# INNER JOIN

An **INNER JOIN** returns only rows that have a match in **both** tables.

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

```sql
SELECT users.name, posts.title
FROM   users
INNER JOIN posts ON posts.user_id = users.id;
```

**Result:**

| name | title |
|---|---|
| Alice | Hello World |
| Alice | My second post |
| Bob | Draft post |
| Carol | Carol's post |

</div>
<div v-click>

**What happened:**
- Alice has 2 posts → appears twice
- Bob has 1 post → appears once
- Carol has 1 post → appears once
- Every row has a match on both sides

<div class="mt-4 border-l-4 border-blue-400 pl-3">
If a user had <strong>no posts at all</strong>, they would be <strong>excluded entirely</strong> from the result.
</div>

<div class="mt-4 border-l-4 border-yellow-400 pl-3">
<code>JOIN</code> without a prefix defaults to <code>INNER JOIN</code> in MySQL.
</div>

</div>
</div>

---

# LEFT JOIN

A **LEFT JOIN** returns all rows from the left table, filling in `NULL` when there's no match on the right.

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

Let's add a user with no posts to see the difference:

```sql
INSERT INTO users (name, email, created_at)
VALUES ('Dave', 'dave@example.com', '2024-04-01');

SELECT users.name, posts.title
FROM   users
LEFT JOIN posts ON posts.user_id = users.id;
```

**Result:**

| name | title |
|---|---|
| Alice | Hello World |
| Alice | My second post |
| Bob | Draft post |
| Carol | Carol's post |
| Dave | **NULL** |

</div>
<div v-click>

**What happened:**
- Alice, Bob, Carol → same as INNER JOIN
- Dave has no posts → still appears, with `NULL` for title

<div class="mt-4 border-l-4 border-blue-400 pl-3">

**Common use:** find records with no match:

```sql
SELECT users.name
FROM   users
LEFT JOIN posts ON posts.user_id = users.id
WHERE  posts.id IS NULL;
```

Result: `Dave` — the only user with no posts.

</div>

<div class="mt-4 border-l-4 border-yellow-400 pl-3">
<strong>INNER</strong> = only matches.<br>
<strong>LEFT</strong> = all left rows + matches (NULLs where no match).
</div>

</div>
</div>

---

# Aggregate Functions & GROUP BY

**Aggregate functions** collapse multiple rows into a single value. `GROUP BY` controls what gets grouped.

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

**Common aggregates:**

| Function | What it does |
|---|---|
| `COUNT(*)` | Number of rows |
| `SUM(col)` | Total of numeric column |
| `AVG(col)` | Average value |
| `MIN` / `MAX` | Smallest / largest value |

```sql
SELECT COUNT(*) AS total FROM posts;  -- 4
SELECT MAX(created_at) FROM users;    -- 2024-03-01
```

</div>
<div v-click>

**GROUP BY — aggregate per group:**

```sql
SELECT user_id, COUNT(*) AS post_count
FROM   posts
GROUP BY user_id;
```

| user_id | post_count |
|---|---|
| 1 | 2 |
| 2 | 1 |
| 3 | 1 |

<div class="mt-3 border-l-4 border-blue-400 pl-3">
Think of <code>GROUP BY</code> like JS <code>reduce()</code> — group rows by a key, apply an aggregate to each group.
</div>

</div>
</div>

---

# JOIN — Interactive Exercise

<div class="text-sm mb-4">Using <code>users</code> and <code>posts</code>, write a query for each question:</div>

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

<v-clicks>

**1. Get all posts with the author's name**

```sql
SELECT posts.title, users.name AS author
FROM posts
JOIN users ON posts.user_id = users.id;
```

**2. Get all users and their post count (including users with 0 posts)**

```sql
SELECT users.name, COUNT(posts.id) AS post_count
FROM users
LEFT JOIN posts ON posts.user_id = users.id
GROUP BY users.id, users.name;
```

</v-clicks>

</div>
<div>

<v-clicks>

**3. Get published posts with author name, newest first**

```sql
SELECT users.name AS author,
       posts.title,
       posts.published
FROM posts
JOIN users ON posts.user_id = users.id
WHERE posts.published = 1
ORDER BY posts.id DESC;
```

**4. Find users who have no posts**

```sql
SELECT users.name
FROM users
LEFT JOIN posts ON posts.user_id = users.id
WHERE posts.id IS NULL;
```

</v-clicks>

</div>
</div>

---

# Many-to-Many — Junction Tables

Many-to-many relationships need a **junction table** (also called a bridge or pivot table) in between.

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="text-sm">

```sql
CREATE TABLE tags (
  id   INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

-- Junction table
CREATE TABLE post_tags (
  post_id INT,
  tag_id  INT,
  PRIMARY KEY (post_id, tag_id),
  FOREIGN KEY (post_id) REFERENCES posts(id),
  FOREIGN KEY (tag_id)  REFERENCES tags(id)
);
```

</div>
<div>

```mermaid {scale: 0.65}
erDiagram
  posts {
    int id PK
    string title
  }
  post_tags {
    int post_id FK
    int tag_id FK
  }
  tags {
    int id PK
    string name
  }
  posts ||--o{ post_tags : ""
  tags  ||--o{ post_tags : ""
```

</div>
</div>

<div v-click class="mt-2 text-sm border-l-4 border-blue-400 pl-3">
To query: JOIN through the junction table — <code>posts → post_tags → tags</code>
</div>

---

# Many-to-Many — Querying Through the Junction

```sql
-- Get all tags for post id=1
SELECT tags.name
FROM   tags
JOIN   post_tags ON post_tags.tag_id  = tags.id
JOIN   posts     ON post_tags.post_id = posts.id
WHERE  posts.id = 1;
```

<div v-click class="mt-4 text-sm">

```sql
-- Get all posts for a given tag
SELECT posts.title
FROM   posts
JOIN   post_tags ON post_tags.post_id = posts.id
JOIN   tags      ON post_tags.tag_id  = tags.id
WHERE  tags.name = 'javascript';
```

</div>

<div v-click class="mt-4 text-sm border-l-4 border-yellow-400 pl-3">
Each extra JOIN is just another "hop" along a relationship. Read it left to right: start at one table, hop through the junction, land at the other.
</div>

---
layout: center
class: text-center
---

# Lesson 2 — Recap

<div class="grid grid-cols-2 gap-6 mt-8 text-left text-sm">

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">SQL & CRUD</div>
  SELECT · INSERT · UPDATE · DELETE — always use WHERE on UPDATE/DELETE
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Filtering & sorting</div>
  WHERE filters rows · ORDER BY sorts · LIMIT caps results
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">JOINs</div>
  INNER JOIN — matched rows only · LEFT JOIN — all left rows + matches
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Relationships</div>
  1:1 · 1:many (most common) · many:many via junction table
</div>

</div>

<div v-click class="mt-8 opacity-60 text-sm">
Next up: <strong>Lesson 3 — Indexes, Performance & Transactions</strong>
</div>

---
layout: section
---

# Lesson 3

## Indexes, Performance & Transactions

---

# How Does MySQL Find Your Data?

When you run a query without an index, MySQL does a **full table scan** — it checks every single row.

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

**Full table scan (no index):**

```sql
SELECT * FROM users WHERE email = 'carol@example.com';
```

```mermaid {scale: 0.6}
flowchart LR
  r1["Row 1 ❌"] --> r2["Row 2 ❌"] --> r3["Row 3 ✅"] --> r4["Row 4 ❌"] --> r5["Row 5 ❌"]
  style r3 fill:#22c55e,color:#fff
```

<div class="mt-2 text-sm opacity-70">
Checks every row, one by one. <strong>O(n)</strong> — 1M rows = 1M comparisons.
</div>

</div>
<div v-click>

**With an index:**

```mermaid {scale: 0.6}
flowchart TD
  A["M"] -->|"< M"| B["D"]
  A -->|">= M"| C["R"]
  B -->|"< D"| D["Alice\nBob"]
  B -->|">= D"| E["Carol\nDave"]
  C -->|"< R"| F["Eve\nMark"]
  C -->|">= R"| G["Sam\nZoe"]
  style E fill:#22c55e,color:#fff
```

<div class="mt-2 text-sm opacity-70">
Jumps straight to the right bucket. <strong>O(log n)</strong> — 1M rows ≈ 20 comparisons.
</div>

</div>
</div>

---

# What Is an Index?

An index is a **separate data structure** that MySQL maintains alongside your table to speed up lookups.

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

**Analogy: a book index**

- The table data = the book's pages
- An index = the alphabetical index at the back
- Instead of reading every page to find "ACID", you look it up in the index → jump to page 42

<div v-click class="mt-4">

**Creating an index in MySQL:**

```sql
-- Single column index
CREATE INDEX idx_users_email
ON users (email);

-- Composite index (multi-column)
CREATE INDEX idx_posts_user_published
ON posts (user_id, published);
```

</div>

</div>
<div v-click>

**MySQL uses indexes automatically when you:**

- Filter with `WHERE`
- Sort with `ORDER BY`
- Join tables with `JOIN ... ON`
- Enforce `UNIQUE` constraints

<div class="mt-4 border-l-4 border-yellow-400 pl-3">

**Already indexed for free:**
- `PRIMARY KEY` — always indexed
- `UNIQUE` columns — auto-indexed
- `FOREIGN KEY` — auto-indexed in InnoDB

</div>

</div>
</div>

---

# B-Tree — How MySQL Indexes Work

MySQL's default index type is the **B-Tree** (balanced tree). It keeps data sorted and enables fast lookups.

<div class="mt-4">

```mermaid {scale: 0.7}
flowchart TD
  root["[10 | 20 | 30]"]
  root --> n1["[1 | 5 | 8]"]
  root --> n2["[12 | 15 | 18]"]
  root --> n3["[22 | 25 | 28]"]
  root --> n4["[32 | 35 | 40]"]
  style root fill:#3b82f6,color:#fff
  style n2 fill:#22c55e,color:#fff
```

</div>

<div class="grid grid-cols-3 gap-6 mt-4 text-sm">
<div v-click>

**Looking up id=15:**
1. Start at root: 10 < 15 < 20
2. Follow pointer to `[12, 15, 18]`
3. Found! **2 steps, not 10**

</div>
<div v-click>

**Range queries are fast too:**
```sql
WHERE id BETWEEN 12 AND 18
```
Find 12, then scan right — the data is already sorted.

</div>
<div v-click>

**Why "balanced":**
All leaf nodes are the same depth → every lookup takes the same number of steps. No worst case.

</div>
</div>

---

# Index Trade-offs

Indexes aren't free — they come with costs.

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

<div class="text-sm">

| | **Without Index** | **With Index** |
|---|---|---|
| `SELECT` speed | Slow (full scan) | Fast (B-tree lookup) |
| `INSERT` speed | Fast | Slower (must update index) |
| `UPDATE` speed | Fast | Slower (may rebalance tree) |
| `DELETE` speed | Fast | Slower (must update index) |
| Storage | Table only | Table + index data |

</div>

</div>
<div>

<div v-click class="border-l-4 border-green-400 pl-3 text-sm mb-4">

**Index when:**
- Columns in `WHERE` clauses you run often
- Columns used in `JOIN ON`
- Columns used in `ORDER BY`
- High-cardinality columns (many unique values)

</div>

<div v-click class="border-l-4 border-red-400 pl-3 text-sm">

**Don't index when:**
- Small tables (full scan is fast enough)
- Columns that rarely appear in queries
- Low-cardinality columns (e.g., boolean)
- Tables with heavy writes and few reads

</div>

</div>
</div>

---

# EXPLAIN — See How MySQL Runs Your Query

`EXPLAIN` shows you MySQL's **query execution plan** — whether it uses an index or does a full scan.

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

```sql
EXPLAIN SELECT * FROM users
WHERE email = 'alice@example.com';
```

**Without index:**
```
type: ALL         ← full table scan
rows: 3           ← scanned all 3 rows
key:  NULL        ← no index used
```

</div>
<div v-click>

```sql
CREATE INDEX idx_users_email ON users (email);

EXPLAIN SELECT * FROM users
WHERE email = 'alice@example.com';
```

**With index:**
```
type: ref         ← index lookup
rows: 1           ← only 1 row scanned
key:  idx_users_email ← index used!
```

</div>
</div>

<div v-click class="mt-4 border-l-4 border-yellow-400 pl-3 text-sm">
<strong>Pro tip:</strong> Always <code>EXPLAIN</code> slow queries before adding indexes. Sometimes the query itself needs rewriting, not more indexes.
</div>

---

# Index — Interactive Exercise

<div class="text-sm mb-4">Try these on db-fiddle. Run <code>EXPLAIN</code> before and after adding the index.</div>

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

<v-clicks>

**1. Check the plan without an index:**

```sql
EXPLAIN SELECT * FROM posts
WHERE user_id = 1 AND published = 1;
```

**2. Add a composite index:**

```sql
CREATE INDEX idx_posts_user_pub
ON posts (user_id, published);
```

</v-clicks>

</div>
<div>

<v-clicks>

**3. Check the plan again:**

```sql
EXPLAIN SELECT * FROM posts
WHERE user_id = 1 AND published = 1;
```

**4. Compare the `type` and `rows` values.**

With the sample data the difference is small, but on a table with 100K+ rows you'd see a dramatic improvement.

</v-clicks>

</div>
</div>

---
layout: section
---

# Transactions & ACID

---

# What Is a Transaction?

A **transaction** groups multiple SQL statements into a single unit of work — they **all succeed or all fail**.

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

**The classic example: bank transfer**

```sql
START TRANSACTION;

-- Withdraw $100 from Alice
UPDATE accounts
SET balance = balance - 100
WHERE user_id = 1;

-- Deposit $100 to Bob
UPDATE accounts
SET balance = balance + 100
WHERE user_id = 2;

COMMIT;
```

</div>
<div v-click>

**What if it crashes after the withdraw but before the deposit?**

Without a transaction: Alice loses $100, Bob gets nothing. Money vanishes.

With a transaction: MySQL **rolls back** both operations. No money is lost.

```sql
-- If anything goes wrong:
ROLLBACK;
-- Both statements are undone
```

<div class="mt-4 border-l-4 border-blue-400 pl-3 text-sm">
Think of it like <code>try/catch</code> — if any statement throws, the whole block is reverted.
</div>

</div>
</div>

---

# ACID Properties

Every MySQL transaction guarantees four properties:

<div class="grid grid-cols-2 gap-6 mt-4">

<div v-click class="border border-blue-400 rounded p-4 text-sm">
  <div class="font-bold text-blue-400 mb-2 text-base">Atomicity</div>
  All or nothing. If any statement fails, the entire transaction is rolled back. No partial updates.
  <div class="mt-2 opacity-70">Like an atomic operation — it either fully happens or doesn't happen at all.</div>
</div>

<div v-click class="border border-green-400 rounded p-4 text-sm">
  <div class="font-bold text-green-400 mb-2 text-base">Consistency</div>
  A transaction moves the DB from one valid state to another. All constraints, foreign keys, and rules are respected.
  <div class="mt-2 opacity-70">You can't end up with a post pointing to a user that doesn't exist.</div>
</div>

<div v-click class="border border-yellow-400 rounded p-4 text-sm">
  <div class="font-bold text-yellow-400 mb-2 text-base">Isolation</div>
  Concurrent transactions don't interfere with each other. Each sees a consistent snapshot of the data.
  <div class="mt-2 opacity-70">Two users buying the last item in stock — only one succeeds.</div>
</div>

<div v-click class="border border-purple-400 rounded p-4 text-sm">
  <div class="font-bold text-purple-400 mb-2 text-base">Durability</div>
  Once committed, the data is permanently saved — even if the server crashes immediately after.
  <div class="mt-2 opacity-70">Written to disk, not just memory. Power loss can't undo a committed transaction.</div>
</div>

</div>

---

# Transactions in Practice

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

**When you need transactions:**

- Transferring money between accounts
- Creating an order + reducing inventory
- Inserting a user + creating their profile
- Any operation that spans multiple tables

```sql
START TRANSACTION;

INSERT INTO orders (user_id, total)
VALUES (1, 59.99);

UPDATE products
SET    stock = stock - 1
WHERE  id = 42 AND stock > 0;

COMMIT;
```

</div>
<div v-click>

**MySQL defaults:**

- Every single statement is auto-committed
- `START TRANSACTION` turns off auto-commit until `COMMIT` or `ROLLBACK`

<div class="mt-4 border-l-4 border-yellow-400 pl-3">

**In practice**, your ORM or query library usually manages transactions for you:

```ts
await db.transaction(async (tx) => {
  await tx.insert(orders).values({ ... });
  await tx.update(products).set({ ... });
});
// auto-commits or rolls back on error
```

</div>

</div>
</div>

---
layout: center
class: text-center
---

# Lesson 3 — Recap

<div class="grid grid-cols-2 gap-6 mt-8 text-left text-sm">

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Full scan vs. index</div>
  Without an index: O(n) scan. With a B-tree index: O(log n) lookup.
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">B-Tree</div>
  Sorted, balanced tree. Fast for exact lookups, ranges, and ORDER BY.
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">Index trade-offs</div>
  Faster reads, slower writes, more storage. Use EXPLAIN to verify.
</div>

<div v-click class="border rounded p-4">
  <div class="font-bold mb-2">ACID transactions</div>
  Atomicity · Consistency · Isolation · Durability — all or nothing.
</div>

</div>

<div v-click class="mt-8 opacity-60 text-sm">
Next up: <strong>Lesson 4 — Database Design & ORMs</strong>
</div>

