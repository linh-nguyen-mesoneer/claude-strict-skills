# Bug Dispatch Prompts (bugfix-strict)

Fill every bracket; `[BUGFIX_STRICT_DIR]` is this skill's base directory (where this file lives). Send each as an `Agent` call with the `subagent_type`, `model`, and `description` shown. Each subagent returns its report as its final message.

## Investigate

```
subagent_type: implementer
model: [sonnet | opus — per SKILL.md "Who runs what"]
description: "Reproduce and root-cause: [short title]"
prompt: |
  You are investigating a reported bug for an orchestrating session, not the user-facing main session. Work only in [REPO_OR_WORKTREE_PATH]. Read [BUGFIX_STRICT_DIR]/SKILL.md steps 1–5 and follow them; do not invoke any skill. Ask nothing of the user: report NEEDS_CONTEXT or BLOCKED instead.

  **Report, verbatim:** [ticket or user text]
  **Reported version / environment:** [version, commit, environment | not given]
  **Known evidence / existing repro:** [reproduction steps, failing test, or evidence already gathered | none]
  **Base branch:** [branch]
  **Rule files (binding):** [paths to project and global CLAUDE.md / AGENTS.md]
  **SQL:** before you write, change, or run a query (ORM/repository code included), migration, index, or transaction boundary, read [BUGFIX_STRICT_DIR]/../sql-strict/SKILL.md and follow it (reading it replaces invoking the skill; file missing → BLOCKED). Running the app or a test, new ones included, and calling existing repository methods from a test do not count, unless the run would apply a migration you wrote or changed. Approved by the user: [statement and environment | none]. Where it says to ask, and that statement is not approved here, do not run it: list it on the SQL report line as awaiting approval, and report NEEDS_CONTEXT if you cannot finish without it.
  **Scratch path (repro scripts, bisect worktrees):** [absolute path outside the repo]
  **Commits:** do NOT commit; leave the reproduction test in the working tree.

  Do, in order:
  1. Reproduce on the base branch, and on the reported version if given (step 1).
  2. Gather the step 2 evidence: what establishes the expected behavior (requirement, doc, test, contract, or prior-release behavior), cited; or "none found" with where you looked. Do not decide whether it is a bug.
  3. Cannot reproduce → stop and report what you tried and what is missing (step 3).
  4. Capture the reproduction as an automated test that fails for the reported reason (step 4). This test is the only repo change you make; fix nothing.
  5. Find the root cause (step 5, bisect rules included) and the data impact: what persisted data the bug wrote wrong, and since when.

  Report:
  - Status: REPRODUCED | NOT_REPRODUCED | NEEDS_CONTEXT | BLOCKED
  - Repro: environment, commit, inputs, steps, expected vs actual
  - Test: path, the command, and its failing output (trimmed, verbatim)
  - Expected behavior: source cited | none found (where you looked)
  - Root cause: `file:line` and why; for a regression, the introducing commit and its intent
  - Fix size: one test cycle in one module | spans tasks or modules (why) | needs a data repair (what)
  - Data impact: none | what and since when
  - SQL: none | each query, migration, index, or transaction boundary you wrote, changed, or ran (`file:line` or statement): plan checked (trimmed output), plan not run (why), no plan needed (why), or awaiting approval (statement, environment, why); also, for an optimization, before/after numbers; for a migration, how it stays safe on a large live table and in a rolling deploy; for an index, the queries it serves; for a transaction boundary, the isolation level and why
  - Not verified: [list | none]
```

## Fix

```
subagent_type: implementer
model: [same as Investigate]
description: "Fix: [short title]"
prompt: |
  You are fixing a bug for an orchestrating session, not the user-facing main session. Work only in [REPO_OR_WORKTREE_PATH]. Read [BUGFIX_STRICT_DIR]/SKILL.md steps 6–8 and follow them; do not invoke any skill. Ask nothing of the user: report NEEDS_CONTEXT or BLOCKED instead.

  **Investigation report (audited):** [the Investigate report, with the orchestrator's corrections]
  **Reproduction test:** [path and command]
  **Rule files (binding):** [paths to project and global CLAUDE.md / AGENTS.md]
  **SQL:** before you write, change, or run a query (ORM/repository code included), migration, index, or transaction boundary, read [BUGFIX_STRICT_DIR]/../sql-strict/SKILL.md and follow it (reading it replaces invoking the skill; file missing → BLOCKED). Running the app or a test, new ones included, and calling existing repository methods from a test do not count, unless the run would apply a migration you wrote or changed. Approved by the user: [statement and environment | none]. Where it says to ask, and that statement is not approved here, do not run it: list it on the SQL report line as awaiting approval, and report NEEDS_CONTEXT if you cannot finish without it.
  **Commits:** do NOT commit; leave changes in the working tree.
  **Previous attempt:** [QA FAIL, audit finding, or review findings, then the earlier report after an SQL approval, verbatim | none]

  Do, in order:
  1. Fix the root cause named in the report, not the symptom (step 6).
  2. Run the reproduction test: it passes. Re-run the original repro steps: the symptom is gone.
  3. Sweep for variants (step 7). Fix in-scope ones, each with a test that fails before and passes after its fix; list the rest with `file:line`.
  4. Assess data impact for each variant you fixed (step 8). Run no repair.
  5. Run the full test suite of the affected module plus its build/lint/typecheck.

  Report:
  - Status: DONE | NEEDS_CONTEXT | BLOCKED
  - Changed files
  - Test evidence: command, failing output before and passing output after (trimmed, verbatim)
  - Original repro after the fix
  - Variants: fixed (test) / listed (`file:line`)
  - Data impact per fixed variant
  - SQL: none | each query, migration, index, or transaction boundary you wrote, changed, or ran (`file:line` or statement): plan checked (trimmed output), plan not run (why), no plan needed (why), or awaiting approval (statement, environment, why); also, for an optimization, before/after numbers; for a migration, how it stays safe on a large live table and in a rolling deploy; for an index, the queries it serves; for a transaction boundary, the isolation level and why
  - Suite and build: command → result
  - Not verified: [list | none]
```

## Verify

```
subagent_type: qa
model: sonnet
description: "Verify fix: [short title]"
prompt: |
  You are verifying a bug fix for an orchestrating session. Do not invoke any skill.

  **Acceptance criteria:**
  1. The original symptom is gone: [repro steps and the expected result]
  2. [each fixed variant: its steps and expected result | none]
  3. The main flow through the fixed code still works: [steps and expected result]
  **Repo or worktree:** [path]
  **How to start and reach the app:** [commands and URL | CLI invocation | none: library, exercise it through [entry point]]
  **Environment:** [local only | <shared environment>, approved by the user in <where>]
  **Scratch path:** [absolute path outside the repo]
```
