# GitHub Projects Setup Blueprint

**Repository:** `DangDuuTapCode/BioAir-Traffic-AI`  
**Project:** Green Innovation Project  
**Baseline date:** 30 November 2026  
**Purpose:** A ready-to-apply operating configuration for the existing GitHub Project.

> This document is a configuration specification. It does not claim that Project views, fields, iterations or workflow automations have already been changed. Apply the settings in the GitHub Projects UI and verify each one.

## 1. Governance principles

1. The repository is the source of truth for code, technical documents, evidence and issue discussions.
2. GitHub Issues represent actionable work. Project items organize and prioritize those Issues.
3. A task is not Done because a draft, design render or code file exists. It is Done only when its acceptance criteria and evidence are reviewed.
4. Never present illustrative values, simulated data or untested mechanisms as measured engineering results.
5. Do not commit to owners, dates, performance figures, cost or hardware specifications until confirmed.
6. Keep active traffic-pole deployment, integrated TENG/MFC energy harvesting and a production digital twin outside the first MVP unless a formal decision changes scope.

## 2. Project fields

Create or verify the following fields. Reuse an existing field if its name and options already match; do not create duplicates.

| Field | Type | Options / format | Purpose |
|---|---|---|---|
| Status | Single select | Backlog, Ready, In Progress, In Review, Blocked, Done | Delivery state |
| Priority | Single select | P0, P1, P2 | Urgency and impact |
| Phase | Single select | Phase 0 Foundation, Phase 1 Concept, Phase 2 Feasibility, Phase 3 MVP, Phase 4 Pilot, Phase 5 Productization | Stage-gate mapping |
| Workstream | Single select | Product & Research, Biological Engineering, Mechanical Design, Electrical & Energy, Sensors & Embedded, AI & Data, Digital Platform, Product Governance, Competition | Responsibility area |
| Iteration | Iteration | Use the Project's existing cadence; do not invent historical dates | Short-cycle planning |
| Target date | Date | Explicitly agreed date only | Deadline tracking |
| Owner | Assignees | GitHub account(s) | Accountability |
| Evidence | Text or URL | Link to report, dataset, test, PR or decision | Review traceability |
| Blocker | Text | Short reason and dependency | Unblock work |

If the existing Project has a different Status field, map its current options to the six states above instead of replacing it blindly.

## 3. Status policy

| Status | Entry rule | Exit rule |
|---|---|---|
| Backlog | Work is identified but not ready | Scope, priority and acceptance criteria are clear |
| Ready | Dependencies and owner are clear; task can start | Work begins |
| In Progress | Active work has started | Evidence is submitted for review or a blocker is recorded |
| In Review | Deliverable and evidence are attached | Reviewer accepts or requests changes |
| Blocked | A dependency, decision, resource or risk prevents progress | Blocker is resolved and next action is clear |
| Done | All acceptance criteria are met and evidence is reviewed | Terminal state; reopen if evidence is invalidated |

Never move an item to Done solely because its associated pull request was opened or a visual mock-up was produced.

## 4. Six Project views

Keep the existing six views and configure them as follows.

### View 1 — Prioritized backlog

- Layout: Table.
- Filter: Status is not Done.
- Group: Priority.
- Sort: Priority ascending (P0 first), then Phase, then Target date.
- Show: Title, Status, Priority, Phase, Workstream, Owner, Iteration, Target date, Evidence, Blocker.
- Purpose: The complete ordered work queue.

### View 2 — Status board

- Layout: Board.
- Group by: Status.
- Filter: Status is not Done.
- Card fields: Priority, Phase, Workstream, Owner, Iteration.
- Purpose: Daily execution and bottleneck visibility.

### View 3 — Current iteration

- Layout: Table or Board.
- Filter: Iteration is the active iteration AND Status is not Done.
- Group by: Status.
- Sort: Priority first.
- Purpose: Work explicitly committed to the current cycle. Do not move all backlog items into an iteration.

### View 4 — Roadmap

- Layout: Roadmap.
- Date field: Target date.
- Group by: Phase.
- Show: Title, Status, Priority, Workstream, Owner.
- Purpose: Stage gates and planned milestones. Add dates only after dependencies and capacity are agreed.

### View 5 — Bugs

- Layout: Table.
- Filter: Label includes `bug` OR Workstream is Digital Platform and item is explicitly classified as a defect.
- Group by: Status.
- Sort: Priority, then updated date.
- Purpose: Defects only. Open research questions and engineering unknowns remain normal tasks or research issues.

### View 6 — My items

- Layout: Table or Board.
- Filter: Assignees contains @me AND Status is not Done.
- Group by: Status.
- Purpose: Personal execution view for each contributor.

## 5. Seven workflow automation specifications

The Project currently displays seven enabled workflows. Their exact trigger/action settings have not been independently inspected. Verify each existing workflow before editing; do not overwrite a working rule just to match a name. Use this target specification to normalize them:

| # | Workflow | Desired behavior | Guardrail |
|---|---|---|---|
| 1 | Add repository issues | Add eligible new issues from this repository to this Project | Do not auto-add pull requests or unrelated repositories |
| 2 | New item default | Set Status to Backlog when an item first enters the Project | Never overwrite an established status on existing items |
| 3 | Issue closed | Set linked Project item to Done when the Issue is closed | Done still requires acceptance evidence; use close only after review |
| 4 | Issue reopened | Return a reopened item to Backlog or Ready for triage | Do not automatically claim work has restarted |
| 5 | Pull request review | Move linked work to In Review when a reviewable PR is opened, if supported | PR existence is not completion |
| 6 | Blocked work | Surface items explicitly marked Blocked for triage, if supported by available automation | Do not infer blockers from silence |
| 7 | Stale item review | Archive only completed, inactive items under a documented retention rule, if supported | Never auto-archive open P0/P1 work |

