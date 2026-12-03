---
name: code-review-strict
description: Use when a non-trivial change is finished and needs an independent review before it is reported done, merged, or put in a PR, especially when the work is uncommitted or the repo has project rules (CLAUDE.md) on invariants and verification
---

# Code Review (Strict)

Hand an independent reviewer the whole change, the requirements, and the project rules, then check what comes back before acting on it. A reviewer given a partial diff approves code it never read.

**Announce:** "I'm using the code-review-strict skill to get an independent review."
**Precedence:** user > project `CLAUDE.md`/`AGENTS.md` > global `CLAUDE.md` > this skill.
**Used for:** any independent review, including the final whole-branch review of `subagent-driven-strict` (its per-task reviews use their own template).

## 1. Verify First

Run the project's verification commands (tests, build, lint, typecheck). Keep each command with its result; the reviewer receives them as evidence. Fix failures before requesting review. If these commands already ran after the last edit (e.g. the final gate), reuse those results; do not rerun them.

Then read the CI pipeline config (Jenkinsfiles and their shared libraries, `.github/workflows`, `.gitlab-ci.yml`, ...) and note, with `file:line`, whether the PR build runs the changed and new tests (a `-DskipITs` or a test filter means it does not). A local run is evidence for this head only, not for CI; tests CI never runs go into the PR description with the local command and result.

## 2. Build the Review Package

