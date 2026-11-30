# GitHub Project Board Configuration

**Recommended project title:** BioAir Traffic AI — Product Development  
**Project owner:** Project Lead  
**Purpose:** One source of truth for scope, execution, risks, milestones and evidence.

This document defines the board configuration. The connected GitHub integration currently supports repository files and Issues but does not expose GitHub Projects v2 create/update operations. Therefore this is the approved configuration specification; it is not a claim that the Project board has already been created.

## Status field

Use one single-select field named Status.

| Status | Meaning | Entry rule |
|---|---|---|
| Backlog | Approved work not yet scheduled | Scope is understood, but no commitment to start |
| Ready | Work can begin | Owner, acceptance criteria and dependencies are clear |
| In Progress | Active execution | Work has started and has a named owner |
| In Review | Deliverable awaits review | Evidence is attached and acceptance criteria appear met |
| Blocked | Work cannot proceed | A blocker and responsible resolver are recorded |
| Done | Accepted and complete | Reviewer confirms evidence and acceptance criteria |

Do not use Done as a synonym for submitted, drafted or visually complete.

## Custom fields

| Field | Type | Purpose |
|---|---|---|
| Priority | Single select: P0, P1, P2, P3 | Order work by urgency and impact |
| Phase | Single select: Foundation, Concept, Feasibility, MVP, Pilot, Productization | Connect work to the product lifecycle |
| Workstream | Single select | Identify accountable discipline |
| Start date | Date | Actual or planned start |
| Target date | Date | Agreed due date |
| Estimate | Number | Relative effort, not a promise |
| Evidence | URL | Link to test report, research, design or accepted artifact |
| Risk level | Single select: Critical, High, Medium, Low | Surface safety and feasibility exposure |

Workstream options are Product and Research; Biological Engineering; Mechanical and Industrial Design; IoT and Embedded Systems; Digital Platform and Simulation; Validation, Safety and Operations; Business and Competition.

## Recommended views

| View | Layout | Filter or grouping | Purpose |
|---|---|---|---|
| Executive Overview | Table | All active items, grouped by Phase | Project health, priorities and accountability |
| Delivery Board | Board | Group by Status | Daily execution |
| Roadmap | Roadmap | Start date and Target date, grouped by Phase | Milestones and dependencies |
| Priority Queue | Table | Exclude Done, sort Priority then Target date | Next work to pull |
| Workstream Portfolio | Board or Table | Group by Workstream | Balance workload across disciplines |
| Risks and Decisions | Table | Risk level is Critical or High, plus decision tasks | Review unresolved exposure |
| Competition Readiness | Table | Phase and Workstream filtered to Business and Competition | Registration, interview, pitch and submission readiness |

Avoid creating many decorative views. Each view must support a recurring management decision.

## Issue standards

Every issue must contain an objective, context, expected deliverable, acceptance criteria, dependencies and evidence location. Use one issue for one reviewable outcome. Avoid broad tasks such as “finish hardware” or “make the AI”.

Use title prefixes only for priority and a concise action. Keep the issue body in structured sections and use acceptance-criteria tables where useful.

## Definition of Ready

An issue is Ready only when the outcome is unambiguous, acceptance criteria are testable, dependencies are identified, a responsible owner is assigned and required inputs are available.

## Definition of Done

An issue is Done only when the deliverable exists, acceptance criteria are satisfied, relevant tests or reviews are complete, evidence is linked and documentation is updated. Safety-critical work requires explicit review rather than self-declared completion.

## Weekly operating rhythm

The Project Lead reviews the Priority Queue and Blocked items at the start of each week. Workstream owners update status and evidence before the review. At the end of the week, completed outcomes are checked against acceptance criteria, risks are reassessed and the next Ready items are selected.

## Initial board policy

The current project should begin with a small, prioritized backlog. Do not assign artificial due dates or estimates before the team confirms capacity. Do not mark previous concept work Done until its source files and evidence have been reviewed.
