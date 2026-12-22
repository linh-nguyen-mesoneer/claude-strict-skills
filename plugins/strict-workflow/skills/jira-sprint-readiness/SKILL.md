---
name: jira-sprint-readiness
description: Use when preparing sprint planning or backlog refinement and the user wants to know whether Jira tickets are ready to be taken into a sprint - clear enough, complete enough, with no product/PO decision still open. Works on any Jira project and any selection - a list of keys ([UBIID-1, ABC-22]), a JQL query, a sprint name, "next sprint", or "the top N backlog items". Trigger on phrases like "check ticket đã clear chưa", "ticket đủ thông tin chưa", "thiếu decision từ PO không", "is this story ready", "definition of ready", "refinement check", "prepare next sprint", even when the user does not say "readiness". Read-only - it never edits, comments on, or transitions tickets. Not for reviewing a PR against its ticket (pr-review-strict) or for planning the implementation of one ticket (planning-strict).
---

# Jira sprint readiness

Tell the user, per ticket, whether a team could start it tomorrow without going back to the PO - and if not, exactly what is missing and who has to supply it. The output is a verdict table, a gap list with evidence, and draft questions for the PO.

**Announce:** "I'm using jira-sprint-readiness to check these tickets against the Definition of Ready."

## Ground rules

- **Read-only.** Do not edit fields, add comments, change status, assign, or post to Slack/Teams. Ticket fields belong to the reporter and PO; a finding is not permission to fix it. At the end, offer write actions as a list and do only the ones the user names.
- **Evidence for every verdict.** Each ❌/⚠️ cites where you looked (description, AC field, comment by X on date, linked page) and what was missing or contradictory. "Looks vague" without a quote is not a finding.
- **Separate who must act.** A gap the dev team can close in refinement (technical design, test data) is not a PO decision. Mixing them makes the PO list noisy and gets it ignored. AC text that is wrong, contradicts a decision or the spec, or duplicates a sibling ticket is neither: the ticket owner (reporter/PO) must fix it, so it goes under **AC to fix**, not under dev-side gaps.
- **Don't invent requirements.** You flag that a rule is unspecified; you don't decide it. A recommendation is allowed in the PO draft, labelled as the team's suggestion. A suggested value with no source (a threshold, limit, interval) says it is a proposal.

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
- Show the resolved list (key, type, summary, status) before the deep read when it came from a query, so a wrong JQL is caught early. More than 20 tickets: say so and ask whether to continue or narrow. When you cannot ask (scheduled run), skip the pause and print the list at the top of the report.
- Sub-tasks are judged through their parent unless the user listed them explicitly.
- Know who the PO is: take the name, language and channel from memory or CLAUDE.md, else ask once. The PO is not necessarily the person who writes the spec or answers on decision pages (often a PM).
- Follow-up list in the same session: judge only the new tickets, append them to the same report, and re-check the sprint-level decisions and earlier verdicts the new tickets change. Mark a corrected earlier claim as a correction.

## Step 2 - Read each ticket fully

For each ticket fetch, in as few calls as possible:
- summary, type, status, assignee, priority, description, acceptance-criteria field, story points, fixVersion, components, labels, parent/epic, issuelinks, subtasks
- **all comments** (`listJiraIssueComments`) - open questions and PO answers usually live there, and a later comment can override the description. Include `comment` in the search `fields` first and call `listJiraIssueComments` only for tickets whose comment count is above 0 or whose inline comments are truncated.
- links in the text: Confluence pages, Figma (note presence; read only if a Figma tool is available and the UI is in doubt)

Keep the payload small: pass an explicit `fields` list together with `view: full` on every search and `getJiraIssue` call except the custom-field lookup below. Without `fields`, `view: evidence`/`full` return far more than these checks need and bloat the response (~5–8k tokens per ticket). Without `view: full`, requested fields can be silently dropped: the search tool's schema says explicit fields stay view-filtered, and the same call has returned description, parent, fixVersions and issuelinks in one session and dropped them in another, so pass it even when a call without it looks complete. Custom fields (story points, acceptance criteria) have site-specific ids, so resolve them **before** the main search: fetch the first ticket once with `getJiraIssue` and `view: evidence` - its `customFields` are listed by name - or use the Atlassian `discover` tool to find a field-search operation (don't guess operation names). Put the ids you found into `fields` for every ticket, the first one included (the lookup is only for the ids): for up to ~5 tickets, `getJiraIssue` per ticket with explicit `fields` is enough; for larger sets, one search with `fields`. If the lookup finds no story-points field, mark check 10 "not verified" and say so; don't mark it ❌.

