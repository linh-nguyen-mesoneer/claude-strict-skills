---
name: jira-sprint-readiness
description: Use when preparing sprint planning or backlog refinement and the user wants to know whether Jira tickets are ready to be taken into a sprint - clear enough, complete enough, with no product/PO decision still open. Works on any Jira project and any selection - a list of keys ([UBIID-1, ABC-22]), a JQL query, a sprint name, "next sprint", or "the top N backlog items". Trigger on phrases like "check ticket đã clear chưa", "ticket đủ thông tin chưa", "thiếu decision từ PO không", "is this story ready", "definition of ready", "refinement check", "prepare next sprint", even when the user does not say "readiness". Read-only - it never edits, comments on, or transitions tickets. Not for reviewing a PR against its ticket (review-pr) or for planning the implementation of one ticket (planning-strict).
---

# Jira sprint readiness

Tell the user, per ticket, whether a team could start it tomorrow without going back to the PO - and if not, exactly what is missing and who has to supply it. The output is a verdict table, a gap list with evidence, and draft questions for the PO.

**Announce:** "I'm using jira-sprint-readiness to check these tickets against the Definition of Ready."

## Ground rules

- **Read-only.** Do not edit fields, add comments, change status, assign, or post to Slack/Teams. Ticket fields belong to the reporter and PO; a finding is not permission to fix it. At the end, offer write actions as a list and do only the ones the user names.
- **Evidence for every verdict.** Each ❌/⚠️ cites where you looked (description, AC field, comment by X on date, linked page) and what was missing or contradictory. "Looks vague" without a quote is not a finding.
- **Separate who must act.** A gap the dev team can close in refinement (technical design, test data) is not a PO decision. Mixing them makes the PO list noisy and gets it ignored.
- **Don't invent requirements.** You flag that a rule is unspecified; you don't decide it. A recommendation is allowed in the PO draft, labelled as the team's suggestion.

## Step 1 - Resolve the ticket set

| User gives | Query |
|---|---|
| Keys `[UBIID-1, UBIID-2]` | `key in (UBIID-1, UBIID-2)` |
| JQL | use as is |
| Sprint name | `sprint = "<name>"` |
| "next sprint" + project | `project = P AND sprint in futureSprints() ORDER BY Rank ASC` |
| "top N backlog" + project | `project = P AND sprint is EMPTY AND statusCategory = "To Do" AND issuetype not in subTaskIssueTypes() ORDER BY Rank ASC`, limit N |

Tickets that are already In Progress or have merged work are not backlog: when one shows up (e.g. from an explicit list or sprint), flag it as "already started" rather than judging it as if it were new.

- Project unknown and not inferable from the keys or the repo's CLAUDE.md/memory: ask once.
- Atlassian cloudId: use the one from memory/CLAUDE.md if known, else `getAccessibleAtlassianResources` once.
- Show the resolved list (key, type, summary, status) before the deep read when it came from a query, so a wrong JQL is caught early. More than 20 tickets: say so and ask whether to continue or narrow.
- Sub-tasks are judged through their parent unless the user listed them explicitly.

## Step 2 - Read each ticket fully

For each ticket fetch, in as few calls as possible:
- summary, type, status, assignee, priority, description, acceptance-criteria field, story points, fixVersion, components, labels, parent/epic, issuelinks, subtasks
- **all comments** (`listJiraIssueComments`) - open questions and PO answers usually live there, and a later comment can override the description
- links in the text: Confluence pages, Figma (note presence; read only if a Figma tool is available and the UI is in doubt)

Keep the payload small: pass an explicit `fields` list to the search instead of `view: evidence`/`full`, which bloat the response with avatars and icon URLs (~8k tokens per ticket). Custom fields (story points, AC) have site-specific ids: find them once per run - fetch one ticket with all fields, or search the field list for "Story point" / "Acceptance" - then add those ids to `fields`. If no story-points field can be found, mark check 10 "not verified" and say so; don't mark it ❌.

**Dependencies.** Collect every ticket key mentioned in issuelinks, description and comments, then get their status in one `key in (...)` query. Jira link direction is often lost in the API (everything reads "relates to"), so treat any referenced ticket that is not Done as a dependency and list it with its status. A dependency mentioned only in text and not linked is a dev-side gap ("add Jira links").

**Linked pages.** Read Confluence pages the ticket defers to ("see spec") and any linked release-scope, planning, or decision page - contradictions between the ticket and those pages are often where open PO decisions hide. Read the parent epic's description when the story leans on it.

