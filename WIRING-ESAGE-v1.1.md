# Wiring the G2 workflows in ESAGE

This guide maps every step of the revised flow to what the ESAGE step does: which API it calls, which skill it runs, which data capture it shows, and which JIRA, Email or AI Decision step it runs. It follows the flow document step for step: the parent workflow (10 steps), the Product Discovery and Triage sub-workflow (9 steps), and the two reusable sub-workflows, Gap Loop (5 steps) and Specialist Escalation (6 steps).

The APIs were tested against stand-ins for MongoDB and for ESAGE's JIRA, Email and AI Decision steps. They have not been run inside ESAGE, so treat the step settings below as the design to build and test, not as a verified ESAGE configuration.

## 1. Before you start

- **The earlier workflow stays as it is.** Everything here has its own names: workflow and skill names start with `ECMG2`, collections start with `g2_`, and records carry `flow: "G2"` and schema `ecm-intake-record/2`. Nothing reads or writes the earlier skills, records or collections.
- **Who does what.** The API talks to MongoDB and nothing else. It never calls JIRA, a mail server, the decision model or an LLM. ESAGE's own steps do:

| ESAGE step | Carries out | With content from |
|---|---|---|
| AI Decision | Each decision-model request | `jevRequests` in the API's answer: send `body` unchanged |
| JIRA | Reading an issue, creating issues, comments, labels, fields, attachments, links, transitions | `actions` in the API's answer |
| Email | Every email | `actions` in the API's answer |
| LLM skill | Extraction, uncertain products, the conversation, the triage narrative, the fallback | The input the API returns for that skill |

- **Base URL:** `https://<host>/api/v1`. Send `X-API-Key` when `G2_API_KEY` is set. The interactive API reference is at `/docs`, and the contract is in `api/openapi.json`.

### Workflow variables

| Variable | Set by | Holds |
|---|---|---|
| `intakeId` | Parent step 3 | The intake ID, for example `INT-2026-00001`. Every later call uses it. |
| `next` | Every API step | What to do now (section 2). |
| `actions` | Every API step | The JIRA and email actions to carry out now (section 3). Often empty. |
| `actionResults` | The JIRA and Email steps | One result for each action: `{actionId, status, result, error}`. |
| `jevRequests` | Steps that prepare screening | The decision-model requests to run. |
| `jevResults` | AI Decision steps | One result for each request: `{requestId, response}` or `{requestId, error}`. |
| `round` | Gap Loop step 1 | The round number, used in the two calls that follow. |
| `collectorInput` | Gap Loop step 1 | What the gap collector skill asks from. |
| `escalationId` | Specialist Escalation step 1 | For the Specialist Data Capture and the close. |
| `heldRecord` | Parent step 3, only when storage is down | The record to keep until it is synced. |

## 2. Two rules for every API step

After each API step:

1. **Carry out `actions`,** then report them (section 3). Skip this when the list is empty.
2. **Do what `next` says.** Every API answer carries `next`: `{"next": "...", "reason": "...", "scope": "intake" or "product", ...}`. Put one decision step after the API step and branch on `next.next`.

The workflow needs no rules of its own. `GET /intakes/{id}/next` returns `next` at any time, and `GET /intakes/{id}/status` returns `next` and `actions` together, for example when a requestor comes back days later.

