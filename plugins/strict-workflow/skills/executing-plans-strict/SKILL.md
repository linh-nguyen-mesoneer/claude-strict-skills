---
name: executing-plans-strict
description: Use when executing a written implementation plan (e.g. docs/plans/*.md) that is small or tightly coupled, with this session orchestrating and auditing while one implementer sub-session per batch writes the code, progress tracked in the plan file, batch checkpoints for user review, and project rules (CLAUDE.md) taking precedence over the plan
model: opus
---

# Executing Plans (Strict)

## Overview

Verify the plan is still valid, hand each batch of tasks to one implementer sub-session, audit what comes back, track progress in the plan file so any session can resume, and report deviations instead of improvising.

**Announce at start:** "I'm using the executing-plans-strict skill to implement this plan."

**Precedence:** user > project `CLAUDE.md`/`AGENTS.md` > global `CLAUDE.md` > this skill > the plan. When the plan conflicts with a project rule (branch naming, verification commands, commit policy), the project rule wins; note the conflict in the next checkpoint.

**Roles and models:** this session holds the plan, orchestrates, and audits. It never writes the code: each batch goes to one implementer sub-session (see Dispatching the implementer). This main session runs on Opus or a higher tier; on Sonnet or Haiku, stop before Step 0 and ask the user to switch the session's model (`/model` or the app's model picker); on a tier you cannot place relative to Opus, ask the user. The implementer runs on `sonnet` by default, and on `opus` when any task in its batch meets an exception in `subagent-driven-strict` Step 2.3.

**When to use this instead of `subagent-driven-strict`:** the plan is small (≤ ~5 tasks), or its tasks depend on each other so tightly that one implementer should carry a whole batch. Otherwise prefer `subagent-driven-strict`.

## Dispatching the implementer

The implementer is a **sub-session**: a separate Claude Code session started with `mcp__ccd_session__start_session` (load it with `ToolSearch` `select:mcp__ccd_session__start_session` if it is only listed as deferred), not an `Agent` subagent. The user sees it in the sidebar and can open, steer, or stop it.

- **Start:** `initiation: "user_asked"` (the user asked for the plan to be executed, and this skill is their standing instruction), `context: "fresh"`, `use_worktree: false` (it must edit the checkout this session audits), `wake_when_done: true`, `title` = `Implement Task [N]: [name]`, `name` = `impl-<a>-<b>` (fix rounds reuse the session, see below). `prompt` = the filled `implementer-prompt.md` body, with the session lines filled in. `background` = the plan path, the feature goal in one sentence, and that this session orchestrates and audits while the sub-session only implements. Model: `sonnet` → pass the current Sonnet model id; `opus` → pass the current Opus model id. Never omit it. After the start, load `mcp__ccd_session_mgmt__get_session` with `ToolSearch` if deferred and call it for the session and confirm its model is the one requested (a model above this session's is silently ignored); record it in the checkpoint's Dispatch line. A mismatch → stop the session and ask the user. With `use_worktree: false` the sub-session starts in this session's folder, not the worktree Step 0 created: when one exists, add to the prompt 'Run every command as `cd <worktree> && …` or `git -C <worktree> …`; edit only paths under <worktree>.' After each batch, `git -C <main checkout> status --porcelain` must be unchanged from before the dispatch; otherwise stop and report.
- **Wait:** after the start call, end the turn and wait for the app to continue you with the sub-session's note. Never poll, sleep, or write code meanwhile. If its note shows it waiting on the user (a permission prompt, a question), tell the user and link the session.
- **Read the result from the report file**, not the note: the note quotes only the first 400 characters. The Status lines are in the report's `## Final status` section; a missing section is NEEDS_CONTEXT for that batch. Before the first dispatch that names a report file (a batch, a QA fix), that file must not exist: `.sdd/` outlives a plan, and a report left by another plan would be read as this one's result. It exists → compare it with this dispatch. A batch: the changed files it names with the batch's Files lists. A QA fix: the changed files it names with every Files list in the plan, and the FAILs (criteria) it names with the FAILs this dispatch carries. Any match, or it names no changed files (a QA fix: no changed files or no FAILs) → it may be this plan's own unaudited work: move nothing and ask the user whether to audit it as this dispatch's result (commit mode: BASE is the parent of its first commit) or to archive it and dispatch again. No match → archive it. Archive, never delete: `( cd "<repo or worktree root>/.sdd" && mkdir -p archive && d=$(mktemp -d "archive/$(date -u +%Y%m%dT%H%M%SZ).XXXXXX") && mv "<report file name>" "$d"/ && echo "archived: .sdd/$d" )`; it fails → stop and report it. Tell the user the `archived:` path in one line.
- **Fix rounds** go to the same sub-session with `SendMessage` (load it via `ToolSearch` if deferred; `to` = its `local_…` id), carrying the full findings list. If it was stopped, archived, or cannot receive messages, start a new one with the same brief and the findings.
- **Fallback:** if `start_session` is unavailable (CLI without the desktop app) or refuses the start, dispatch the same prompt as an `Agent` subagent (`implementer`, same model) and record `Dispatch: subagent (fallback: <reason>)` in the checkpoint.

## Step 0: Workspace

1. Locate the plan. If the user did not give a path, look in `docs/plans/`; if several candidates exist, ask which one.
2. Check the current branch. Never implement on `main`/`master` without explicit consent. If no feature branch exists, create one from the latest `origin/<base>` following the project's naming rule (fall back to `feature|fix|chore/<short-desc>`). For isolation, use a worktree: `git worktree add ../<repo>-<branch> -b <branch> origin/<base>`, then work only inside it. The plan file must live on that branch: if it is untracked in the main checkout, copy it into the worktree at the same path and use only that copy from then on.
3. Run the project's test suite (integration tests included) as a baseline. Failing baseline → report and ask; never build on red.
4. Confirm the working tree is clean, or that existing changes belong to this plan.

## Step 1: Load and Review

1. Read the whole plan.
2. **Resume check:** a task whose steps are all `- [x]` is done (format: `planning-strict` `references/plan-core.md`, Format rule; a plan that does not follow it is a concern for item 5). Verify the last completed task's verification still passes before continuing; never redo or skip silently. A QA note under the last task is stale when it has no `at` value, when `git diff --name-only <tree> "$(git write-tree)" -- ':(top)' ':(top,exclude)<plan path>'` lists any path, or when that command fails; a stale or missing QA note means Step 3 runs QA again before the review or the report.
3. **Staleness check:** for every file, function, type, or command the plan references, confirm it still exists and matches what the plan assumes. Check `git log` since the plan's date for commits touching those areas.
4. Review critically: missing steps, unclear acceptance criteria, untested behavior, conflicts with project rules, and the plan review record (`subagent-driven-strict` Step 1.4: a missing or open `**Plan review:**` line is a finding).
5. If there are concerns or staleness findings, raise them all at once and wait. If none, create todos for the tasks and proceed.

## Step 2: Execute in Batches

Batch size: one phase if the plan has phases, otherwise 3 tasks. The user may change it (e.g. "run all without stopping").

**Commits:** follow the plan's commit checkpoints (`planning-strict` `references/plan-core.md`, Commit checkpoint, writes them from the project policy); a project or global rule that forbids commits, or allows them only when asked, wins over `git commit` checkpoints unless the user says yes. Commit mode (`git commit` checkpoints, or a yes) → the implementer commits; no-commit mode (`Ready to commit` checkpoints, or a no) → it does not, and the batch checkpoint lists the ready-to-commit units. Ask once, before the first batch, only when such a rule meets `git commit` checkpoints, or when the plan has no checkpoints and the project has no rule: "Commit per task on `<branch>`?".

For each batch:
1. **Record BASE** (`git rev-parse HEAD`) and mark the batch's todos in_progress. No-commit mode: also record `SNAP=$(git write-tree)` (the index tree, which holds every earlier task).
2. **Briefs:** for each task in the batch, `bash <subagent-driven-strict>/scripts/task-brief <plan> <N>` prints its brief path.
3. **Dispatch one implementer sub-session** (see Dispatching the implementer) with `<subagent-driven-strict>/implementer-prompt.md`, filled for the whole batch: `[N]` is the task range (`<a>–<b>`), `[name]` is the phase name (no phases: the task names joined by `; `), `[BRIEF_FILE]` is the first brief, the **Batch** line lists every brief path in task order, one report file (`.sdd/batch-<a>-<b>-report.md`), and the Commits line per the policy above. Model per Roles and models; never omit it.
4. **Audit** (this session, never delegated to the implementer):
   - Handle each task's status as in `subagent-driven-strict` Step 2.4 (DONE checks, concerns, NEEDS_CONTEXT, BLOCKED), except that this skill's Tick step (step 5 below) replaces its "Then close the task (step 5)", check (c) uses the union of the Files lists of the batch's finished tasks (DONE or DONE_WITH_CONCERNS; one diff covers the batch; paths in the Files list of a task that did not finish stay unstaged and are not sent back), and observations go to the checkpoint instead of a ledger. Tasks after the first one that is not DONE were not started; they go back into the next dispatch.
   - Re-run every task's GREEN command and the plan's verification **plus** the project's required verification for the files touched (from `CLAUDE.md`). A task that touches a real boundary (DB, HTTP, broker, file system, external API) needs its module's integration tests run with a command that executes them (e.g. `mvn verify -pl <module>`; `mvn test` skips `*IT` classes). A boundary task with no integration test is a plan gap: stop and report it.
   - Commit mode: `git status --porcelain` lists nothing but the plan file and `HEAD` moved past BASE; otherwise send back.
   - Audit cost: verify from the re-run commands and the report file; open other code only to settle a specific doubt. Never re-audit unchanged files in a fix round; check the fixed audit failures plus what the fix touched.
   - Audit failures (missing RED/GREEN evidence, a re-run that differs from the report, a stray path) → one fix dispatch to the same sub-session (failures only: the full list, the covering test files, the report file to append to; it already holds the template and briefs. A new sub-session gets the full template), then audit again. At most 3 rounds, then ask the user.
5. **Tick** each verified step `- [x]` in the plan file; if anything deviated, append a short note to the step it concerns (e.g. `- [x] Run the tests — deviated: see checkpoint 2`). Without commits, stage exactly the paths that passed check (c), deletions included, plus the plan file (`git add -- <paths>`, never `git add -A`), as in `subagent-driven-strict` Step 2.5. Mark the batch's todos completed.

### Checkpoint (after each batch)

Report, then wait for the user's go-ahead:

```
Checkpoint N — tasks <a>..<b>
Done:        <task — one line each>
Verified:    <command → result, with unit and integration test counts, re-run by this session>
Dispatch:    <sub-session name and link, model | subagent (fallback: reason)>
Audit:       <findings fixed, rounds | clean>
Deviations:  <plan said X, did Y, because Z | none>
Unverified:  <what and why | none>
Next batch:  <tasks>
```

**Compaction:** the checkpoint is the only point to suggest it. Before suggesting, the plan file must hold the full resume state (ticks, deviation notes, open findings under the step they concern). Then, if the context is long, add to the checkpoint: `Context: long — /compact keep <plan path, open findings, next batch>, or resume in a fresh session from the plan`. Never suggest it between a dispatch and its tick (audit, fix rounds). After any compaction or in a fresh session, run the Step 1 resume check and trust the plan file and `git log` over memory.

## Deviations

When a plan step does not match reality (the code differs, an API does not exist, a step would break a project invariant), whether the implementer reports it or the audit finds it:
- Do not invent a replacement approach, and do not let the implementer invent one.
- Stop, state what the plan says, what was found, and the options you see, then ask.
- A change to the plan's text that the user approves follows `subagent-driven-strict` Dispatch Rules, Plan amendments, before the next dispatch.
- A purely mechanical difference with an obvious fix (renamed file, moved line number) may be applied through a fix dispatch, but must be listed under Deviations.

## When to Stop and Ask

Defects in the new code (a failing test, an audit or review finding) are fixed through fix dispatches without asking. Ask only at the limits below, or when the fix needs something the plan does not define (a business rule, a design choice, scope beyond the plan). A bug in pre-existing code goes to `bugfix-strict`.

Stop immediately when:
- A blocker appears (missing dependency, unclear instruction, unavailable environment).
- The same verification fails **twice for the same cause** after a fix dispatch.
- The plan has a gap that prevents the next task.
- Continuing would require changing a public API, schema, persisted format, or dependency the plan did not explicitly cover.

Never force through a blocker, weaken a test, skip a verification, or write the code yourself to keep going.

## When to Revisit Step 1

- The user updates the plan after your feedback.
- The fundamental approach needs rethinking.
- New commits land on the base branch touching the plan's areas.

## Step 3: Complete

After every step of every task is `- [x]` and verified:
1. The plan file, ticks included, is part of the work; settle it first so the review covers the final branch: commit mode → commit it as its own commit (project format, never `--amend`); no-commit mode → list it under Ready to commit. A later change to the plan (an amendment, a deviation note) is settled the same way before the re-review.
2. Run the full verification suite of the project (not only per-task checks): unit tests, integration tests, and build/lint/typecheck. If integration tests cannot run (no container runtime, missing environment), report them under Unverified; the plan is not done. Then the QA pass (every later step that changes code runs it again):
   - **Before:** run every Before and After command from the worktree root (`cd "$(git rev-parse --show-toplevel)"`), so every path is root-relative. In no-commit mode, every audited path is staged; stage the plan file too. `git diff --name-only` and `git ls-files --others --exclude-standard -- ':/'` then print nothing; a path they still print is not this plan's: ask the user once whether it is theirs and unrelated, never stage it, and record it as `<path> <git hash-object <path>>` in the QA baseline. Any other answer (it is not theirs, or it is theirs but belongs to this work) → run no QA until they decide each such path: it belongs to this work (read its diff against the plan, commit it in commit mode or stage it in no-commit mode, then re-run step 2 from its start, since the verification ran without it), they discard it (they remove it, or approve your removing it; never remove it unasked), or they keep it as unrelated (record it as above). Record `git rev-parse HEAD` and `git write-tree` in the baseline too, all in `.sdd/qa-baseline-<q>.md` (self-ignored, so it does not change the tree): `HEAD <sha>, tree <sha>, paths <list | none>`. Create the scratch path with `mktemp -d "${TMPDIR:-/tmp}/qa.XXXXXX"`. Last, once the baseline is written, `touch "<scratch path>.marker"` (a file beside the scratch path, not inside it).
   - **Dispatch** `subagent_type: qa`, `model: sonnet`, with: the ticket or request verbatim; the plan's Goal and Confirmed Requirements as acceptance criteria; the last task's end-to-end check; the worktree path; **How to start and reach the app:** `[commands and URL | CLI invocation | none: library, exercise it through [entry point]]` (the plan's Global Constraints, else the project's README or scripts); **Environment:** `local only`, or the shared environment and where the user approved it; **Scratch path**. If the `qa` agent type is missing, dispatch `general-purpose` on `sonnet` with the body of `~/.claude/agents/qa.md` in the prompt, plus the line `Never use Edit or NotebookEdit, and never spawn an agent` (the `disallowedTools` of `qa.md`, which only its frontmatter carries).
   - **After:** `git rev-parse HEAD` or `git write-tree` differs from the baseline → QA committed or staged something: report it to the user and stop. `find .sdd -type f -newer "<scratch path>.marker"` prints a file → QA changed the orchestrator state in `.sdd/` (git-ignored, so no git command shows it): report it to the user and stop; a failing `find` counts the same. Run both Before commands again: a path not in the baseline is a change by QA; restore it (`git restore --worktree -- <path>`, or delete a file QA created) and report it. A baseline path whose `git hash-object` changed, or that is gone → report it to the user; do not restore it (gone: `git hash-object <path>` exits 128). A `Processes:` line other than `Processes: all stopped` → stop each listed process by its pid (ask the user if you cannot) and report it. No `Processes:` line, or no report at all (QA died or timed out) → nothing names what is still running: ask the user to check for leftover processes, naming the app URL or port from the brief and the worktree path, before the next step. No report at all → it is not a QA result: write only the QA note `QA <q>: no report` under the plan's last task, settled like a deviation note (the plan keeps the count across a compaction), remove its scratch path and marker, and dispatch QA again from Before as the next `<q>`; a second `no report` note in a row → ask the user instead of dispatching again: they supply what is missing (then run QA again) or approve going on, recorded in the QA note as `QA <q> at <tree>: not run — user-approved: <reason>`, with the `<q>` and `<tree>` of the last baseline, so the resume check keeps the approval until the tree changes. Remove the scratch path once the result is recorded, keeping only files a FAIL cites until that FAIL is resolved; the marker goes once the `find` has run.
   - **Record:** save the full QA report verbatim to `.sdd/qa-<q>-report.md` (only now, after the After checks, so the `find` above sees only what QA wrote), then write the note `QA <q> at <tree>: <PASS n / FAIL n / NOT RUNNABLE n>` (`<q>` counts QA runs; `<tree>` is the baseline's full `git write-tree` sha) under the plan's last task (Verification & Docs), then one line per FAIL (criterion, expected vs actual) and per NOT RUNNABLE (criterion, reason); settle it like a deviation note before the next step.
   - **FAIL** (a build or startup failure included): fix before the whole-branch review. One QA fix dispatch carries every FAIL, sent as a fix round (Dispatching the implementer) with its report file `.sdd/qa-fix-<f>-report.md` (`<f>` counts QA fix dispatches); record BASE and, without commits, SNAP before it, as in Step 2. Run the DONE checks after it; check (c)'s allowed paths are the paths the report names for a FAIL, each with a reason, plus their tests. Read the diff of each such path (commit mode `git diff BASE..HEAD -- <path>`, no-commit `git diff $SNAP -- <path>`): a hunk not tied to its failing criterion (unrelated code, config, dependencies, a weakened test) → send back. Without commits, stage exactly the paths that passed. Then re-run step 2 from its start (full verification, then the QA pass), since the fix's audit re-runs only its GREEN commands. A FAIL still failing after 2 QA fix dispatches → ask the user; record each decision in the QA note as `QA FAIL <criterion>: user-decided: <decision>`.
   - **NOT RUNNABLE:** every criterion NOT RUNNABLE (no end-to-end check ran) → ask the user before the review: they supply what is missing (run QA again) or approve going on, recorded in the QA note as `QA: not run — user-approved: <reason>`. Some NOT RUNNABLE → the report's Unverified, with QA's reason (global `CLAUDE.md` Testing).
   Go to step 3 only when the latest QA run has no FAIL, or the user decided each one.
3. Get the whole-branch review with `code-review-strict` (ticket or request verbatim plus the plan path as requirements, per its Step 2); it is the only independent review of this plan's code, so never skip it. Address its findings through fix dispatches, each recorded, audited, and staged like a batch (Step 2: BASE and, without commits, SNAP before it; the DONE checks after it, with check (c)'s allowed paths being the findings' files plus their tests; without commits, stage exactly the paths that passed check (c)); any fix reruns step 2 (its QA pass and QA fixes included) before the re-review per `code-review-strict`.
4. Give the final report, then `finishing-branch-strict`:

```
Plan: <path>
Completed:   <n>/<total> tasks
Skipped:     <task — reason | none>
Deviations:  <summary | none>
Verification: <command → result, each>
Unverified:  <gaps and why | none>
Review:      <verdict, rounds; fixed / rejected / open>
QA:          <PASS n / FAIL n / NOT RUNNABLE n — failing or unrunnable criteria named | not run — user-approved: <reason>>
Follow-ups:  <out-of-scope issues noticed | none>
Ready to commit: <files — message, the plan file included | none (commit mode)>
```

## Integration

- `planning-strict` creates the plan (default `docs/plans/YYYY-MM-DD-<feature>.md`).
- `subagent-driven-strict` provides `scripts/task-brief` and `implementer-prompt.md`.
- `code-review-strict` for the whole-branch review.
- `finishing-branch-strict` to finish.
