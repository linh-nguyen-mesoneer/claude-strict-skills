# Definition of Ready checklist

Judge each item ✅ / ⚠️ / ❌ / N/A with evidence. "Who closes it" tells you whether a gap goes to the PO list or the dev-team list. "PO" also means the ticket owner: wrong, contradicting or duplicated AC text goes to the reporter/PO as an "AC to fix" even when no product decision is involved.

## Core (every ticket)

| # | Check | ✅ when | Who closes it |
|---|---|---|---|
| 1 | Problem / user value | The ticket says who needs it and why (user story, bug impact, or the business reason) | PO |
| 2 | Scope | It is clear what is in, and the obvious neighbours that are out (other roles, existing data, other channels) are named or implied | PO |
| 3 | Acceptance criteria present | There is an AC list or equivalent "done when" statement | PO |
| 4 | AC testable | Each AC has an observable outcome a tester can check; no "user-friendly", "fast", "handle gracefully" without a measure | PO |
| 5 | Business rules complete | Every rule has its values: limits, defaults, allowed roles, ordering, time windows, copy/wording | PO |
| 6 | Error and edge cases | Failure, empty, duplicate, expiry, permission-denied, and concurrent cases are covered or explicitly out of scope | PO (behaviour), dev (listing them) |
| 7 | No open questions, no contradictions | Every question in description/comments has an answer, no TBD/tbc/"?" left, no contradiction between description and later comments, and none between the ticket and the spec, decision/Q&A page or translations it relies on (an AC that ignores a decided answer - roles, formats, copy, scope - counts) | PO |
| 8 | UI / UX source | For user-visible changes: a design link (Figma, mockup) or a clear statement that no design is needed | PO / design |
| 9 | Dependencies | Blocking tickets, other teams, external providers, or data needs are linked and their status is known | Dev / PO |
| 10 | Size | Story points set, or small enough to estimate in refinement; not obviously bigger than a sprint (split candidates named) | Dev |
| 11 | Target release | fixVersion / target release set when the team uses it | PO |
| 12 | Testability | Test data, environments, or accounts the tester will need are available or named | Dev / QA |
| 13 | Security, data protection, retention | For tickets that store personal data, expose links/tokens, or add access paths: who can access what, how a link or token is protected, and how long data is kept and when it is deleted are stated | PO (decision), dev (spotting it); always blocking, see SKILL.md Step 4 |
| 14 | Release coherence | The ticket delivers its value within its target release: the tickets it needs, and the tickets that consume what it builds, share that release, or the gap is stated (e.g. "infrastructure only, used in the next release"). An AC that names a ticket without the same fixVersion is ❌ | PO |
| 15 | Single owner per behaviour | Each behaviour or AC lives in one ticket; no AC is duplicated in, or contradicts, a sibling ticket (same epic or set). Shared parts are referenced, not restated | PO (ticket text), dev (spotting it) |

Bugs: replace 1–4 with: steps to reproduce, expected vs actual, environment/version, impact/frequency. A bug with no reproduction path and no logs is ❌ on "reproducible".

Spikes / tech tasks: 1 = the question to answer; 3–4 = the expected deliverable (decision doc, prototype, numbers); 8 is usually N/A.

E2E / verification tasks: 1 = what must be verified before release; 3–4 = the AC cover every in-scope story's AC, including its error and edge rules (list the stories and name any AC not covered); 8 is N/A; 9 = linked to each verified story, with the same fixVersion; 12 = the environments, connections, accounts and test-data recipe are named, failure cases have a way to be forced without breaking a shared environment, and performance AC have a measurement method (runs, statistic, baseline).

## Repo-specific impact

If the current repository's CLAUDE.md lists artifacts that must change together, check whether the ticket gives enough to know if each one is affected. A "yes, and the ticket says how" is ✅; "probably, but the ticket doesn't define it" is ⚠️ and usually a PO question (e.g. new field values, new error texts).

For the mideal monorepo (from its CLAUDE.md):

| Impact | Ask of the ticket |
|---|---|
| API contract (`ubiid-openapi-spec` + CHANGELOG) | New/changed request, response, enum or error code defined? Backward compatibility for existing integrators stated? |
| DB (Flyway migration + entity) | New data stored? Retention/deletion rules and behaviour for existing rows stated? |
| i18n (every locale under `src/assets/i18n/`) | New user-visible text: the copy, or who provides it, and for which languages (DE/EN/FR/IT …)? |
| Config (`ubiid-helm-chart` values) | Per-environment or per-tenant setting? Default value and who sets it per environment? |
| Apps affected | Which of tenant app, end-user app, API-only integrators, notification/email? |
| Roles / permissions | Which roles may do it; what others see (hidden, disabled, 403)? |
| Webhooks / emails | New or changed events, payloads, email templates? |

Other repos: derive the equivalent rows from their CLAUDE.md; if there is none, skip this section and say so in the report.