| `next` | What the workflow does | Then call |
|---|---|---|
| `RUN_ACTIONS` | The flow is waiting for the key of an issue the JIRA step creates (`next.actionIds`). Carry out `actions` and report. | `POST /intakes/{id}/actions/results` |
| `RUN_DECISION_MODEL` | Run the AI Decision step for each pending request (`GET /intakes/{id}/jev-requests` returns them again if needed). | `POST /intakes/{id}/jev-results` |
| `SCREEN_FALLBACK` | A step or group wasn't screened. Call `POST /intakes/{id}/rescreen`, then either run the AI Decision step again or run the `ECMG2ScreenFallback` skill on each request. | `POST /intakes/{id}/jev-results` (with `source: "llm"` for the skill) |
| `RESCREEN` | Answers changed since they were screened. | `POST /intakes/{id}/rescreen`, then as for `RUN_DECISION_MODEL` |
| `RESOLVE_PRODUCTS` | Run the `ECMG2ProductResolver` skill on `GET /intakes/{id}/product-resolutions/input`. | `POST /intakes/{id}/product-resolutions` |
| `GAP_LOOP` | Call the Gap Loop sub-workflow with `intakeId` and `next.scope`. | (the sub-workflow) |
| `AWAIT_REPLIES` | A round is open: the requestor is answering. If nobody answers by `next.overdueAt`, `next` becomes `ESCALATE`. | `POST .../gap-loop/rounds/{n}/replies` |
| `RUN_REPLY_CHECKS` | Run the AI Decision step for each reply check. | `POST .../gap-loop/rounds/{n}/reply-checks` |
| `WAIT_FOR_CONDITION` | Everything else is closed; a readiness condition isn't met. Show the message and pause. When the requestor comes back, call the Gap Loop sub-workflow: its new round asks the condition again. On a timer, ask `next` again: past `next.overdueAt` it answers `ESCALATE`. | Gap Loop, or `GET /intakes/{id}/next` |
| `ESCALATE` | Call the Specialist Escalation sub-workflow with `intakeId` and `next.scope`. | (the sub-workflow) |
| `WAIT_FOR_SPECIALIST` | An escalation is open (`next.escalationId`): wait for the Specialist Data Capture. | (the sub-workflow) |
| `VALIDATE` | Parent step 10. | `POST /intakes/{id}/validate` |
| `PRODUCT_DATA_CAPTURE` | Call the Product Discovery and Triage sub-workflow. | `POST /intakes/{id}/discovery/start` |
| `TRIAGE_SUMMARY` | Run the `ECMG2TriageSummary` skill on `GET /intakes/{id}/triage-summary/input`. | `POST /intakes/{id}/triage-summary` |
| `CREATE_FEATURES` | Product step 8. | `POST /intakes/{id}/features` |
| `COMPLETE_TRIAGE` | Product step 9. | `POST /intakes/{id}/triage-complete` |
| `ON_HOLD` | A specialist put the intake on hold. End this run; `POST /intakes/{id}/resume` starts it again. | - |
| `READ_JIRA_ISSUE` | Parent step 1a only: read the issue with the JIRA step. | `POST /intakes/jira-lookup` again, with the issue |
| `SYNC_RECORD` | Storage was down at step 3: go to the exception flow (section 8). | `POST /intakes/sync` |
| `END` | Finished: triage completed, test support only validated, or withdrawn. | - |

## 3. JIRA and email: the Run Actions part (reusable)

The API prepares each JIRA update and each email as an **action**: the comment text, the issue to create, the email with its recipients. ESAGE's JIRA and Email steps carry it out, and the workflow tells the API what happened. Build this once as a small reusable sub-workflow, `ECMG2RunActions`, and call it after every API step.

Inputs: `intakeId`, `actions`. Output: the answer of the report, with the new `next`.

| # | Step | ESAGE step | What it does |
|---|---|---|---|
| 1 | For each action | Loop | In the order listed. Actions in one list don't depend on each other. |
| 2 | Branch on `kind` | Decision | One branch for each kind in the table below. |
| 3 | Carry it out | JIRA or Email step | Map the action's fields to the step's inputs. |
| 4 | Note the result | Variable | Add `{"actionId": ..., "status": "DONE"}` to `actionResults`. When the step failed after its own retry: `{"actionId": ..., "status": "FAILED", "error": "<reason>"}`. |
| 5 | Report | API | `POST /intakes/{id}/actions/results` with `{"results": actionResults}`. One call for the whole list. |
| 6 | More to do? | Decision | The answer has its own `actions`: the follow-ups that only became possible now (for example the validation comment and email, once the new issue has a key). Go to step 1 with the ones this run of the part hasn't tried yet. When there are none, return `next`. |

### The kinds of action