Run `scripts/review-package` (in this skill's directory) from inside the repo. It writes one file outside the repo and prints its path. It never touches the working tree, the index, or any ref. Without `--out`, each run creates a new `review-package.*` directory under `$TMPDIR` and nothing deletes it: after the report (Step 6), remove each such directory built for this review (`rm -r "$(dirname <package path>)"`). With `--out`, delete only the file.

| Reviewing | Command |
|---|---|
| Whole branch, uncommitted and untracked work included (default) | `review-package` |
| Against another base (a release branch, a SHA recorded before the work) | `review-package --base <ref>` |
| Commits only, ignoring the working tree | `review-package --base <ref> --head <ref>` |
| One subsystem | `review-package -- <pathspec>...` |

- **End marker:** the package ends with `# END OF PACKAGE (<n> lines)`; the summary line prints n.
- **Exit 3 (nothing to review):** the base is wrong. Correct it; dispatch nothing.
- **Package over ~150 KB:** build one package per subsystem with pathspecs and dispatch one general reviewer each, plus that package's lenses (Step 3). Every changed path belongs to exactly one package. Splitting hides contracts between slices, so fill each reviewer's **Other packages** slot with the other package paths; then check every cross-package contract they list against the package on the other side (or dispatch one reviewer with just those contracts and both sides' packages).

## 3. Dispatch

Fill every slot of `code-reviewer-prompt.md` (this directory).

- **Requirements:** the source requirements (ticket text with acceptance criteria and Approach, or the user's request, verbatim) **and** the plan path. The plan is the author's reading of the ticket; a reviewer given only the plan approves a plan that was too narrow.
- **Rule files:** every project and user rule file that governs the changed paths:
  - `CLAUDE.md` and `.claude/CLAUDE.md` at the repo root, and the user's `~/.claude/CLAUDE.md`;
  - `AGENTS.md` at the repo root;
  - nested `CLAUDE.md` and `AGENTS.md` in any directory that holds a changed path, or an ancestor of one (`git ls-files ':(glob)**/CLAUDE.md' ':(glob)**/AGENTS.md'` lists them);
  - contributing docs: `CONTRIBUTING.md`, `.github/CONTRIBUTING.md`, `docs/CONTRIBUTING.md`.
- **Verification:** the Step 1 results, plus the CI finding with its `file:line`.
- **Previous round:** in the first round, `none (first round)`. Never pre-list "known" or "accepted" issues there: that tells the reviewer not to report them.
- **Model:** always `opus`, named explicitly.
- **Lenses:** choose them per package with `lenses.md` (this directory), from its three inputs only; never read the whole package to decide. The general reviewer gets `[LENS]` = `none (general review)`. Each chosen lens is one more dispatch of the same template, same model, every other slot as for the general reviewer, `[LENS]` filled; for the `data` lens, add the `sql-strict` skill file to `[RULE_FILES]`. Send a package's general and lens dispatches in one message so they run in parallel. Record each lens with the trigger it matched, or `none: <why>`.

## 4. Triage

**Merge first** when lenses ran: put every report's findings into one list. Findings at the same `file:line` with the same defect become one, keeping the highest severity and naming each reviewer that raised it. A lens's Out of lens items are hints, not findings: drop each one the general reviewer already reported or that its `file:line` disproves, and trace the rest like Plausible findings. The `requirements` lens's Requirements table joins the general reviewer's: one row per requirement, the worse status wins (❌ over ⚠️ over ✅), both evidence cells kept. Every report's Not verified and Out of scope items go into the Step 6 report, lenses included. The change is Approved only when, after triage, no report holds a Critical or Important finding.

Findings are claims to verify, not orders. Read the whole report before fixing anything; if any item is unclear, settle it before touching code, since items are often related. No performative agreement: state the technical verdict, then act.

If the change adds or alters a persisted type and the general reviewer's **Persistence** section is missing, skips fields, or lists no writers, send it back to that reviewer (SendMessage) before triage.

Re-rate every finding against the rule files: one that breaks a mandatory rule (e.g. changed behavior with no test that can fail) is at least Important, whatever the reviewer called it. Open the `file:line` of every Critical and Important finding and check its failure scenario against the code. Also check whether a fix would break existing behavior or callers, and whether it conflicts with the requirements or project rules (that conflict goes to the user).

| Finding turns out | Action |
|---|---|
| Real | Fix it. A bug gets a failing test first. |
| Wrong | Reject it, citing the code that disproves it. |
| Plausible, untraced | Run the check the reviewer named, then decide. |
| Minor | List it for the user; leave the code alone. "Left open" needs the user's own answer for that finding; without one it is still open in the report. |
| A "Not verified" item a check can settle (e.g. which tests CI runs) | Run the check before reporting; if it cannot run, it goes to the user as open, not as a pass. |
| Real but out of scope | Not a silent follow-up: the user decides fix-now or follow-up. A follow-up needs a ticket and a line in the PR description before the PR opens; a gap that only lives in the chat report comes back as a review comment. |

**Fix dispatch:** once triage is done, send every Real finding of the round to one implementer (`subagent-driven-strict/implementer-prompt.md`, fix-round slot with the full list and covering tests), never one dispatch per finding: each dispatch is a cold start that re-reads the same code. A regression from that fix goes back to the same implementer via `SendMessage`. Split only when the findings fall into groups with disjoint files and the list is too large for one brief; run those dispatches one at a time.

## 5. Re-review

If any fix changed code: rerun Step 1, rebuild the package, and dispatch again with **Previous round** filled in (each finding marked `fixed` or `rejected: <reason>`). At most 2 re-review rounds; whatever is still open after that goes to the user. Re-apply the Gate and Pick in `lenses.md` to the rebuilt package. A round re-dispatches the general reviewer, every lens that had a Critical or Important finding not rejected, and any lens whose trigger the fixes newly match (one no earlier round matched); no other lens. The cap in `lenses.md` (Choosing lenses, step 3) holds in every round: past it, lenses with a Critical or Important finding not rejected come first, then its priority order. The general reviewer's Previous round holds the whole merged list; each lens's Previous round holds only its own findings.

The verdict you report must come from a package built after the last edit, and with `scripts/review-package` over the whole change, not a fix-only delta. A rename, rebase, or conflict resolution after the review is an edit.

## 6. Report

State: the lenses run, each with the trigger it matched, or `none: <why>`; the final verdict and number of rounds; findings fixed (finding → fix → test); findings rejected, with the reason; findings still open; every report's "Not verified" items, lenses included; Minor and out-of-scope items as follow-ups.

## Common Mistakes

| Mistake | Instead |
|---|---|
| `HEAD~1` as the base | Script default (merge-base with the default branch), or a SHA recorded before the work began |
| Reviewing `BASE..HEAD` while the work is uncommitted | Default mode, which includes the working tree |
| Paraphrasing the requirements | Path or verbatim quote |
| Passing only the plan as requirements | Ticket or request verbatim, plus the plan |
| Calling a known gap "follow-up" in the report only | Ticket + PR description line, or fix it now |
| Applying every finding as written | Triage each against the code first |
| Skipping re-review because the fix was small | A fix is a change; re-review it |
| Reviewing only the fix delta, or committing/renaming/rebasing after the verdict | Rebuild the full package after the last edit and re-review |
| Taking local test runs as proof that CI tests the change | Read the pipeline config; report what CI skips |
| Omitting the model | Pass `model: opus`; an omitted model falls back to the agent definition's model, else the configured default subagent model (e.g. `CLAUDE_CODE_SUBAGENT_MODEL`), else the caller's model |
| Adding lenses to a change that fails the high-risk Gate | One general reviewer; each lens costs an opus run |
| Dispatching a lens instead of the general reviewer | The lens runs beside it, never in place of it |
| Reading the whole package to pick lenses | Header up to the first `diff --git`, plus the grep signals in `lenses.md` |
| Sending the lens dispatches one after another | One message, so they run in parallel |