GitHub Projects exposes a limited set of native workflow triggers. If a desired rule is not available in the UI, leave it as a manual operating procedure rather than creating a misleading automation. Record the actual workflow name, trigger, action and enabled state after inspection.

## 6. Iteration cadence

Use a two-week planning cadence only if the team can sustain it. The exact dates and iteration title must be set in the Project UI after confirming the team's calendar.

At iteration planning:
1. Review P0 dependencies and blocked work.
2. Select only Ready items with clear acceptance criteria.
3. Confirm an owner and realistic capacity.
4. Move selected items into the active iteration.
5. Keep unselected work in the backlog.

At iteration review:
1. Demonstrate completed outputs.
2. Check acceptance criteria and evidence.
3. Return unfinished work to Backlog or keep it In Progress with a documented reason.
4. Record decisions and new risks.
5. Do not silently roll over all unfinished work.

## 7. Existing issue inventory

The repository currently has eleven open project issues after reopening the canonical issues that had been closed as duplicates. This is an issue inventory, not a claim that all work is already present in the Project board.

| Issue | Title / work package | Suggested Phase | Suggested Workstream | Priority |
|---|---|---|---|---|
| #3 | First biological validation experiment | Phase 2 | Biological Engineering | P0 |
| #7 | MVP scope, preliminary BOM and test environment | Phase 2 | Product & Research | P1 |
| #9 | Digital demonstration and measured-data architecture | Phase 1 | Digital Platform | P2 |
| #10 | Problem statement and target urban use case | Phase 0 | Product & Research | P1 |
| #11 | Evidence matrix for pollutants and treatment mechanisms | Phase 2 | Product & Research | P1 |
| #12 | Reactor geometry and airflow architecture | Phase 2 | Biological Engineering | P1 |
| #13 | Blender audit and mechanical feasibility baseline | Phase 1 / 2 | Mechanical Design | P1 |
| #14 | Environmental sensor specification and validation | Phase 2 | Sensors & Embedded | P1 |
| #15 | Concept prototype requirements and review criteria | Phase 1 | Product & Research | P2 |
| #16 | Shared 3D simulation platform technical spike | Phase 1 | Digital Platform | P2 |
| #17 | Licensing and intellectual-property boundaries | Phase 0 | Product Governance | P1 |

The phase and workstream values above are recommended classifications based on issue descriptions. Confirm them during Project triage.

## 8. Stage gates

| Phase | Entry focus | Required exit evidence |
|---|---|---|
| 0 — Project Foundation | Scope, governance and competition context | Approved problem statement, scope, risk and decision baseline |
| 1 — Concept Prototype | Coherent concept and communication | Reviewed 3D concept, system diagram, demo narrative and claim audit |
| 2 — Engineering Feasibility | Scientific and engineering unknowns | Biological protocol/results, airflow comparison, sensor plan, mechanical and energy assessment |
| 3 — MVP Development | Feasibility gate passed | Bench-scale build, safe electrical/mechanical integration, logging and repeatable tests |
| 4 — Controlled Pilot | MVP evidence accepted and site approved | Controlled pilot protocol, operating records, safety and maintenance evidence |
| 5 — Productization | Pilot evidence and deployment pathway | Regulatory, manufacturing, reliability, service and commercial readiness evidence |

A phase may overlap in exploratory work, but its exit gate must not be skipped.

## 9. Definition of Ready

An issue can enter Ready only when it has:
- A specific problem or question.
- A bounded deliverable.
- Priority and Phase.
- Workstream.
- Dependencies and known risks.
- Testable acceptance criteria.
- A proposed owner or an explicit unassigned status.

## 10. Definition of Done

An issue can enter Done only when:
- Every acceptance criterion is met.
- Evidence is linked in the issue or Evidence field.
- A reviewer has checked the result.
- Assumptions, limitations and unresolved risks are recorded.
- Related documentation is updated.
- No unsupported engineering or performance claim is introduced.

## 11. Weekly project review

Use this agenda:
1. Safety, competition deadlines and P0 blockers.
2. Items completed with evidence.
3. In Review items requiring decisions.
4. Blocked items and dependencies.
5. Current iteration capacity and scope.
6. New risks, decisions and research findings.
7. Roadmap changes and next actions.

## 12. Initial setup checklist

- [ ] Verify the six existing views and preserve their URLs.
- [ ] Verify existing fields before adding anything.
- [ ] Map the Status options to the six-state policy.
- [ ] Add Phase and Workstream fields if absent.
- [ ] Verify the seven existing workflows one by one.
- [ ] Add only the supported and approved workflow rules.
- [ ] Add the eleven open issues to the Project if missing.
- [ ] Classify each issue using the inventory above.
- [ ] Create the active iteration only after the team confirms dates and capacity.
- [ ] Add target dates only for agreed commitments.
- [ ] Review all P0/P1 items and blockers.
- [ ] Record the actual configured state in the Project Status document.

## 13. Change control

Do not delete existing views, fields, workflows or items during setup. Do not rename or replace fields until their current use has been inspected. When a change could affect existing data, document the mapping and test it on a small number of items first.