| `kind` | ESAGE step | The action's fields | What to report |
|---|---|---|---|
| `jira.createIssue` | JIRA: search, then create | `projectKey`, `issueType`, `summary`, `description` (JIRA wiki markup), `labels`, `ifNotExists`, `purpose` (`INTAKE` or `FEATURE`), `product`, `productName` | `result.issueKey` is required. See "Search before you create". |
| `jira.addComment` | JIRA: add comment | `issueKey`, `body` (plain text) | Done or failed |
| `jira.addLabels` | JIRA: add labels | `issueKey`, `labels`. Add them; keep the labels the issue already has. | Done or failed |
| `jira.updateFields` | JIRA: update issue | `issueKey`, `fields` (field ID to value: the triage notes field, or `description`) | Done or failed |
| `jira.addAttachment` | JIRA: add attachment | `issueKey`, `filename`, `content` (plain text) | Done or failed |
| `jira.linkIssues` | JIRA: link issues | `inwardIssueKey` (the intake), `outwardIssueKey` (the feature), `linkType` | Done or failed |
| `jira.transitionIssue` | JIRA: transition | `issueKey`, `transition` (its name). Only prepared when a transition is configured. | Done or failed |
| `email.send` | Email: send | `to`, `cc` (lists of addresses), `subject`, `body` (plain text) | Done or failed |

Every action also has `actionId`, `event` (what it is for, such as `INTAKE_VALIDATED` or `FEATURE`), `needsResult` and `status`. `templates/jira-and-email-actions.md` lists which API step prepares which action, and that list is tested against what full runs really produce.

### Search before you create

A `jira.createIssue` action carries `ifNotExists`: the labels that mark this issue, and the same search as JQL.

1. Run the search (`ifNotExists.jql`).
2. If it finds an issue, create nothing and report that key with `"result": {"issueKey": "LJKX-1234", "existing": true}`.
3. Otherwise create the issue with the fields given, and report `"result": {"issueKey": "LJKX-1234", "existing": false}`.

This is what stops a repeated run from creating a second intake issue or a second feature. The API can't do the search itself any more, so please don't skip it.

The API checks the reported key: it must look like an issue key and be in the project the action names. A feature reported in another project is refused (422 `WRONG_PROJECT`), so a feature can't end up in the intake project by mistake.

### What the flow waits for, and what it doesn't

- `needsResult: true` (only `jira.createIssue`): the flow waits. `next` is `RUN_ACTIONS` until the key is reported, and the step that comes next answers 409 `NOT_READY` before that.
- Everything else doesn't hold the flow up. Report it all the same: an action that isn't reported stays in `actions` and would be carried out again.

### When a JIRA or Email step fails

Report it as `FAILED` with the reason.

- **A failed `jira.createIssue`** stays in `actions`, because the flow depends on it, and `next` stays `RUN_ACTIONS`. Try it once more; if it fails again, leave the loop and send the run to your exception flow. It is handed out again whenever the run comes back.
- **Any other failed action** waits and doesn't block the intake. `POST /intakes/{id}/actions/retry` hands the failed ones out again, and `GET /intakes/{id}/actions` with `status=FAILED` lists them. Send intakes with failed actions to a support queue, so a missing comment or email is noticed.

### Keep these in mind

- **One at a time for one intake.** Run the actions and report them before the next API step. The only parallel part of the flow is the AI Decision fan-out, which doesn't call the API.
- **A lost report means a repeat.** If a comment or an email goes out and its report never reaches the API (the workflow stopped in between), the action is handed out again and goes out a second time. Issue creation is safe because of the search. For comments and emails, keep the step and its report close together, or accept a rare duplicate.
- **No JIRA issue yet, no comment.** A new intake gets its issue at validation, so comments for earlier events are recorded as `SKIPPED` and never handed out. Set `G2_NEW_INTAKE_ISSUE_AT=submission` to create the issue when the wizard is submitted and get every comment on it.

## 4. Parent workflow: intake capture and validation