**Empty or not fetched.** The connector does not mark an empty field the same way in every response: it comes back as `null` or `[]`, or its key is left out (a custom field: left out of `customFields`, or listed there without a `value`). In a response fetched with `fields` and `view: full`, `null`, `[]` and a custom field listed without a `value` are empty on the ticket: judge them as empty. A requested key that is absent is either empty or was not returned, so decide no check from it, neither ✅ nor ❌, before one search per such field over the tickets concerned: `key in (...) AND <field> is EMPTY`, where `<field>` is the JQL name (`description`, `parent`, `issueLinkType` for issuelinks, `fixVersion`, `cf[<n>]` for `customfield_<n>`). Skip a field no check reads (`subtasks`, which JQL cannot search). If a search still fails after one retry, mark the checks that need that field "not verified" and say so; do not re-fetch the tickets for it. A ticket that search returns has the field empty. A ticket it does not return has a value the fetch did not deliver: fetch it once more with `getJiraIssue`, the absent fields and `view: full`; still absent → mark the checks that need the field "not verified" and say so. An absent `comment` means comments were not returned: call `listJiraIssueComments` for that ticket. In any other response (the custom-field lookup, a call made without `view: full`) an absent key proves nothing: judge nothing from it and fetch that ticket with `fields` and `view: full` first. A `reader` agent reports an absent key as "absent", never as "none" (that does not make its extract incomplete); the confirming searches stay with the main session.

**Dependencies.** Collect every ticket key mentioned in issuelinks, description and comments, then get their status in one `key in (...)` query. Jira link direction is often lost in the API (everything reads "relates to"), so treat any referenced ticket that is not Done as a dependency and list it with its status. A dependency mentioned only in text and not linked is a dev-side gap ("add Jira links").

**Epic context.** When the tickets share a parent epic, list all its children once (`parent = <epic>`; fields key, summary, status, fixVersions, priority). Use it for release coherence (check 14) and for sibling overlap (check 15), and look there before claiming that no ticket exists for something.

**Linked pages.** Read Confluence pages the ticket defers to ("see spec") and any linked release-scope, planning, risk, or Q&A/decision page - contradictions between the ticket and those pages, and rows still marked OPEN there, are often where open PO decisions hide. Q&A pages get large (30k+ characters): read them once per run even when several tickets link them, and keep only the rows relevant to the tickets in scope. Read the parent epic's description when the story leans on it. A page that a ticket defers business rules to (for example "see spec R4") is read, or the checks that depend on it are marked "not verified". The report header lists every linked page you did not read.

**Large sets: delegate the reading, keep the judging.** More than ~8 tickets → after resolving the custom-field ids, split the tickets into batches of ~5 and dispatch one `reader` agent per batch, in parallel, with `model: sonnet` named explicitly (read-only extraction). Each gets the cloudId, the field ids, its keys, and this Step 2's fetch rules, and returns per ticket: the fields above; every comment as author, date, and verbatim text (trim only greetings and signatures); links found in the text; and every referenced ticket key. It writes nothing, judges nothing, and reads no linked pages. This session reads the shared Confluence pages once, runs the dependency query, and does Steps 3–6 itself, quoting evidence from the extracts; when an extract looks truncated or a verdict hinges on one ticket's wording, re-fetch that ticket here. A subagent that fails or returns a ticket incomplete → fetch it here and say so in the report.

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
- an AC that differs from a decided answer, the spec, or the translations page (roles, formats, copy, scope)
- the same behaviour in the AC of two tickets, or a ticket whose value depends on tickets outside its release

## Step 4 - Verdict per ticket

Tag each open PO decision:
- **blocking** - the team cannot build or test the AC without the answer.
- **non-blocking** - the team can ship to production with a stated default, and the answer only changes config, copy, or a later tweak. Name the default.

A question about security, data protection, compliance, or what customers are contractually promised is **blocking** even when the code can be started without it: a default there is the team taking a product risk on the PO's behalf. Say "blocks go-live, not the build" when that is the case.

