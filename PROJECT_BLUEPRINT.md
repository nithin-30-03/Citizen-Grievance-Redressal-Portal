# Citizen Grievance Redressal Portal
## 1. Problem statement and requirements (proposed baseline)

**Client:** Civora Public Services Authority (fictional)  
**Domain:** Public Sector & Citizen Services  
**Title:** Citizen Grievance Redressal Portal (listed project #94)

Citizens report damaged roads, interrupted water supply, non-functioning streetlights, overflowing garbage and drainage issues. When reports arrive by telephone, at service counters or online, fragmented records make it difficult to identify the responsible department, avoid missed follow-ups, monitor resolution deadlines or provide trustworthy status updates.

The proposed Salesforce application centralizes citizen and grievance records, routes each issue to an accountable department, tracks remediation work and provides transparent operating metrics. All classroom examples will use synthetic citizen data.

### Objectives

- Register grievances consistently and acknowledge them with unique tracking numbers.
- Assign accountability automatically using service category and urgency.
- Track deadlines, cross-department work, resolution evidence and supervisor-approved extensions.
- Notify citizens of important status changes without exposing their personal information to unauthorized staff.
- Measure outstanding work, SLA breaches, resolution time and department performance.

### Scope and acceptance baseline

Core: staff-assisted registration and grievance search, five initial service categories, routing, priority and SLA deadlines, departmental work items, controlled status changes, deadline-extension approval, escalations, notifications, reports, custom Lightning desk, tests and documentation.

Optional: Experience Cloud authenticated self-service submission and tracking, map integration, attachments for external citizens. Staff can record an online-origin report manually or use a secure integration later. No anonymous record lookup, real government connection, emergency dispatch, payment, or live citizen data. Authentication for staff uses Salesforce sign-in; citizen registration is a CRM record, not a login account. External citizen authentication is conditional on verified licensing and approval.

### Personas

- Intake officer: registers citizens and grievances, communicates progress.
- Department officer: handles assigned grievances and departmental work.
- Supervisor: monitors deadlines, approves justified SLA extensions and oversees resolution.
- Administrator: configures policies, users and reporting.
- Citizen: submits grievance and receives status updates; direct authenticated portal is optional.

## 2. Architecture

```mermaid
flowchart TD
    A[Citizen: counter / phone / online-origin report] --> B[Intake officer: Lightning screen flow]
    P[Optional authenticated Experience Cloud] -.-> B
    B --> C[Citizen and Grievance records]
    C --> D[Record-triggered Flow: policy and department queue]
    D --> E[Department officer Lightning workbench / LWC]
    E --> F[Department work items and resolution]
    F --> G[Bulk-safe Apex: closure and dependency checks]
    C --> H[Scheduled Flow: SLA breach detection]
    H --> I[Supervisor escalation]
    E --> J[Deadline extension approval]
    J --> C
    C --> K[Status notification Flow]
    C --> L[Reports and dynamic dashboard]
```

Native Salesforce architecture: Lightning Experience, custom metadata, custom objects, declarative Flow, Apex and LWC; no separate backend or database. Source-track metadata using Salesforce CLI and Git. Confirm org edition, permissions and test-user licensing before deployment. Prefer declarative automation for simple routing and messaging; Apex is reserved for multi-record consistency and efficient aggregate processing.

## 3. Proposed data model

| Object / configuration | Purpose and initial fields |
|---|---|
| Citizen__c | External citizen reference, name, contact email/phone, locality, communication consent; private records; matching/duplicate policy on normalized contact details (allow shared family contact through reviewed override). |
| Department__c | Department name/code (unique external ID), active flag, queue developer name, escalation contact. |
| Grievance__c | Auto-number GRV-{00000}, unique import reference, citizen lookup, primary department lookup, category, description, locality, source, priority, status, SLA due date, resolution date and notes, breach flag, owner. |
| Department_Work__c | Junction of Grievance__c and Department__c using two master-detail relationships; assigned staff, action, status, completion date and notes. Represents work involving more than one department. |
| SLA_Extension__c | Grievance lookup, requested due date, justification, status, review decision; separate approval record avoids locking the entire grievance during review. |
| Service_Routing__mdt | Category → department code, default priority, SLA hours, policy activation; illustrative policy values, not government commitments. |
| Automation_Control__mdt | Trigger enabled flag and batch configuration; authorized admin-controlled changes. |

Relationships: citizen 1:N grievances (lookup avoids accidental cascade deletion); primary department 1:N grievances (lookup, active department filter); grievance and department N:M via Department_Work__c (dependent work and native roll-ups; restrict parent deletion); grievance 1:N extension requests (lookup, retains history). Use roll-up counts for open work and total work. Formula fields: hours since registration, SLA state and elapsed resolution hours (null until resolution). Ensure formula and persisted automation fields have distinct responsibilities.

## 4. Business lifecycle and rules

Submitted → Assigned → In Progress → Resolved → Closed; duplicate or invalid complaints may be rejected with mandatory reason. Reopening returns to In Progress with reason, preserves history and requires supervisor authority.
- Auto-number supplied by the grievance object; external reference used for idempotent imports.
- Routing policy maps each category to an active department/queue. Unmapped or ambiguous cases enter intake review rather than being silently dropped.
- Intake officer can adjust priority for verified circumstances under an explicit permission; priority reason required.
- Provisional SLA policies: critical 24 h, high 48 h, normal 72 h (elapsed clock hours, not public policy). Verify business approval and permitted values before coding.
- A scheduled Flow checks open, overdue grievances and raises one escalation per deadline window; a scheduled path provides an upcoming deadline reminder. Recheck status at execution; use flags to prevent duplicate alerts.
- A grievance cannot be resolved with open mandatory department work or missing resolution notes. Closure requires acknowledgement recorded by staff or documented supervisor exception; do not pretend citizen acknowledgement has happened automatically.
- Extensions must be later than the current deadline, have justification and require supervisor approval. Update the grievance deadline only after approval, rechecking stale or conflicting extension requests.
- Notify only changed milestones (submitted, assigned, resolved) for consented, verified contact details; messages omit potentially sensitive complaint text. Demo uses safe test addresses or logged notification previews.
- Custom queues for grievance ownership; do not apply standard Case-only assignment/escalation rules to Grievance__c. Use Flow and verify supported queue configurations in the org.

## 5. Business user stories and epic traceability

| ID | User story and acceptance criterion | Epic |
|---|---|---|
| US-01 | As an intake officer, I need a reusable citizen record so repeat callers do not have to re-register. Matching warns about a possible duplicate; reviewed override is possible. | A, B, D |
| US-02 | As a citizen, I need a unique reference and accurate classification. Valid submissions create one numbered grievance; required fields are enforced. | A, B, D |
| US-03 | As a department lead, I need distinct work assignments for shared issues. Multiple involved departments are tracked; open work count updates. | A |
| US-04 | As a counter officer, I need guided submission with channel-specific details. Screen flow validates input and shows confirmation. | B, D |
| US-05 | As a records administrator, I need to import existing grievances safely. Repeating the external-ID upsert creates no duplicate grievances and failed rows are recorded. | B, F |
| US-06 | As a citizen, I need personal details protected. Department users see only authorized grievance records and operational contact fields; sensitive fields stay hidden. | C, F |
| US-07 | As a department supervisor, I need colleagues to collaborate on assigned work while unrelated departments cannot see it. Verify sharing, queue membership and role visibility as test users. | C, F |
| US-08 | As an intake officer, I need a grievance routed automatically with a priority and deadline so handoffs are prompt. Correct queue and policy are selected; unmatched records enter review. | D |
| US-09 | As a supervisor, I need approaching and breached deadlines surfaced, without repeated escalation spam. Open overdue cases generate one escalation per window; closed cases are skipped. | D, F |
| US-10 | As a department officer, I need to request extra time for justified delays. Supervisor approves or rejects; only approval updates the deadline and history is preserved. | D |
| US-11 | As a citizen, I need a reliable resolution update. Attempted resolution with open work or missing notes is rejected; completed work permits resolution. | D, E, F |
| US-12 | As operations manager, I need historical workload statistics for capacity planning. A batch recalculation produces consistent departmental aggregates on bulk test data. | E, F |
| US-13 | As a duty officer, I need a filtered workbench to see assigned, overdue and urgent grievances. The LWC displays accessible records, empty/error/loading states and a status action with refresh and toast. | G |
| US-14 | As a public services manager, I need performance visibility. Reports show department, backlog, breach rate and resolution time; dashboards respect user access. | H |
| US-15 | As an intake officer, I need clear contact-safe notifications when status changes, without repeated or unnecessary disclosure. | D, F |
| US-16 | As a reviewer, I need to reproduce the solution and understand the business choices. Git metadata, setup steps, evidence, test runs, design decisions and demonstration are available. | I |

## 6. Implementation roadmap (ordered modules)

| Task | Scope | Completion checkpoint |
|---|---|---|
| M0 | Confirm scope and org access, create Git repo, problem statement, Google implementation doc, Drive demo folder and tracking form links. | Reviewer-accessible links verified; official problem statement approved. |
| M1 | Salesforce CLI scaffold; objects, tabs, fields, relationships, formula and roll-up summary; ERD. | Deploy and create linked sample records; verify formulas and roll-ups. |
| M2 | Lightning app, record types/layouts, Path, guided screen intake, duplicate/matching rules, queues and import files. | Create sample records via screen; repeat external-ID upsert; storage screenshot. |
| M3 | Users/roles, minimal profiles, permission sets/groups, FLS, OWD, sharing and field history. | Access matrix verified using Login As for supported test-user licenses. |
| M4 | Routing, validation, reminders/escalation, notification, approvals. | Positive/negative, fault-path and 200-record tests; screenshots; no duplicate escalation. |
| M5 | Apex trigger handler, closure checks, policy interface/abstract base plus priority subclasses where useful, CMDT/settings, SOQL and batch job. | Bulk-safe tests, UML, settings switch, no DML/SOQL in per-record loops; test governor limits. |
| M6 | LWC grievance workbench and access-aware Apex controller. | Loading, empty, error, action toast/refresh and security tests. |
| M7 | Custom report types, summary/matrix/joined reports as supported, formulas, cross filters, buckets, dashboard and subscriptions. | Synthetic dataset; two-user dynamic dashboard evidence where licensed. |
| M8 | Regression, 10 end-to-end UAT cases, debug logs, test coverage and second-org deploy. | 75%+ each Apex class and 85%+ overall target verified; actual results documented. |
| M9 | Final solution design, implementation screenshots, demo with own voiceover, unlisted link, repository and form update. | All evidence cross-referenced to A–I and test cases; trainer confirms demo duration. |

Development rule: implement one module or smallest independent task at a time; deploy and test before next module. Update PROJECT_STATUS.md every task. Use Salesforce standard capabilities first and do not introduce an external server, AI model or public authentication change without approval.

## 7. Preliminary test matrix

T-01 citizen duplicate screening; T-02 valid grievance creation and confirmation; T-03 invalid intake; T-04 correct department and fallback routing; T-05 multiple departmental tasks, roll-up and closure guard; T-06 approval/rejection and SLA updates; T-07 scheduled reminder/breach with deduplication; T-08 staff access and hidden fields; T-09 200-record update and data import repeat; T-10 LWC action, dashboard and resolution notification. Expand into individual input/output evidence and Apex assertions during each module. No tests have run yet.

## 8. Sources

- Project list: https://docs.google.com/spreadsheets/d/1MP8Bep7H--_Oa6U8_wEbZNOd_lfFhw6KSd6yKTDOWcM/edit
- Official course guidelines: https://docs.google.com/document/d/1UnfzleYmCTI9A7TBO6hFZ-s_CsXAZ15y_tF54ZKunrY/edit
- Salesforce Trailhead scheduled paths: https://trailhead.salesforce.com/content/learn/modules/record-triggered-flows/add-a-scheduled-task-to-your-flow
- Apex bulk triggers: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/apex_triggers_bulk.htm

These are design proposals, not evidence of a deployed system. Screenshots and test results will be captured only after actual implementation.