Optional, narrow code check: when a verdict hinges on a technical fact (does field X / endpoint Y / enum value Z already exist?), one targeted grep in the current repo is fine. Don't explore the codebase otherwise - this is a refinement check, not a design.

## Step 3 - Judge against the checklist

Use [references/dor-checklist.md](references/dor-checklist.md). Mark each item ✅ met, ⚠️ partial/ambiguous, ❌ missing, or N/A (say why it doesn't apply - e.g. no UI for a backend task).

If the current repo has a CLAUDE.md with coupled-artifact rules (API spec + changelog, migrations, i18n, config/helm, ...), add those as impact checks: does the ticket say enough to know whether those artifacts change? See the "Repo-specific impact" section of the checklist.

Hunt explicitly for **open PO decisions** - these are the main reason the user runs this skill:
- words like TBD, to be confirmed, tbc, ?, "để PO chốt", "chưa chốt", "option A/B", "or", "maybe", "depending on"
- a question in a comment with no later answer from the PO/reporter
- two comments or description vs comment that contradict each other
- a business rule whose value is unstated (limits, roles allowed, what happens on expiry/error/duplicate, which users see it, wording/copy, default values)
- AC that describe the happy path only, for a flow that clearly has failure modes
- scope edges: what about existing data, other tenants/roles, mobile, other languages

## Step 4 - Verdict per ticket

Tag each open PO decision:
- **blocking** - the team cannot build or test the AC without the answer.
- **non-blocking** - the team can ship with a stated default, and the answer only changes config, copy, or a later tweak. Name the default.

Verdicts:
- **Ready** - no ❌, no open PO decision; ⚠️ only on things the team can settle in refinement.
- **Ready after refinement** - only dev-side gaps (estimate, technical approach, test data, dependency links) and/or non-blocking PO decisions remain.
- **Not ready** - any blocking PO decision, missing or untestable AC, or an unresolved blocking dependency.
- **Already started** - in progress or with merged work; report the gaps but don't count it as sprint-planning input.

## Step 5 - Output

Write the report both to chat and to a markdown file.

**File location:** `docs/specs/sprint-readiness/<YYYY-MM-DD>-<label>.md` when the repo has a `docs/specs/` folder (create the `sprint-readiness/` subfolder if missing); otherwise ask the user once for a path. `<label>` is the sprint name, `backlog-top<N>`, or `adhoc`. Use today's date from the environment, not a guess.

**Report template** (language: the user's language; keep ticket text quotes in their original language):

```markdown
# Sprint readiness - <label> (<YYYY-MM-DD>)

Source: <JQL or key list> · <n> tickets · checked read-only

## Summary
| Ticket | Type | Summary | Verdict | PO decisions (blocking / non-blocking) | Dev-side gaps |
|---|---|---|---|---|---|
| UBIID-1 | Story | ... | ❌ Not ready | 2 / 1 | 1 |

<one line: X ready, Y ready after refinement, Z not ready>

## UBIID-1 - <summary>
Verdict: ❌ Not ready
| # | Check | Status | Evidence |
|---|---|---|---|
| 1 | Acceptance criteria testable | ⚠️ | AC2 "handle errors gracefully" - no expected behaviour |

**Needs PO decision**
- [blocking | non-blocking, default: ...] <question in one sentence> - evidence: <where> - options: A ... / B ... (team suggests A because ...)

**Dev team can close in refinement**
- ...

**Blockers / dependencies**
- ...

## Draft questions for the PO
<see Step 6>
```

Chat gets the Summary table, the PO-decision list grouped by ticket, and the file path. Keep the per-check tables in the file only unless the user asks.

## Step 6 - Draft the PO questions

The PO decides; they don't audit tickets. Write one message per audience the user is likely to send (default: one combined message):
- Open with one line: how many tickets checked, how many are blocked on PO input.
- Group by ticket. Per decision: the problem in one or two plain sentences, why it blocks (what the team cannot build or test), options A/B with the team's suggestion, and an explicit question.
- User-facing or business terms only - no class names, endpoints, DB columns, or internal states the PO wouldn't know. A field name already in the spec is fine.
- Put "FYI, no action" items in a separate short list, or drop them.

This is a draft for the user to send. Don't send it.

## Step 7 - Offer next actions

End by listing optional write actions and wait for the user to pick: comment the questions on each ticket, send the message (Slack etc.), create follow-up tickets, re-run after the PO answers. Do only what is picked.
