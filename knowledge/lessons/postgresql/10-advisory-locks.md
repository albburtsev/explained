---
slug: postgresql/advisory-locks
title: Advisory Locks
description: Learn how to keep two servers from running the same report at once and when to wait or skip a run.
tags:
  - postgresql
  - databases
  - concurrency
  - locking
---

An `advisory lock` lets several copies of an application agree on which one will run a job.

Two servers are set to run the same sales report every hour. The calculation takes several minutes. To avoid doing the work twice, both servers ask PostgreSQL for the same lock.

The first server gets the lock and runs the report. If the second server finds the lock taken, it skips this run.

The lock prevents the two runs from overlapping. If the second server starts after the first one finishes, it can get the lock too.

## When to use an advisory lock

PostgreSQL knows which session holds the lock. The application decides what the lock means. Even if someone starts the report manually, the code that runs it must request the same lock.

For rules about the data itself, PostgreSQL can often do more of the work:

- A `UNIQUE` constraint rejects a duplicate sale ID, even if a new application forgets to check it.
- A single `UPDATE` with `WHERE stock >= 3` can check the stock and subtract three items in one step. There is no gap between the check and the change.
- If you need to read a row before deciding how to change it, `SELECT ... FOR UPDATE` makes other sessions wait before they can update or delete that row.

While the report runs, the store still needs to record and correct sales. An advisory lock lets us coordinate the two servers without locking the sales rows.

## Lock lifetime and mode

First, decide when PostgreSQL should release the lock.

- A `transaction-level lock` lasts until the transaction ends. PostgreSQL releases it automatically on `COMMIT` or `ROLLBACK`.
- A `session-level lock` lasts until you release it or the database session ends. It can cover several transactions.

At either level, you can choose between two modes.

- In `exclusive mode`, only one session can hold the lock. Other sessions cannot get it in either mode.
- In `shared mode`, several sessions can hold the lock together. An exclusive request must wait until all of them release it.

For example, several jobs can read a report under shared locks (`pg_advisory_xact_lock_shared`). A job that replaces the report can request an exclusive lock. This works only if all the jobs request the lock before they start.

Only one server should calculate the total, so we choose exclusive mode. The calculation fits in one transaction. A transaction-level lock saves us from having to release it ourselves.

## How PostgreSQL identifies a job

The application gives the lock a numeric `key`. Here is a request with one `bigint` value:

```sql
SELECT pg_advisory_xact_lock(7001);
```

You can also use two `integer` values:

```sql
SELECT pg_advisory_xact_lock(21, 7001);
```

The keys `7001` and `(21, 7001)` identify different locks. Both servers must agree on which one to use. Each database has its own set of keys.

We’ll use the pair. In our application, `21` means “sales report” and `7001` is the store ID. Another server can run a report for store `7002` at the same time using `(21, 7002)`.

## What waits for the lock?

Open two Terminal windows on macOS and run `psql postgresql_course` in each. Call the sessions A and B. In A, create a small table of sales:

```sql
CREATE TABLE advisory_sales (
  sale_id integer PRIMARY KEY,
  store_id integer NOT NULL,
  amount integer NOT NULL
);

INSERT INTO advisory_sales (sale_id, store_id, amount)
VALUES (1, 7001, 100), (2, 7001, 50), (3, 7002, 80);
```

In A, start the report and leave the transaction open:

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7001);
```

The explicit `BEGIN` matters. With autocommit, PostgreSQL would release the lock as soon as the `SELECT` finished.

In B, read and change sales for the same store. Roll back the changes so we can use the original amounts later.

```sql
BEGIN;
SELECT * FROM advisory_sales WHERE store_id = 7001;
UPDATE advisory_sales SET amount = 120 WHERE sale_id = 1;
DELETE FROM advisory_sales WHERE sale_id = 2;
ROLLBACK;
```

The ordinary `SELECT`, `UPDATE` and `DELETE` all run immediately. PostgreSQL has no link between the key `(21, 7001)` and the rows with `store_id = 7001`. If A had locked those rows with `SELECT ... FOR UPDATE`, the `UPDATE` and `DELETE` would have to wait.

Now run this in B:

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7001);
```

B waits because `pg_advisory_xact_lock` requests the same exclusive lock that A holds. The `SELECT` cannot finish until the function gets the lock.

Finish the report in A:

```sql
SELECT sum(amount) FROM advisory_sales WHERE store_id = 7001;
COMMIT;
```

A returns `150` and releases the lock. B now gets the lock and can run the same report again. End the transaction in B with `ROLLBACK;`.

## How to skip a run

Waiting makes sense if both jobs must run in turn. For the hourly report, waiting would just repeat the work. `pg_try_advisory_xact_lock` takes the lock if it is free and returns immediately either way.

