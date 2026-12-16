---
name: postgresql
description: PostgreSQL rules that prevent real data bugs. Explicit foreign-key behavior, constraints, indexes backed by EXPLAIN ANALYZE, locking for read-then-write races, safe migrations, row-level security and parameterized queries. Use when the Architect or Backend engineer designs a schema, writes queries or migrations, or the Code reviewer or Security reviewer reviews database code.
---

# PostgreSQL

Based on postgresql.org docs.

## Queries

- **Parameterized queries only.** `pool.query('SELECT * FROM users WHERE id = $1', [id])`. Never build SQL by joining strings with user input.
- Select the columns you need. Don't send password hashes or internal fields to the client.

## Schema

- **Say what happens on delete.** Every foreign key gets an explicit `ON DELETE`. `CASCADE` when the child can't exist without the parent (order → line items). `RESTRICT` when deleting the parent should be blocked (a product that has been ordered). Leaving it off defaults to an error at delete time.
- **Put rules in the database too.** `NOT NULL`, `CHECK (balance_cents >= 0)`, `UNIQUE`. App checks can be bypassed by a script or a future caller; constraints can't.
- **Money in integer cents** (`INT`/`BIGINT`) or `NUMERIC`. Never floats.
- **`timestamptz`, not `timestamp`.**
- Normalize by default. Duplicate data only for a measured query cost.

## Indexes

- **Measure, don't guess.** `EXPLAIN ANALYZE` shows the real plan. A `Seq Scan` on a big table where you expected an index means it's missing, unused or stats are stale (`ANALYZE tablename;`).
- `EXPLAIN ANALYZE` on a write actually runs it. Wrap it: `BEGIN; EXPLAIN ANALYZE UPDATE ...; ROLLBACK;`
- **Index foreign-key columns.** Postgres doesn't do it for you, and unindexed FKs make cascades and joins slow.
- One composite index (`(customer_id, status)`) beats several single-column ones when queries filter on the same pair.
- Every index slows writes. Don't index columns nothing filters or joins on.

## Races and transactions

- Default isolation lets another transaction commit between your read and your write. Read a balance, compute, write it back, and a concurrent write gets lost.
- **Fix: lock what you read.**

```sql
BEGIN;
SELECT balance_cents FROM accounts WHERE id = $1 FOR UPDATE;
UPDATE accounts SET balance_cents = balance_cents - $2 WHERE id = $1;
COMMIT;
```

- Or make it one statement: `UPDATE ... SET stock = stock - 1 WHERE id = $1 AND stock > 0 RETURNING stock`.
- **Keep transactions short.** No network calls or waiting on users inside `BEGIN`. Open transactions hold locks.

## Migrations

- **Add first, tighten later.** Adding a `NOT NULL` column to a full table: add it nullable, backfill, then `SET NOT NULL` in a second migration.
- **Destructive changes (`DROP COLUMN`, type changes) need a rollback plan written before they run.**
- Know whether an `ALTER TABLE` is instant or rewrites the whole table under a lock before running it on real data.

## Row-level security (when the database enforces access)

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY orders_owner ON orders FOR ALL
  USING (customer_id = current_setting('app.current_user_id')::INT);
```

- Enabling RLS with no policies denies everything. That's the safe default.
- A policy must check **ownership**, not just "is logged in."

## Reviewing

- Any SQL built by string concatenation?
- Every FK has an explicit `ON DELETE`?
- Slow query claims backed by `EXPLAIN ANALYZE`?
- Read-then-write on shared data uses `FOR UPDATE` or a single atomic statement?
- Breaking migration split into add-then-tighten, with a rollback plan if destructive?
- Every RLS policy checks ownership?

Sources: postgresql.org ([Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html), [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html), [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html), [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)).