Decisions that span several tickets - release scope, which feature slips, ordering - go in a separate **Sprint-level decisions** section, not under one ticket. They are usually the most important thing to bring to planning.

Dependencies: a ticket that depends on another ticket in the same candidate set (or the same sprint) needs **sequencing**, not a blocker verdict - note the order. It is a blocking dependency only when the other ticket is outside the planned set and not Done, or belongs to another team/vendor with no date.

Verdicts:
- **Ready** - no ❌, no open PO decision; ⚠️ only on things the team can settle in refinement.
- **Ready after refinement** - only dev-side gaps (estimate, technical approach, test data, dependency links, sequencing), non-blocking PO decisions and/or AC to fix that do not change what is built remain. When most tickets land here, the Summary's count columns are what tell them apart, so keep them accurate.
- **Ready to build, go-live blocked** - the build can start, but a blocking decision only matters before release (the "blocks go-live, not the build" case). Planning can take it in; the PO question has a deadline before release.
- **Not ready** - a blocking PO decision the build depends on, missing or untestable AC, or a blocking dependency.
- **Already started** - in progress or with merged work; report the gaps but don't count it as sprint-planning input.

## Step 5 - Output

Write the report both to chat and to a markdown file.

**File location:** `docs/specs/sprint-readiness/<YYYY-MM-DD>-<label>.md` when the repo has a `docs/specs/` folder (create the `sprint-readiness/` subfolder if missing); otherwise ask the user once for a path. If writing files is not allowed in this context, return the full report as text instead and say the file was not written. `<label>` is the sprint name, `backlog-top<N>`, or `adhoc`. Use today's date from the environment, not a guess.

**Report template** (language: the user's language; keep ticket text quotes in their original language):

```markdown
# Sprint readiness - <label> (<YYYY-MM-DD>)

Source: <JQL or key list> · <n> tickets · checked read-only
Read: <pages read> · Not read: <linked pages not read, and which checks that leaves unverified>

## Summary
| Ticket | Type | Summary | Verdict | PO decisions (blocking / non-blocking) | AC to fix | Dev-side gaps |
|---|---|---|---|---|---|---|
| UBIID-1 | Story | ... | ❌ Not ready | 2 / 1 | 1 | 1 |

<one line: X ready, Y ready after refinement, Z not ready>

## Sprint-level decisions
- <decision spanning several tickets, e.g. release scope / ordering> - tickets: ... - evidence: ...

## UBIID-1 - <summary>
Verdict: ❌ Not ready
| # | Check | Status | Evidence |
|---|---|---|---|
| 1 | Acceptance criteria testable | ⚠️ | AC2 "handle errors gracefully" - no expected behaviour |

**Needs PO decision**
- [blocking | non-blocking, default: ...] <question in one sentence> - evidence: <where> - options: A ... / B ... (team suggests A because ...)

**AC to fix (ticket owner)**
- AC<n>: <what is wrong> - evidence: <the decision, spec section or sibling ticket it conflicts with>

**Dev team can close in refinement**
- ...

**Blockers / dependencies**
- ...

## Draft questions for the PO
<see Step 6>
```

Chat gets the Summary table, the PO decisions and AC to fix grouped by ticket, and the file path. Keep the per-check tables in the file only unless the user asks.

## Step 6 - Draft the PO questions

The PO decides; they don't audit tickets. Address the PO from Step 1, in their language and the channel's tone (from memory when known). Write one message per audience the user is likely to send (default: one combined message):
- Only what the PO must act on, in this order: sprint-level decisions, then ticket decisions, then AC to fix. Drop what is fine, dev-side gaps, and FYI items unless the user asks for them.
- One opening line, then one or two lines per item: the problem in plain words, options A/B with the team's suggestion where there is a choice, and an explicit question. Aim for about 20 lines in all.
- Phrase a non-blocking decision as a question with the team's suggestion ("X or Y? → we suggest X"), not as "confirm default".
- User-facing or business terms only - no class names, endpoints, DB columns, or internal states the PO wouldn't know. A field name already in the spec is fine.
- An item that needs the PM or spec author: say so, so the PO can forward it.

This is a draft for the user to send. Don't send it.

## Step 7 - Offer next actions

End by listing optional write actions and wait for the user to pick: comment the questions on each ticket, send the message (Slack etc.), create follow-up tickets, re-run after the PO answers. Do only what is picked.
