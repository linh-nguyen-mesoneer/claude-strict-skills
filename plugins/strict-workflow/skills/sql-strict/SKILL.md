---
name: sql-strict
description: Use before writing, changing, or reviewing any SQL query, ORM/repository query (JPA @Query, Spring Data method, jOOQ, query builder), database migration, index, or transaction boundary, including SQL embedded in application code
---

# SQL (Strict)

**Precedence:** user > project `CLAUDE.md`/`AGENTS.md` > global `CLAUDE.md` > this skill.

- Never write SQL that merely produces the right output. Every query must also be correct under concurrency, efficient at production data volume, and use indexes as intended.
- Before writing a query, understand the schema: table sizes, existing indexes, constraints, column types, and data distribution/cardinality.
- Analyze every non-trivial query with the engine's plan tool (e.g. `EXPLAIN (ANALYZE, BUFFERS)` in PostgreSQL, `EXPLAIN ANALYZE` in MySQL), on realistic data volume, and check: seq/full scans on large tables, row-estimate mismatches, sort/hash spills, nested loops over large sets.
- `EXPLAIN ANALYZE` executes the statement. In PostgreSQL always run it as `BEGIN; SET LOCAL statement_timeout = '<limit>'; EXPLAIN (ANALYZE, BUFFERS) …; ROLLBACK;`: the rollback undoes transactional database changes only (not sequence increments or effects outside the database), and `SET LOCAL` has no effect outside a transaction. In MySQL, `EXPLAIN ANALYZE` also executes UPDATE/DELETE and autocommit would keep the change: wrap DML on transactional tables in `START TRANSACTION; … ROLLBACK;`; `max_execution_time` caps SELECTs only, so DML runs uncapped. Anything that cannot be rolled back (DDL, non-transactional tables, effects outside the database) gets plain `EXPLAIN` only. Run it only on a local or disposable database; on a shared environment use plain `EXPLAIN` and ask before anything more.
- Measure before and after any optimization (execution time, rows/buffers read) and report the numbers; never claim a speedup without measurement.
- Index design: justify each new index by the queries it serves; choose composite column order by equality-then-range and selectivity; consider covering/partial indexes; avoid redundant or duplicate indexes and weigh the write/storage cost.
- Keep queries sargable: no functions or implicit type casts on indexed columns in WHERE/JOIN, no leading-wildcard `LIKE`, matching types on join keys.
- Avoid `SELECT *`, N+1 queries, unbounded result sets, and `OFFSET` pagination on large tables (prefer keyset pagination). Batch writes; set-based operations over row-by-row loops.
- Parameterize every value, including in ORM code (`createQuery`, native queries, query builders, SpEL); never concatenate. Identifiers and `ORDER BY` columns cannot be bound: map them from an allow-list. Escape `%` and `_` in user input bound into `LIKE`.
- Transactions: name the isolation level and why. Prevent lost updates with `SELECT … FOR UPDATE`, a version column, or a single atomic `UPDATE … WHERE`; retry serialization failures and deadlocks a bounded number of times, only when the transaction is idempotent; no external calls (HTTP, broker) inside a transaction; keep them short.
- Migrations: must be safe on large live tables (e.g. `CREATE INDEX CONCURRENTLY`, no long table locks, backfill in batches), reversible where possible, and reviewed before running. Rolling-deploy safe: expand/contract (add nullable or defaulted, backfill, switch readers, then drop in a later release); set `lock_timeout` before DDL; `CREATE INDEX CONCURRENTLY` cannot run inside a transaction (disable the migration tool's transaction for it) and leaves an INVALID index on failure, which must be dropped; add constraints as `NOT VALID`, then `VALIDATE` separately. Ask before running any migration or data-changing statement on shared environments.

## Report

For each non-trivial query: the plan output checked (or why it could not be run), and before/after numbers for any optimization.
