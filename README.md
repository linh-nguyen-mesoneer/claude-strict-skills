# strict-skills

Claude Code plugin `strict-workflow`: plan → execute → review → finish.

| Skill | Use |
|---|---|
| `jira-sprint-readiness` | Before sprint planning: check Jira tickets (key list, JQL, sprint, top-N backlog) against a Definition of Ready, flag open PO decisions (blocking / go-live blocking / non-blocking), draft the PO questions; read-only on Jira, report in `docs/specs/sprint-readiness/` |
| `planning-strict` | Classify the task (feature / refactor / bug / architecture / investigation), route it, and write the TDD plan in `docs/plans/`, blocked on open questions |
| `architecture-strict` | Design decision → options vs drivers → ADR in `docs/adr/`, accepted only by the user |
| `investigation-strict` | Open question → hypotheses → evidence → report in `docs/investigations/` |
| `executing-plans-strict` | Execute a small or tightly coupled plan: this session orchestrates and audits, one implementer sub-session per batch writes the code, batch checkpoints |
| `subagent-driven-strict` | Execute a plan with one implementer subagent per task + controller audit, end-to-end QA, then one whole-branch review |
| `code-review-strict` | Independent whole-branch review (opus) with triage |
| `finishing-branch-strict` | Final gate, then PR / merge / keep / discard |
| `bugfix-strict` | Fix a bug: implementer reproduces it, captures a failing test and the root cause; the session audits; implementer fixes; `qa` verifies end-to-end |
| `pr-review-strict` | Review a GitHub PR at an exact head SHA, verify every finding against the code, post nothing until the user approves the exact text |
| `pr-comments-strict` | Address reviewer comments on a GitHub PR: collect every comment, treat each as a claim to verify, fix, reply only after approval |
| `sql-strict` | Any SQL, ORM query, migration, index, or transaction: correct under concurrency, efficient at production volume, index-aware |

## Install

```
/plugin marketplace add linh-nguyen-mesoneer/claude-strict-skills
/plugin install strict-workflow@strict-skills
```

## Notes

- Agent types the skills dispatch (`reviewer`, `implementer`, `qa`, `reader`, `runner`) are not bundled; `code-review-strict`, `executing-plans-strict`, and `subagent-driven-strict` fall back to `general-purpose` with the same model and constraints when one is missing (`bugfix-strict` only for `qa`).
- Project rules (`CLAUDE.md` / `AGENTS.md`) override the skills: verification commands, commit policy, branch naming.
- Reviewers run on `opus`; implementers on `sonnet` or `opus`, named explicitly.
- Integration tests are mandatory for tasks that touch a DB, HTTP, broker, file system, or external API.
- 1.2.0: `writing-plans-strict` renamed to `planning-strict` (now a router); new `architecture-strict` and `investigation-strict`; `executing-plans-strict` dispatches implementer sub-sessions (desktop app; falls back to subagents); updates to `subagent-driven-strict` and `code-review-strict`.
- 1.3.0: new `jira-sprint-readiness` (needs an Atlassian MCP connector); its checklist has a mideal-specific impact table, other repos derive theirs from their `CLAUDE.md`.
- 1.3.1: `jira-sprint-readiness` delegates ticket reading to parallel `runner` (haiku) agents for sets over ~8 tickets; the main session keeps the judging and the report. New checks: contradictions with decisions/spec, release coherence, single owner per behaviour, an E2E/verification variant; an "AC to fix" category for the ticket owner; epic-children lookup; a shorter PO message addressed to the known PO.
- 1.4.0: sync local updates to all bundled skills (`planning-strict`, `architecture-strict`, `investigation-strict`, `executing-plans-strict`, `subagent-driven-strict`, `code-review-strict`, `finishing-branch-strict`).
- 1.5.0: `code-review-strict` adds risk lenses (`lenses.md`: security, data, requirements, concurrency; at most 2 per package), CI test-run and persistence-guard checks in the reviewer prompt, and one batched implementer dispatch per fix round instead of one per finding.
- 1.6.0: sync local updates. `subagent-driven-strict` drops the per-task reviewer (`task-reviewer-prompt.md` removed; the controller audits each task, the whole-branch review is the only independent review) and, like `executing-plans-strict`, adds an end-to-end `qa` run before that review; plans carry commit checkpoints and a `Plan review` status; `jira-sprint-readiness` delegates ticket reading to `reader` (sonnet) agents instead of `runner` (haiku); updates to `planning-strict`, `code-review-strict`, `finishing-branch-strict`.
- 1.7.0: bundle `bugfix-strict` (with `bug-dispatch-prompts.md`) and `pr-review-strict`.
- 1.8.0: bundle `pr-comments-strict` and `sql-strict`; every skill the bundle refers to is now included.
- 1.8.1: `bugfix-strict` subagents follow `sql-strict` before they write or run SQL and report it; `subagent-driven-strict` checks that `.sdd/progress.md` belongs to the current plan and branch before resuming and archives another plan's state (`executing-plans-strict` and `finishing-branch-strict` follow the same rule); `jira-sprint-readiness` fetches with `fields` and `view: full` and no longer judges a field from a missing key.

## Maintaining

Source of truth is `~/.claude/skills`. After editing a skill: `./sync.sh`, bump `version` in `plugins/strict-workflow/.claude-plugin/plugin.json`, commit.