In A, take the lock again and leave the transaction open:

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7001);
```

In B, paste this whole block into `psql`:

```sql
BEGIN;
SELECT pg_try_advisory_xact_lock(21, 7001) AS acquired \gset

\if :acquired
    SELECT sum(amount) FROM advisory_sales WHERE store_id = 7001;
    COMMIT;
\else
    \echo 'Report is already running'
    ROLLBACK;
\endif
```

`\gset` runs the query and saves the result in the `psql` variable `acquired`. It takes the place of the semicolon here. `\if` checks that variable.

- While A holds the lock, the function returns `false`. B prints `Report is already running` and rolls back without calculating the total.
- Run `COMMIT;` in A and repeat the block in B. The function now returns `true`. B holds the lock, calculates `150` and releases the lock on `COMMIT`.

You can now run `DROP TABLE advisory_sales;` in A. The remaining examples need no tables.

## When a job spans several transactions

Suppose you calculate the report in batches and commit each batch separately. A transaction-level lock would disappear after the first batch. A session-level lock can cover the entire job.

In A, take the lock and roll back the transaction.

```sql
BEGIN;
SELECT pg_advisory_lock(21, 7001);
ROLLBACK;
```

In B, check whether the lock is free:

```sql
SELECT pg_try_advisory_xact_lock(21, 7001);
```

B gets `false`. By default, `psql` displays `false` as `f` and `true` as `t`. The rollback in A ended the transaction, but A still holds the session-level lock. Release it in A.

```sql
SELECT pg_advisory_unlock(21, 7001);
```

The result is `true`. If the same session takes the lock twice, it must release it twice. With a connection pool, keep the same connection for the whole job. Release the lock even if the job fails, before returning the connection to the pool.

## How a deadlock happens

Suppose both servers need to run a combined report for two stores. Follow these steps in order.

**1. A starts with store 7001.**

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7001);
```

**2. B starts with store 7002.**

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7002);
```

**3. A asks for the lock that B holds.** While the query waits, switch to B.

```sql
SELECT pg_advisory_xact_lock(21, 7002);
```

**4. B asks for the lock that A holds.**

```sql
SELECT pg_advisory_xact_lock(21, 7001);
```

Now A is waiting for B, and B is waiting for A. Neither can finish. This is a `deadlock`.

PostgreSQL detects the cycle and aborts one transaction. Either session can get the `deadlock detected` error. The other session gets the lock it was waiting for. Run `ROLLBACK;` in both windows to end the example.

To avoid this cycle, have both servers request the locks in the same order, starting with the smaller store ID:

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7001);
SELECT pg_advisory_xact_lock(21, 7002);
```

Run the block in A, then in B. B waits for `7001` before it has taken `7002`, so A can finish. Run `COMMIT;` in A, then `COMMIT;` in B. If a deadlock occurs in an application, roll back and retry the entire transaction.

## Who holds the lock and who is waiting?

In `pg_locks`, `objsubid = 2` selects two-part keys. For our reports, `classid` is the job type (`21`) and `objid` is the store ID. Run this query in the window where the prompt is available.

```sql
SELECT pid, objid AS store_id, mode, granted
FROM pg_locks
WHERE locktype = 'advisory'
  AND database = (SELECT oid FROM pg_database WHERE datname = current_database())
  AND objsubid = 2
  AND classid = 21
ORDER BY store_id, granted DESC, pid;
```

For each store, `granted = true` means the process holds the lock. With `granted = false`, the process is waiting. A failed `pg_try_advisory_xact_lock` call leaves no waiting request in `pg_locks`.

## Official resources

- [Advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)
- [Advisory lock functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)
- [`psql` commands](https://www.postgresql.org/docs/current/app-psql.html)
- [`pg_locks`](https://www.postgresql.org/docs/current/view-pg-locks.html)

## Practice

Use the same two `psql` windows. In A, take the lock for store `7001` and leave the transaction open:

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7001);
```

In B, try both stores without waiting:

```sql
BEGIN;
SELECT pg_try_advisory_xact_lock(21, 7001) AS first_store;
SELECT pg_try_advisory_xact_lock(21, 7002) AS second_store;
ROLLBACK;
```

Expect `false` for `7001` and `true` for `7002`. The rollback releases B's lock on `7002`.

Now ask B to wait for `7001`:

```sql
BEGIN;
SELECT pg_advisory_xact_lock(21, 7001);
```

1. In A, run the `pg_locks` query above. Find two rows for `7001`. Which process is waiting?
2. Run `COMMIT;` in A. Once B gets the lock, run the same query in A again. Only B should still hold the lock.
3. Run `ROLLBACK;` in B and check that both rows are gone.
4. Repeat the deadlock example with the stores in opposite orders, then in the same order. Explain why the second run makes one session wait without causing a deadlock.