"Run Actions" in the last column means: call the part in section 3 with the answer's `actions`.

| # | Step in the flow | ESAGE step | What it does | Run Actions |
|---|---|---|---|---|
| 1 | Welcome and entry choice | UI | Show `WELCOME`, then `ENTRY_CHOICE` with the two options (`messages/user-messages.md`, or `GET /messages`). | - |
| 1a | From JIRA Description | UI + API + JIRA step | Ask for the ID (`JIRA_ID_PROMPT`). `POST /intakes/jira-lookup` with `{"jiraKey": "..."}` checks the ID and whether the issue already has an intake. 422 `JIRA_ID_INVALID` carries the message to show; ask again. `existing: true`: take its `intakeId` and follow `next`. Otherwise `next` is `READ_JIRA_ISSUE`: read the issue with the JIRA step (summary, description, reporter, labels) and call `POST /intakes/jira-lookup` again with `{"jiraKey": "...", "issue": {...}}`. The answer has `extractInput` and `message`. If the JIRA step finds no such issue, call it with `{"jiraKey": "...", "notFound": true}`: the 404 `JIRA_NOT_FOUND` answer carries the message to show. You can also read the issue first and make only the second call. | - |
| 1b | Create New Intake | Data Capture (wizard, 7 steps) | Build the wizard from `data-capture/intake-wizard-8.0.json`, or the step sheets of the master workbook. Sheet and step names give the order. Apply each question's `showIf`, or call `POST /forms/intake/evaluate` with the answers so far: it returns `visible`, `required`, `step7` and `problems`. When `step7` is empty show `step7Message`. | - |
| 2 | Extract answers (JIRA path only) | LLM skill `ECMG2JiraExtract` | Input: `extractInput` from step 1a. Output: `answers`, `evidence`, `notStated`. | - |
| 3 | Save and analyse | API | `POST /intakes` with `source` (`wizard` or `jira`), `answers`, `clientRequestId` (the workflow instance ID), and on the JIRA path `jiraKey`, `jiraSource` (the summary and description the JIRA step read; required) and `evidence`. Answer 201: `intakeId`, `jevRequests` (one for each form step), `ruleGaps`, `products`, `next`. Show `message`. Answer 202 with `storage: "SYNC_PENDING"`: see section 8. | JIRA path: the "intake received" comment. Wizard path: nothing, unless the issue is created at submission |
| 4 | Screen, seven in parallel | Parallel split + AI Decision | One branch for each request in `jevRequests` (units `T1` to `T7`). Each AI Decision step sends the request's `body` unchanged and returns the response unchanged. Collect `{requestId, response}`; when the step fails after one retry, `{requestId, error}`. | - |
| 4-6 | Merge, gate checks, score | API | `POST /intakes/{id}/jev-results` with `{"stage": "intake", "results": [...]}`. One call merges the seven results (step 4), checks the gates (step 5) and scores against the thresholds (step 6). The answer has `gates`, `products`, `gaps`, `unscreened`, `confidence` and `next`. Post the results in one call after the parallel branches join. They can also be posted in several calls, one after another, and scoring finishes when the last one is in; two calls at the same moment can meet a 409 `VERSION_CONFLICT`, which is repeated. | The scoring comment; the email to the LOB architect when a review is needed |
| 5 | Gate checks | Decision on `next` | Test support only and retention only need no branch of their own: the API applies them (fewer questions, no product sub-workflow for test support only). A gate the decision model contradicts gives `next = ESCALATE`. The email to the LOB architect is prepared as soon as a review is needed, not done, and the architect is named. `POST /intakes/{id}/gates/lob-review` records the review when the architect (rather than the requestor) confirms it. | The review comment |
| 7 | Resolve uncertain products | LLM skill `ECMG2ProductResolver` | Only when `next = RESOLVE_PRODUCTS`. Input: `GET /intakes/{id}/product-resolutions/input`. Post the skill's `resolutions` to `POST /intakes/{id}/product-resolutions`. | - |
| 8 | Run the Gap Loop sub-workflow | Sub-workflow call | When `next = GAP_LOOP`, with `scope = "intake"`. | (inside it) |
| 9 | Re-screen changed steps | API + AI Decision | When `next = RESCREEN`: `POST /intakes/{id}/rescreen` returns requests only for the steps whose answers changed. Run them as in step 4 and post them as in steps 4-6. Answers a reply check or a specialist already verified are not judged again. | As steps 4-6 |
| 10 | Validate and hand off | API + JIRA and Email steps | When `next = VALIDATE`: `POST /intakes/{id}/validate` sets Intake Validated and prepares the JIRA work. **A new intake:** one `jira.createIssue` action with the description and the product labels; `next` is `RUN_ACTIONS`. When its key is reported, the answer hands out the comment and the one email to the requestor. **An intake from a JIRA issue:** the questions and answers as an attachment, its labels, the comment and the email; its description is not changed. Show `message`. After that `next` is `PRODUCT_DATA_CAPTURE`, or `END` for test support only. | Always |

