---
name: subagent-driven-strict
description: Use when executing a written implementation plan (e.g. docs/plans/*.md) in the current session by dispatching one fresh implementer subagent per task, with a per-task audit and one final whole-branch review, especially when the plan has more than ~5 mostly independent tasks
model: opus
---

# Subagent-Driven Execution (Strict)

You are the controller. Per task: one fresh implementer subagent, then your audit (no reviewer: the reviewed plan already settled what to build); at the end, one whole-branch review, the only independent review of the code. You never write the code yourself; you prepare inputs, check outputs, and keep the ledger.

**Announce:** "I'm using the subagent-driven-strict skill to execute this plan."
**Precedence:** user > project `CLAUDE.md`/`AGENTS.md` > global `CLAUDE.md` > this skill > the plan.
**Model:** this main session plans, orchestrates, and audits, so it runs on Opus or a higher tier. On Sonnet or Haiku, stop before Step 0 and ask the user to switch the session's model (`/model` or the app's model picker); on a tier you cannot place relative to Opus, ask the user. Code is written only by implementer subagents.
**Use `executing-plans-strict` instead** when the plan has ≤ ~5 tasks or its tasks depend on each other so tightly that a fresh subagent would lack needed context.

## Step 0: Workspace

1. **Branch:** never implement on `main`/`master`. Create the branch the plan names (or `feature|fix|chore/<short-desc>`) from the latest `origin/<base>`. For isolation, use a worktree: `git worktree add ../<repo>-<branch> -b <branch> origin/<base>`, then work only inside it. The plan file must live on that branch: if it is untracked in the main checkout, copy it into the worktree at the same path and use only that copy from then on.
2. **Clean start:** the working tree is clean, or its changes belong to this plan.
3. **Baseline:** run the project's test suite (integration tests included) before Task 1. Failing baseline → report and ask; never build on red.
4. **Commits:** follow the plan's commit checkpoints (`planning-strict` `references/plan-core.md`, Commit checkpoint, writes them from the project policy); a project or global rule that forbids commits, or allows them only when asked, wins over `git commit` checkpoints unless the user says yes. Ask once, before Task 1, only when such a rule meets `git commit` checkpoints, or when the plan has no checkpoints and the project has no rule: "Commit per task on `<branch>`?".
   - **Commit mode** (`git commit` checkpoints, or a yes): implementers commit per task in the project's format.
   - **No-commit mode** (`Ready to commit` checkpoints, or a no): implementers do not commit. After a task passes your audit, you stage exactly the paths that passed check (c) (staging is the checkpoint, not a commit; see Close the task).
5. **Workspace dir:** `bash <this skill>/scripts/task-brief` creates `<repo>/.sdd/` (self-ignored) for briefs, reports, the whole-branch review package, and the ledger.

## Step 1: Load and Pre-flight

1. **Resume:** read `<repo>/.sdd/progress.md` if it exists. Tasks listed complete are done; never re-dispatch them. After any compaction, trust the ledger and `git log` over memory. A `QA <q>` line is stale when it has no `at` value, when `git diff --name-only <tree> "$(git write-tree)" -- ':(top)' ':(top,exclude)<plan path>'` lists any path, or when that command fails; a stale or missing QA result is re-run before the whole-branch review or the report.
2. Read the whole plan once. Copy its **Global Constraints** verbatim; every dispatch carries them.
3. **Staleness:** confirm every file, symbol, and command the plan names still exists as described.
4. **Conflicts:** tasks contradicting each other, the Global Constraints, or project rules; a plan-mandated defect (a test that asserts nothing, a boundary task without an integration test, duplicated logic). Run `bash <this skill>/scripts/task-brief --check <plan>`; a non-zero exit, or any line other than `ok: <n> tasks`, is a finding. **Plan review record:** the header's `**Plan review:**` line reads `Approved` or `user-decided: …`; a missing line or an open finding is a finding (offer to run the plan review per `planning-strict` `references/plan-core.md` Step 4.2, or ask the user): with no per-task review, an unreviewed plan would reach the whole-branch review unchecked.
5. Any finding from 3–4 → present all of them in one message, each beside the plan text, and wait. None → proceed without comment.

## Step 2: Per Task

1. **Record BASE** (`git rev-parse HEAD`) before dispatching. No-commit mode: also record `SNAP=$(git write-tree)` (the index tree, which holds every earlier task).
2. **Brief:** `bash <this skill>/scripts/task-brief <plan> <N>` prints the brief path. The report path is the same with `-report.md`.
3. **Dispatch the implementer** with `implementer-prompt.md`. Model: `sonnet` by default; `opus` only for multi-file integration, design judgment the brief does not settle, or any task touching security, money, concurrency, or persisted formats. Never omit the model or `subagent_type: implementer`.
4. **Handle the status** (send back = `SendMessage` to the same implementer with the full list of failures in its fix-round slot, or a new dispatch with the same brief if it cannot be reached; its new status goes through this step again. A task sent back 3 times without passing these checks → ask the user):

| Status | Action |
|---|---|
| DONE | Check the report has RED (or the behavior-preserving before-run, or for a `no executable behavior` task its named check, or for a test-only review fix the new test failing with the guarded code broken) and GREEN evidence, the commands, and (for a boundary task) integration-test results. Missing any → send back. Then check it yourself: (a) commit mode: `git status --porcelain` lists nothing but the plan file (your ticks) and `HEAD` moved past BASE, else uncommitted work would escape the whole-branch review → send back; (b) re-run the report's GREEN command(s), integration tests included (no GREEN command → re-run the named check); a result that differs from the report → send back with both outputs. Running tests is not writing code. (c) Paths: list the changed paths (commit mode: `git diff --name-only BASE..HEAD`; no-commit: `git diff --name-only $SNAP` plus `git ls-files --others --exclude-standard`). Every path, the plan file aside, is in the brief's Files list, or the report names it with a reason you accept; any other path (build output, logs, a `.env` written by tests) → send back to remove it, or ask the user if the task needs it. Then close the task (step 5). |
| DONE_WITH_CONCERNS | First run every DONE check (evidence, (a), (b), (c)); a failure → send back. Then: correctness or scope concerns → resolve before closing the task; a concern the plan does not settle is a plan gap → ask the user. Observations → note them in the ledger for the whole-branch review, then close the task. |
| NEEDS_CONTEXT | Supply the missing context; re-dispatch. |
| BLOCKED | Context problem → more context. Too hard → re-dispatch on `opus`. Too big → split. Plan wrong → ask the user. Never retry unchanged. |

5. **Close the task:** tick all the task's steps `- [x]` in the plan. No-commit mode: stage exactly the paths that passed check (c), deletions included, plus the plan file (`git add -- <paths>`); never `git add -A`. Commit mode: leave the ticks uncommitted (implementers never touch the plan file); they are committed with the branch at the end. Append to the ledger: `Task N: complete (<base7>..<head7> | staged), audited, notes: <list | none>`.

Run tasks one at a time, never two implementers in parallel. Do not stop between tasks to ask "continue?"; stop only for a question, a blocker, or a plan conflict.

**Compaction:** never stop just to suggest it; auto-compaction can land anywhere, so the ledger must always be enough to resume. Record in-flight state as it arises: `Task N: in progress, BASE <sha>, SNAP <tree | n/a>, send-back <k>, open: <audit failures>`, replaced by the step 5 line when the task closes; a Step 3 review fix gets `Review fix <r>: in progress, BASE <sha>, SNAP <tree | n/a>, send-back <k>, open: <findings>`, replaced by `Review fix <r>: done` when it passes its checks; a Step 3 QA fix gets `QA fix <f>: in progress, BASE <sha>, SNAP <tree | n/a>, send-back <k>, open: <FAILs>`, replaced by `QA fix <f>: done` when it passes its checks. When you stop anyway and the context is long, end the stop message with `Context: long — /compact keep <plan path, .sdd/progress.md>, or resume in a fresh session`. After any compaction, run the step 1 resume check before the next dispatch.

## Step 3: Finish

1. Plan file first, so the review covers the final branch: commit mode → commit it with its ticks now (`git add -- <plan>`, project format); no-commit mode → it is already staged. A later change to the plan (a Plan amendment, a deviation note) is committed or staged the same way before the re-review.
2. Run the final gate yourself (steps 1–3 of the `finishing-branch-strict` Gate, plus any stricter project or global rule): full diff, full test suite with integration tests, build/lint/typecheck, self-review. Integration tests that cannot run → Unverified; the plan is not done. Then the QA pass (every later step that changes code runs it again):
   - **Before:** run every Before and After command from the worktree root (`cd "$(git rev-parse --show-toplevel)"`), so every path is root-relative. In no-commit mode, every audited path and the plan file are staged. `git diff --name-only` and `git ls-files --others --exclude-standard -- ':/'` then print nothing; a path they still print is not this plan's: ask the user once whether it is theirs and unrelated, never stage it, and record it as `<path> <git hash-object <path>>` in the QA baseline. Any other answer (it is not theirs, or it is theirs but belongs to this work) → run no QA until they decide each such path: it belongs to this work (read its diff against the plan, commit it in commit mode or stage it in no-commit mode, then re-run step 2 from its start, since the verification ran without it), they discard it (they remove it, or approve your removing it; never remove it unasked), or they keep it as unrelated (record it as above). Record `git rev-parse HEAD` and `git write-tree` in the baseline too, all in the ledger line `QA baseline <q>: HEAD <sha>, tree <sha>, paths <list | none>`. Create the scratch path with `mktemp -d "${TMPDIR:-/tmp}/qa.XXXXXX"`. Last, once the baseline is written, `touch "<scratch path>.marker"` (a file beside the scratch path, not inside it).
   - **Dispatch** `subagent_type: qa`, `model: sonnet`, with: the ticket or request verbatim; the plan's Goal and Confirmed Requirements as acceptance criteria; the last task's end-to-end check; the worktree path; **How to start and reach the app:** `[commands and URL | CLI invocation | none: library, exercise it through [entry point]]` (the plan's Global Constraints, else the project's README or scripts); **Environment:** `local only`, or the shared environment and where the user approved it; **Scratch path**. If the `qa` agent type is missing, dispatch `general-purpose` on `sonnet` with the body of `~/.claude/agents/qa.md` in the prompt, plus the line `Never use Edit or NotebookEdit, and never spawn an agent` (the `disallowedTools` of `qa.md`, which only its frontmatter carries).
   - **After:** `git rev-parse HEAD` or `git write-tree` differs from the baseline → QA committed or staged something: report it to the user and stop. `find .sdd -type f -newer "<scratch path>.marker"` prints a file → QA changed the orchestrator state in `.sdd/` (git-ignored, so no git command shows it): report it to the user and stop; a failing `find` counts the same. Run both Before commands again: a path not in the baseline is a change by QA; restore it (`git restore --worktree -- <path>`, or delete a file QA created) and report it. A baseline path whose `git hash-object` changed, or that is gone → report it to the user; do not restore it (gone: `git hash-object <path>` exits 128). A `Processes:` line other than `Processes: all stopped` → stop each listed process by its pid (ask the user if you cannot) and report it. No `Processes:` line, or no report at all (QA died or timed out) → nothing names what is still running: ask the user to check for leftover processes, naming the app URL or port from the brief and the worktree path, before the next step. No report at all → it is not a QA result: write only the ledger line `QA <q>: no report` (it keeps the count across a compaction), remove its scratch path and marker, and dispatch QA again from Before as the next `<q>`; a second `no report` line in a row → ask the user instead of dispatching again: they supply what is missing (then run QA again) or approve going on, recorded in the ledger as `QA <q> at <tree>: not run — user-approved: <reason>`, with the `<q>` and `<tree>` of the last baseline, so the resume rule keeps the approval until the tree changes. Remove the scratch path once the result is recorded, keeping only files a FAIL cites until that FAIL is resolved; the marker goes once the `find` has run.
   - **Record:** save the full QA report verbatim to `.sdd/qa-<q>-report.md` (only now, after the After checks, so the `find` above sees only what QA wrote), then write the ledger line `QA <q> at <tree>: <PASS n / FAIL n / NOT RUNNABLE n>` (`<q>` counts QA runs; `<tree>` is the baseline's full `git write-tree` sha), then one line per FAIL (criterion, expected vs actual) and per NOT RUNNABLE (criterion, reason), before the next step.
   - **FAIL** (a build or startup failure included): fix before the whole-branch review. One QA fix dispatch carries every FAIL: an `implementer` with `implementer-prompt.md`'s fix-round slot, model as in Step 2.3. Before it, record BASE and, in no-commit mode, SNAP as in Step 2.1, in the ledger's `QA fix <f>` line (Compaction); its report file is `.sdd/qa-fix-<f>-report.md`. Handle its status as in Step 2.4, except that it closes no task; check (c)'s allowed paths are the paths the report names for a FAIL, each with a reason, plus their tests. Read the diff of each such path (commit mode `git diff BASE..HEAD -- <path>`, no-commit `git diff $SNAP -- <path>`): a hunk not tied to its failing criterion (unrelated code, config, dependencies, a weakened test) → send back. No-commit mode → stage exactly the paths that passed. Then re-run step 2 from its start (full verification, then the QA pass), since the fix's audit re-runs only its GREEN commands. A FAIL still failing after 2 QA fix dispatches → ask the user; record each decision in the ledger as `QA FAIL <criterion>: user-decided: <decision>`.
   - **NOT RUNNABLE:** every criterion NOT RUNNABLE (no end-to-end check ran) → ask the user before the review: they supply what is missing (run QA again) or approve going on, recorded in the ledger as `QA: not run — user-approved: <reason>`. Some NOT RUNNABLE → the report's Unverified, with QA's reason (global `CLAUDE.md` Testing).
   Go to step 3 only when the latest QA run has no FAIL, or the user decided each one.
3. Whole-branch review: `code-review-strict` (model `opus`), with the ticket or request verbatim plus the plan path as requirements (per `code-review-strict` Step 2) and the ledger's notes attached. It is the only independent review of this plan's code; never skip it.
4. Fix Critical/Important findings with one fix dispatch carrying the whole list. Before each fix dispatch (a split one included), record BASE and, in no-commit mode, SNAP as in Step 2.1, in the ledger's `Review fix <r>` line (Compaction); its report file is `.sdd/review-fix-<r>-report.md`. When it returns, handle its status as in Step 2.4, except that it closes no task (no ticks, no `Task N: complete` ledger line); check (c)'s allowed paths are the findings' files plus their tests. No-commit mode → stage exactly the paths that passed check (c), deletions included. Then re-run step 2 (its QA pass and QA fixes included) before the re-review per `code-review-strict`.
5. Report, then `finishing-branch-strict`:

```
Plan: <path>   Tasks: <done>/<total>
Verification: <command → result, unit and integration counts>
Review: <verdict, rounds; fixed / rejected / open>
QA: <PASS n / FAIL n / NOT RUNNABLE n — failing or unrunnable criteria named | not run — user-approved: <reason>>
Deviations: <plan said X, did Y, because Z | none>
Unverified: <gap and why | none>
Follow-ups: <Minor and out-of-scope items | none>
```

## Dispatch Rules

- **Plan amendments:** when the plan's text changes during execution (a user decision on a concern, a deviation, a BLOCKED plan or split), set its `**Plan review:**` line to `pending re-review: <sections>` and, before the next dispatch, run one plan-review round on those sections (`planning-strict/plan-document-reviewer-prompt.md`, `[PREVIOUS_ROUND]` = `none (amendment: <sections>)`); Critical/Important findings go to the user. Ticks and deviation notes are not amendments.
- A dispatch holds one task: where it fits (one line), the brief path, interfaces from earlier tasks, your resolution of any ambiguity, the Global Constraints, the rule-file paths, and the report path. No accumulated history from earlier tasks.
- Never tell a reviewer what not to flag or pre-rate a severity; let the finding come and decide it in triage.
- Never fix code yourself; a fix goes through a dispatch so it carries test evidence.
- Defects in the new code (a failing test, a review finding) are fixed through fix dispatches without asking. Ask only at the round limit, or when the fix needs something the plan does not define (a business rule, a design choice, scope beyond the plan). A bug in pre-existing code goes to `bugfix-strict`.
- Hand bulky artifacts over as files (brief, report, package); never paste them.
- Audit cost: verify from the diff, the re-run commands, and the report; open other code only to settle a specific doubt. A send-back re-checks the failed checks plus what the fix touched, not unchanged files.

## Red Flags

| Thought | Reality |
|---|---|
| "Reviewer model doesn't matter for a small diff" | Reviewers are `opus`, named explicitly. |
| "This fix is one line, I'll just make it" | The controller never writes code; dispatch it. |
| "The session is on Sonnet, close enough" | Orchestration and audit need Opus or higher; ask the user to switch. |
| "Unit tests pass; the DB part is mocked anyway" | A boundary task without a passing integration test is not done. |
| "Implementer self-review is enough" | Self-review and your audit never replace the whole-branch review. |
| "This task looks risky; I'll dispatch a task reviewer" | There are no per-task reviews. A risk the plan did not settle is a plan gap: stop and ask the user. |
| "The finding is plan-mandated, skip it" | Plan conflicts go to the user. |
| "Compaction happened, I'll redo Task 1" | Read the ledger and `git log` first. |
| "The report says GREEN, no need to run it" | Re-run the GREEN commands; reports are claims. |
| "`git add -A` is quicker" | Stage only the paths that passed check (c); stray files may be secrets. |
