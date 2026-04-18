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

# JOINs — Combining Tables

A **JOIN** merges rows from two tables based on a matching column.

<div class="mt-4 text-sm">

```sql
-- Get each post with its author's name
SELECT posts.title, users.name AS author
FROM   posts
JOIN   users ON posts.user_id = users.id;
```

</div>

<div class="mt-4">

```mermaid {scale: 0.65}
flowchart LR
  subgraph posts
    p1["id=1 | Hello World | user_id=1"]
    p2["id=2 | My second post | user_id=1"]
    p3["id=4 | Carol's post | user_id=3"]
  end
  subgraph users
    u1["id=1 | Alice"]
    u3["id=3 | Carol"]
  end
  p1 -- "user_id = id" --> u1
  p2 -- "user_id = id" --> u1
  p3 -- "user_id = id" --> u3
```

</div>

<div v-click class="mt-4 text-sm border-l-4 border-blue-400 pl-3">
Result: each post row gains the matching user's <code>name</code> — no duplication in storage, combined on read.
</div>

---

# INNER JOIN vs LEFT JOIN

<div class="grid grid-cols-2 gap-8 mt-4 text-sm">
<div>

**INNER JOIN** — only rows with a match in both tables

```sql
SELECT users.name, posts.title
FROM   users
INNER JOIN posts ON posts.user_id = users.id;
```

<div class="mt-2 opacity-70">Result: Alice ×2, Carol ×1. Bob is excluded — he has no published posts that matched.</div>

<div class="mt-4">

```mermaid {scale: 0.5}
flowchart TD
  A(["users"]) --> C(["matched rows only"])
  B(["posts"]) --> C
  style C fill:#3b82f6,color:#fff
```

</div>
</div>

<div v-click>

**LEFT JOIN** — all rows from the left table, matched or not

```sql
SELECT users.name, posts.title
FROM   users
LEFT JOIN posts ON posts.user_id = users.id;
```

<div class="mt-2 opacity-70">Result: Alice ×2, Bob with NULL title, Carol ×1. Bob appears even without a post.</div>

<div class="mt-4">

```mermaid {scale: 0.5}
flowchart TD
  A(["users ← all rows"]) --> C(["left + matched"])
  B(["posts"]) --> C
  style A fill:#3b82f6,color:#fff
  style C fill:#3b82f6,color:#fff
```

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
