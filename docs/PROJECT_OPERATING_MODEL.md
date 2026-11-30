# Project Operating Model

## 1. Governance

The project lead is accountable for product scope, priorities, delivery cadence, risk escalation and technical decision records. Workstream owners are accountable for deliverables and evidence. The team must not mark a task Done solely because a draft, model or code artifact exists.

## 2. Issue priority

| Priority | Meaning | Response |
|---|---|---|
| P0 | Critical gate, safety, competition deadline or decision blocking several workstreams | Address immediately; review at each project check-in |
| P1 | High-value work needed for the next phase gate | Schedule after P0 dependencies |
| P2 | Important improvement that does not block the current gate | Keep visible in the backlog; do not displace P0/P1 work |

## 3. Workflow states

| State | Entry condition | Exit condition |
|---|---|---|
| Backlog | Work is identified but not ready | Scope, priority and acceptance criteria are understood |
| Ready | Dependencies and owner are clear | Work begins |
| In Progress | An owner is actively working | Deliverable is submitted for review or blocked |
| In Review | Deliverable and evidence are available | Reviewer accepts or requests changes |
| Blocked | A named dependency, risk or decision prevents progress | Blocker is resolved and recorded |
| Done | Acceptance criteria are met and evidence is linked | Remains complete unless evidence is invalidated |

## 4. Required issue structure

Every issue should state the objective, context, expected deliverable, acceptance criteria, workstream, owner, dependencies and evidence location. Technical work should link to the relevant requirement, risk or decision record.

## 5. Recommended GitHub Project configuration

**Project name:** BioAir Traffic AI — Product Development

**Recommended views:**

| View | Layout | Purpose |
|---|---|---|
| Executive Overview | Table | Priority, status, owner, milestone and blocked work |
| Delivery Board | Board grouped by Status | Day-to-day task execution |
| Roadmap | Roadmap | Phase gates and target dates |
| Research and Validation | Table | Evidence tasks, experiment status and review |
| Risks and Decisions | Table | Risk exposure and unresolved architecture decisions |
| My Work | Table | Tasks assigned to each contributor |

**Recommended fields:**

| Field | Type | Values or format |
|---|---|---|
| Status | Single select | Backlog, Ready, In Progress, In Review, Blocked, Done |
| Priority | Single select | P0, P1, P2 |
| Workstream | Single select | Product, Biology, Mechanical, IoT, Digital, Validation, Business |
| Phase | Single select | Foundation, Concept, Feasibility, MVP, Pilot, Productization |
| Owner | Assignees | GitHub account |
| Target date | Date | YYYY-MM-DD |
| Evidence link | Text or URL | Issue, document, dataset or commit |
| Estimate | Number | Team-agreed effort unit |

## 6. Review cadence

The project lead conducts a weekly review of progress, blockers, risks and the next milestone. A phase-gate review is required before moving from concept to feasibility, feasibility to MVP, MVP to pilot, and pilot to productization.

## 7. Definition of ready

A task is Ready when its objective, output, acceptance criteria, priority, workstream and dependencies are clear. An owner should be assigned before work starts.

## 8. Definition of done

A task is Done when the deliverable meets its acceptance criteria, source files are committed, evidence is linked, limitations are documented, and a reviewer has accepted the result.

## 9. Change control

Changes to the target pollutant, biological mechanism, airflow architecture, installation concept, MVP boundary, safety requirements or licensing strategy require a decision-log entry. The project lead records the rationale and consequences before the change is treated as approved.