The parent workflow is a loop over `next` between steps 4-6 and 10: score, resolve, gap loop, re-screen, score again, until `next` is `VALIDATE`.

## 5. Product Discovery and Triage sub-workflow

Input: `intakeId` of a validated intake. Test support only intakes never enter it (the endpoints answer 409 `NOT_APPLICABLE`). It starts only once the intake has its JIRA issue: before the key is reported, `POST /intakes/{id}/discovery/start` answers 409 `NOT_READY`.

| # | Step in the flow | ESAGE step | What it does | Run Actions |
|---|---|---|---|---|
| 1 | Product data capture | API + Data Capture | `POST /intakes/{id}/discovery/start` sets Discovery in progress and returns `sections`: one group for each impacted product, plus the common group, the IMU group and the final check, with only the questions that apply. Each group has `known` (what the intake already says, to show above its questions) and each question has `label`, `type`, `options`, `detailsLabel`, `detailsRequiredFor`, `helpText`, `example` and, where it depends on another answer of this data capture, `showIf`. Show `intro`. | One comment |
| 2 | Merge and prepare | API | `POST /intakes/{id}/product-answers` with `{"answers": {"CM-01": "...", "CM-04": {"value": "yes", "details": "..."}}}`. Answer: `jevRequests`, one for each group, and `ruleGaps`. | - |
| 3 | Screen, one per product, in parallel | Parallel split + AI Decision | As parent step 4, over the returned requests (units `CM`, `RP`, `DG`, `CC`, `AI`, `PM`, `ES`, `VS`, `IM`; only the ones returned). | - |
| 4 | Score | API | `POST /intakes/{id}/jev-results` with `stage: "product"`. | One comment |
| 5 | Run the Gap Loop sub-workflow | Sub-workflow call | When `next = GAP_LOOP`, with `scope = "product"`. | (inside it) |
| 6 | Re-screen changed products | API + AI Decision | When `next = RESCREEN`, as parent step 9. | As step 4 |
| 7 | Triage summary | LLM skill `ECMG2TriageSummary` + API + JIRA step | Input: `GET /intakes/{id}/triage-summary/input`. Post the skill's object as `{"narrative": {...}}` to `POST /intakes/{id}/triage-summary`. The API builds the DCRS TRIAGE SUMMARY NOTES and the product summaries and prepares them for the JIRA step: the triage notes field (or a comment, by setting), the labels and the summary comment. | Always |
| 8 | Create features | API + JIRA step | `POST /intakes/{id}/features` prepares one `jira.createIssue` action for each impacted product, in that product's JIRA project (`G2_FEATURE_PROJECT_KEYS`, or set for one intake with `POST /intakes/{id}/feature-targets`). `next` is `RUN_ACTIONS` until every key is reported. Each action's search uses this intake's marker label and the product label. With no project known for a product the API answers 409 `FEATURE_TARGET_UNRESOLVED` and `next = ESCALATE`: a specialist gives the project key. A feature is never prepared for the intake project. | Always |
| 9 | Link and close | API + JIRA and Email steps | `POST /intakes/{id}/triage-complete` sets Triage Completed and prepares one link for each feature, the final labels, the one email and the closing comment. Show `message`. | Always |

