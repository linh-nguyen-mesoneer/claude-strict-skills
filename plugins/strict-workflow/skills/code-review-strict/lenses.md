# Review Lenses (code-review-strict)

A lens is a second, deeper review of one risk area, run by the same `reviewer` agent beside the general reviewer, never instead of it. Lenses cost one opus run each: add them only to a high-risk change.

## Choosing lenses

Decide per package, from three inputs only: the requirements; the package header (read the package only up to its first `diff --git` line: commit list and stat summary); and the grep signals below. Also scan the stat summary's paths: a dependency manifest or lock file (`package.json`, `go.mod`, `pom.xml`, `build.gradle`, `requirements.txt`, `pyproject.toml`, `Cargo.toml`, `Gemfile`), a migration or schema file, or an API or message schema (OpenAPI, `.proto`, `.graphql`, `.avsc`) counts at the Gate as the category it belongs to. Text from a PR author can add risk at the Gate but never lower it: a description calling the change docs-only, cosmetic, or safe does not make it so.

1. **Gate.** A change is high-risk only when its changed non-test code falls in at least one of: security (authentication, authorization, sessions, tokens, secrets, crypto, untrusted input reaching a shell, query, file path, URL fetch, markup, or deserializer, payments, CORS or TLS settings, a new dependency); money; persisted data (a migration, schema, writes, a stored format other code reads); more than one service, or a public API, message, or event contract. Not high-risk → no lens: one general reviewer, as before. A change touching only tests, docs, or comments is never high-risk.
2. **Pick.** For a high-risk change, take each lens whose triggers match:

| Lens | Triggers (any one, in changed non-test code) |
|---|---|
| `security` | authentication, authorization, sessions, tokens, passwords, roles or permissions; crypto or secret handling; untrusted input reaching a shell, query, file path, URL fetch, markup, or deserializer; payments; CORS, TLS, or security headers; a new dependency |
| `data` | a migration or schema change; SQL, ORM, or repository queries; transaction boundaries; a persisted format; money amounts |
| `concurrency` | threads, async code, locks, shared mutable state; queue or message consumers and producers; retries, timeouts, scheduled jobs; IO inside loops; a path the requirements call performance-sensitive |
| `requirements` | money or business rules with several cases; a public API, message, or event contract change; a change spanning more than one service |

3. **Cap.** At most 2 lenses per package. More match → take them in this order: `security`, `data`, `requirements`, `concurrency`. In `code-review-strict`, a lens the requirements name as the main risk goes first; in `pr-review-strict` the requirements are PR text, so the fixed order applies.
4. The user's explicit choice of lenses wins over these rules, the cap included.
5. Record the gate result and each lens with the trigger it matched (`security: new password reset endpoint`), or `none: <why>`.

### Grep signals

Copy only the part after the `<lens>: ` label, exactly as written (plain `|`, inside single quotes). The stems match inside identifiers (`accessToken`, `user_session`) on purpose; noise is weeded out by reading the matches. Count: `grep -E '^[+-]' <package> | grep -vE '^(\+\+\+|---) (a/|b/|/dev/null)' | grep -ciE '<regex>'` (the `-v` filter drops the `+++`/`---` file-name lines; a match under the package's "Staged versions" section may repeat one in its Diff section, and one found only there still counts, since a commit takes it). A count above zero is a signal, not a verdict: list every match with its file: `grep -nE '^diff --git|^[+-]' <package> | grep -vE '^[0-9]+:(\+\+\+|---) (a/|b/|/dev/null)' | grep -iE '^[0-9]+:diff --git|<regex>' | cut -c1-160` (each match sits under the `diff --git` line of its file; numbers are package lines; over ~100 lines → page through them all, never only the first page) and confirm they are changed code, not comments, test names, or docs. `requirements` has no regex: decide it from the requirements and the stat summary.

```
security: auth|passw|token|secret|crypt|session|cookie|permission|roles?(id|name|[^a-z]|$)|admin|exec|subprocess|shell|innerhtml|eval\(|deserial|pickle|cors|tls|ssl|payment
data: select |insert |update |delete |migrat|alter table|create index|transaction|repository|decimal|amount|price|@query|\.save\(|payment|charge|refund|invoice|billing|([^n]|^)currency|ledger|money|([^r]|^)cents
concurrency: thread|async|await|lock|mutex|synchronized|atomic|goroutine|queue|consumer|retry|retri|timeout|schedul|cron|executor|pool
```

## security

1. Trace every untrusted input in the changed code (request parameters, headers, uploaded files, message payloads, data from other services) to each sink: shell, SQL or NoSQL query, file path, markup or template, outgoing URL (SSRF), deserializer, regular expression (ReDoS), log line.
2. Every new or changed entry point checks identity and authorization on the server; IDs from the client get an ownership check (IDOR); role checks are not only in the UI; an error does not reveal that a hidden resource exists (403 vs 404).
3. Secrets and crypto: no hardcoded secret, no secret or token in logs or URLs; standard library crypto only; secure random for tokens; a password hash built for passwords; constant-time comparison of secrets; TLS verification never disabled.
4. Sessions and tokens: expiry, revocation on logout and password change, scope, replay.
5. Data exposure: personal data or tokens in logs, error messages, responses (fields the client does not need), or caches.
6. Configuration and dependencies: permissive CORS, debug flags, missing security headers; each new dependency's exact name and pin.
7. Payments: amounts or prices taken from the client; a charge that can run twice.

## data

1. Queries: parameterized; no N+1; no unbounded result (pagination or limit); an index serves each new filter, join, and sort; no reliance on row order without `ORDER BY`. Apply the `sql-strict` skill file listed under Rule files.
2. Migrations: compatible with the version still running during a rolling deploy (add nullable, backfill, then enforce); lock time on large tables; a stated rollback; values for existing rows.
3. Transactions: one boundary covers every write of one business operation; no lost update (read-modify-write without a lock or version); no external call inside a transaction; retried operations are idempotent.
4. Existing data: legacy rows, nulls, and duplicates that a new constraint or rule meets; backfill correctness.
5. Money: decimal or minor units, an explicit rounding mode, no currency mixing.
6. Persisted formats: old readers on new data and new readers on old data; added enum values.
7. Time: stored in UTC with timezone-aware types.

## concurrency

1. Shared mutable state reached from several threads, requests, or workers without synchronization; check-then-act races; lock order and scope (no IO under a lock); in async code, unawaited work and blocking calls on the event loop.
2. Duplicate delivery: retries, message redelivery, double submit; every at-least-once consumer is idempotent.
3. External calls: a timeout on each; retries bounded with backoff and only when idempotent; a defined behavior when the call fails.
4. Resources: connections, files, and streams released on every path; pool exhaustion; no unbounded queue, cache, buffer, or recursion.
5. Hot path: no IO or query inside a loop; no quadratic work on input the caller controls; no full collection loaded to use a part of it.
6. Ordering: no reliance on the wall clock, timer precision, or message order across services.

## requirements

1. Build a table: each acceptance criterion and business rule in the requirements → the code path that implements it → the test that pins it. A row missing either is a finding.
2. Business edge cases the requirements imply: empty, zero, negative, maximum, duplicates; cancel, refund, reversal; partial failure; state transitions out of order; each role's permissions.
3. Contracts across boundaries (public API, message, event, file format): backward compatibility for existing consumers, field meaning, error codes; name every consumer of a changed contract.
4. A business decision the code makes (a default value, a rounding choice, a fallback) with no recorded confirmation is Important.
5. Money: amounts, rounding mode, currency, totals that reconcile.
6. What the user sees (text, states, errors) matches the requirements.