## 6. Gap Loop sub-workflow (reusable)

Inputs: `intakeId`, `scope` (`intake` or `product`). The round limit and the overdue window are settings of the API (`gapLoop.maxRounds`, `gapLoop.overdueBusinessDays`). Outputs: every gap closed, waiting on a condition, or handed to Specialist Escalation.

| # | Step in the flow | ESAGE step | What it does | Run Actions |
|---|---|---|---|---|
| 1 | Ask | API + LLM skill `ECMG2GapCollector` | `POST /intakes/{id}/gap-loop/rounds` with `{"scope": ...}`. Answer: `decision` (`ASK`, or `DONE` when nothing is open), `round`, `gaps` and `collectorInput`. Give `collectorInput` to the skill; it writes one message with all the questions. If you prefer not to use the skill for the wording, `message` holds the same text ready to show. | First round of a loop: one email to the requestor with every question |
| 2 | Requestor replies | UI (the skill's conversation) | The requestor answers in the conversation. The skill returns `{"replies": [...]}`, one entry for each gap. | - |
| 3 | Check each reply | API + AI Decision | `POST .../gap-loop/rounds/{round}/replies` with the skill's `replies`. Choices, dates, people and conditions are settled by rules in this call. For free-text replies the answer has `decision: "CHECK"` and `jevRequests`: run each through the AI Decision step, then `POST .../gap-loop/rounds/{round}/reply-checks` with the results. With no free-text reply, this call already returns the decision of step 5. | - |
| 4 | Record and audit | (same API call) | Each answer is written with its source, round and probability, and the audit trail gets an entry. One comment for the round is prepared when the intake has a JIRA issue. No email per round. | The round's comment |
| 5 | Decide | Decision on `decision` | `DONE`: return to the caller. `NEXT_ROUND`: back to step 1. `WAITING`: show `message`, return to the caller (its `next` is `WAIT_FOR_CONDITION` once what changed is re-screened). `ESCALATE`: call Specialist Escalation for `escalate`, then return to the caller. | - |

A reply check that fails after its retry is posted as `{requestId, error}`: the answer stays `CHECK` and lists it under `failed`. Run it again, run the fallback skill on it (`source: "llm"`), or post `acceptUnchecked: true` to keep the reply and ask again next round.

## 7. Specialist Escalation sub-workflow (reusable)

Inputs: `intakeId`, `scope`. Triggers: a gap past its round limit, overdue, or one the requestor can't answer; an uncertain product the resolver couldn't settle; a gate the decision model contradicts; a feature with no JIRA project.

| # | Step in the flow | ESAGE step | What it does | Run Actions |
|---|---|---|---|---|
| 1 | Alert | API + Email and JIRA steps | `POST /intakes/{id}/escalations` sets With ECM specialist and prepares one email to the ECM Specialist Group with every item, and the comment. Answer: `escalationId`. Show `message` to the requestor. | The email and the comment |
| 2 | Discuss | (people) | Specialists discuss the items with the requestor or among themselves. The workflow waits. | - |
| 3 | Specialist Data Capture | API + Data Capture | `GET /intakes/{id}/escalations/{escalationId}/form` returns `items`, each with its question, what was noticed, the requestor's answer so far and its `fields` (prefilled), plus the guidance field and `intro`. `data-capture/specialist-data-capture-1.0.json` lists the fields of each kind of item. | - |
| 4 | Save | API | `POST .../escalations/{escalationId}/answers` with `specialist` (name, email), `answers` (`{"I1": {"answer": "..."}}`) and `guidance`. | - |
| 5 | Completeness check | Decision on `complete` | The same answer has `complete` and `missing`. When `complete` is false, return to step 3 and show `missing`. | - |
| 6 | Close | API + JIRA and Email steps | `POST .../escalations/{escalationId}/close`. The specialist's answers are written as final (they skip the decision model). The guidance comment and one email to the requestor and the specialist group are prepared. `outcome` is `RESOLVED`, `ON_HOLD` or `WITHDRAWN`; follow `next`. | The comment and the email |

## 8. Failures, and why every step can be repeated

- **Every API step is safe to repeat.** A repeated create with the same `clientRequestId` returns the same intake. Repeated results are ignored. A repeated round, validate, features or close returns what the first call did, marked `repeated: true`. An action has a fixed ID for its event, so a repeated API step prepares the same action, not a second one, and a reported action is never handed out again.
- **MongoDB down (503 `STORAGE_UNAVAILABLE`):** the API already retried with backoff. Repeat the step after the `Retry-After` seconds.
- **MongoDB down at step 3 (202, `storage: "SYNC_PENDING"`):** keep `record` in `heldRecord`, show `message`, and send the run to the exception flow: call `POST /intakes/sync` with `{"record": heldRecord}` until it answers 201. That answer is the normal step 3 answer, with `jevRequests`. There is one copy of the record: the one in the variable until it is stored.
- **Another step saved first (409 `VERSION_CONFLICT`):** repeat the step. This includes the report of action results: nothing is marked as reported unless the record was saved, so the repeat loses nothing.
- **Decision model failed:** retry the AI Decision step once, then post `{requestId, error}`. The step or group is flagged as not screened, the intake can't be validated while it is, and `next` is `SCREEN_FALLBACK`.
- **JIRA or Email step failed:** report the action as `FAILED` (section 3). The API has no JIRA or mail errors of its own any more.
- **A second issue was created anyway** (the search was skipped, or JIRA's index was behind): report it. The API keeps the first key, returns a `warnings` entry naming the second, and writes it to the audit trail, so the duplicate can be closed.
- **Not ready (409 `NOT_READY`):** the step was called too early. `details` holds the `next` to follow. When that is `RUN_ACTIONS`, get the actions from `GET /intakes/{id}/status`.

## 9. Skills

| Skill | Used in | Input | Output goes to |
|---|---|---|---|
| `ECMG2JiraExtract` | Parent step 2 | `extractInput` of the JIRA lookup | `answers`, `evidence` of `POST /intakes` |
| `ECMG2ProductResolver` | Parent step 7 | `GET .../product-resolutions/input` | `POST .../product-resolutions` |
| `ECMG2GapCollector` | Gap Loop steps 1-2 | `collectorInput` of `POST .../gap-loop/rounds` | `replies` of `POST .../replies` |
| `ECMG2TriageSummary` | Product step 7 | `GET .../triage-summary/input` | `narrative` of `POST .../triage-summary` |
| `ECMG2ScreenFallback` | Any failed AI Decision step | One request `body` | `response` of the result, with `source: "llm"` |

Load each skill folder as it is: the skill file is `<SkillName>.md`, and its references are in `references/`. `skills/README.md` has the rules they follow. The skills are the same as in version 1.0.

## 10. Going live

There is no dry-run switch in the API any more: the API sends nothing, so what reaches JIRA and people's inboxes is decided by where your JIRA and Email steps point.

1. Deploy the API with its MongoDB. Build the workflows with the JIRA steps on a **test JIRA project** (`G2_INTAKE_PROJECT_KEY`, `G2_FEATURE_PROJECT_KEYS`) and the Email step on a test mailbox. Run intakes through and read the records, the audit trail and `GET /intakes/{id}/actions`.
2. Check each JIRA step against one real action of its kind: the wiki markup of the description, the label step adding rather than replacing, the triage notes field, the attachment, the link type.
3. Run the same intakes through the earlier workflow and compare: gaps raised, products, labels and triage notes. Tune the thresholds (`G2_THRESHOLDS_FILE`) so that no impacted product and no real gap falls below a skip line.
4. Set the feature projects, the triage notes field (`G2_TRIAGE_NOTES_FIELD`) and the links used in emails.
5. Switch the intake project to `LJKX` and the Email step to real recipients when the agreed switch-over test passes.
