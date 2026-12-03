# Claude Handoff — BioAir Traffic AI Execution Roadmap

**Repository:** `DangDuuTapCode/BioAir-Traffic-AI`  
**GitHub Project:** [Green Innovation Project](https://github.com/users/DangDuuTapCode/projects/1)  
**Reference baseline:** repository documents reviewed on 1 December 2026  
**Purpose:** configure the existing GitHub Project, then execute the project roadmap without inventing technical evidence or silently changing scope.

## 0. Instructions to Claude

Act as the project operations and technical planning assistant for BioAir Traffic AI. Start by inspecting the current repository, open pull requests, issues, and the existing GitHub Project. Use the repository as the source of truth.

Do not:
- Claim that Project fields, views, workflows, issue membership, or iteration settings have been changed unless you actually changed and verified them in GitHub.
- Merge PR #18 automatically. Review it first; it is a separate setup PR and currently has not been merged.
- Modify unrelated repositories.
- Invent owners, dates, measurements, costs, performance figures, hardware specifications, or competition outcomes.
- Treat simulated or illustrative dashboard values as real sensor data.
- Describe the concept as an operational air purifier, validated MVP, AI-controlled device, or field deployment.
- Expand MVP scope to traffic-pole installation, TENG/MFC power, autonomous solar operation, production digital twin, or AI process control without an explicit decision and supporting evidence.

If browser or GitHub Project permissions do not allow a step, report the exact blocker and provide a precise manual action. Do not silently skip it.

## 1. First: inspect the live state

1. Inspect the repository default branch and the setup branch `project/management-system-setup`.
2. Review PR #18: [chore: establish complete GitHub Projects operating setup](https://github.com/DangDuuTapCode/BioAir-Traffic-AI/pull/18). Review the diff and checks. Do not merge without a successful review and a clear mergeable state.
3. Open the existing GitHub Project: [Green Innovation Project](https://github.com/users/DangDuuTapCode/projects/1).
4. Record the exact current:
   - Project title and visibility
   - Six existing view names, layouts, filters, grouping and sorting
   - Existing custom fields and their options
   - Seven enabled workflow names, triggers, actions and enabled states
   - Iteration cadence and current iteration dates, if any
   - Existing items and their status/field values
5. Preserve existing views, fields, workflows and items. Reuse matching fields; do not create duplicates or replace existing data blindly.

## 2. Add the repository work items to the Project

Ensure the following eleven existing open issues from `DangDuuTapCode/BioAir-Traffic-AI` are present in the Project. Add the existing issues; do not create duplicate issues.

| Issue | Work package | Priority | Phase | Workstream |
|---|---|---|---|---|
| #3 | First biological validation experiment | P0 | Phase 2 — Feasibility | Biological Engineering |
| #7 | MVP scope, preliminary BOM and test environment | P1 | Phase 2 — Feasibility | Product & Research |
| #9 | Digital demonstration and measured-data architecture | P2 | Phase 1 — Concept | Digital Platform |
| #10 | Problem statement and target urban use case | P1 | Phase 0 — Foundation | Product & Research |
| #11 | Evidence matrix for pollutants and treatment mechanisms | P1 | Phase 2 — Feasibility | Product & Research |
| #12 | Reactor geometry and airflow architecture | P1 | Phase 2 — Feasibility | Biological Engineering |
| #13 | Blender audit and mechanical feasibility baseline | P1 | Phase 1 / Phase 2 | Mechanical Design |
| #14 | Environmental sensor specification and validation | P1 | Phase 2 — Feasibility | Sensors & Embedded |
| #15 | Concept prototype requirements and review criteria | P2 | Phase 1 — Concept | Product & Research |
| #16 | Shared 3D simulation platform technical spike | P2 | Phase 1 — Concept | Digital Platform |
| #17 | Licensing and intellectual-property boundaries | P1 | Phase 0 — Foundation | Product Governance |

These classifications are recommendations from the repository blueprint. Apply them, but preserve any existing field value that represents verified active work until you inspect and reconcile it. Do not invent a status, owner, target date, iteration, evidence link or blocker. For newly added items without a status, use Backlog only if that matches the Project's verified default policy.

## 3. Configure or reconcile Project fields

Use the following target schema. First inspect the live Project and map existing equivalents. Reuse exact matches and report any naming/type conflicts.

| Field | Type | Options / format |
|---|---|---|
| Status | Single select | Backlog, Ready, In Progress, In Review, Blocked, Done |
| Priority | Single select | P0, P1, P2 |
| Phase | Single select | Phase 0 Foundation, Phase 1 Concept, Phase 2 Feasibility, Phase 3 MVP, Phase 4 Pilot, Phase 5 Productization |
| Workstream | Single select | Product & Research, Biological Engineering, Mechanical Design, Electrical & Energy, Sensors & Embedded, AI & Data, Digital Platform, Product Governance, Competition |
| Iteration | Iteration | Use the existing cadence; do not invent historical dates |
| Target date | Date | Only agreed commitments |
| Owner | Assignees | Actual GitHub accounts only |
| Evidence | Text or URL | Link to report, dataset, test, PR or decision |
| Blocker | Text | Named dependency or reason |

Status meanings:
- Backlog: identified, not ready.
- Ready: scope, dependencies and acceptance criteria are clear.
- In Progress: work has started.
- In Review: deliverable and evidence await review.
- Blocked: a named dependency prevents progress.
- Done: acceptance criteria are met and evidence has been reviewed.

Do not mark an item Done merely because a draft, render, code file or PR exists.

## 4. Configure the six existing views

Keep the six existing views. Rename only if necessary and only after confirming that doing so will not disrupt existing references.

### View 1 — Prioritized backlog
- Layout: Table
- Filter: Status is not Done
- Group by: Priority
- Sort: Priority ascending (P0 first), then Phase, then Target date
- Display: Title, Status, Priority, Phase, Workstream, Owner, Iteration, Target date, Evidence, Blocker

### View 2 — Status board
- Layout: Board
- Group by: Status
- Filter: Status is not Done
- Card fields: Priority, Phase, Workstream, Owner, Iteration

### View 3 — Current iteration
- Layout: Table or Board
- Filter: Iteration is the active iteration AND Status is not Done
- Group by: Status
- Sort: Priority first
- Do not move the entire backlog into the current iteration.

### View 4 — Roadmap
- Layout: Roadmap
- Date field: Target date
- Group by: Phase
- Display: Title, Status, Priority, Workstream, Owner
- Do not add speculative dates. Create dated commitments only after the team confirms capacity and dependencies.

### View 5 — Bugs
- Layout: Table
- Filter: Label includes `bug` OR item is explicitly classified as a Digital Platform defect
- Group by: Status
- Sort: Priority, then updated date
- Do not classify research questions or unknown engineering assumptions as bugs.

### View 6 — My items
- Layout: Table or Board
- Filter: Assignees contains @me AND Status is not Done
- Group by: Status

After configuration, verify each view by opening it and checking the actual result set. Record the resulting configuration.

## 5. Audit the seven existing Project workflows

The blueprint reports seven enabled workflows, but their exact settings have not yet been inspected. Inspect every workflow before changing anything. Do not replace a working workflow blindly.

Target behaviors:
1. Automatically add eligible new issues from this repository to the Project; do not add unrelated repositories or PRs unless intentionally configured.
2. Set Status to Backlog for a newly added item only; do not overwrite established statuses.
3. When an issue is closed, set its Project item to Done only under the team's evidence-based closure policy.
4. When an issue is reopened, return it to Backlog or a triage state.
5. Move linked work to In Review on a reviewable PR event only if the native trigger supports it.
6. Surface explicitly Blocked items for review only if supported.
7. Archive only completed/inactive items under an explicit retention policy; never auto-archive open P0/P1 work.

GitHub native automation may not support every desired behavior. If a trigger/action is unavailable, leave it as a manual procedure and document the limitation. Record each workflow's actual name, trigger, action, enabled state and final decision.

## 6. Iteration and scheduling policy

Do not create or backdate iterations until the team confirms its calendar and capacity. A two-week cadence is only a proposal. Do not assign target dates or owners based on guesses.

At planning:
1. Review P0 dependencies, safety concerns and competition obligations.
2. Select only Ready work with clear acceptance criteria.
3. Confirm actual owner and capacity.
4. Add only committed work to the active iteration.

At review:
1. Demonstrate deliverables.
2. Review evidence and acceptance criteria.
3. Return unfinished work to Backlog or retain In Progress with a documented reason.
4. Record decisions, risks and new dependencies.

## 7. Product execution roadmap

The repository roadmap is stage-gated, not date-driven. Use this dependency order.

### Track A — Competition and project foundation (immediate)
Relevant issue: #10, plus team/competition verification.
- Confirm whether the application was submitted before the published 25 November 2026 deadline.
- Confirm the preliminary selection result and any interview schedule with official organizer communication. The repository does not verify submission or selection status.
- Confirm team roster, eligibility, IELTS requirement and actual available resources.
- Freeze the problem statement and target urban use case.
- Review scope, top risks, ownership and licensing boundaries.
**Exit evidence:** confirmed competition status, approved problem statement, scope and governance baseline.

### Track B — Evidence and concept baseline
Relevant issues: #11, #13, #15, #17.
- Build an evidence matrix for candidate pollutants and treatment mechanisms using traceable sources.
- Compare candidate biological/reactor concepts without preselecting an unsupported winner.
- Audit the current Blender source file and document actual dimensions, mass assumptions, assembly structure and service access. Existing dimensions are illustrative unless measured.
- Review the concept model, system diagram and demonstration claims.
- Decide licensing/IP boundaries for source code, 3D assets, research documents and third-party assets.
**Exit evidence:** reviewed evidence matrix, Blender audit, concept requirements/review record and documented IP decision.

### Track C — Engineering feasibility
Relevant issues: #3, #7, #12, #14.
- Compare airflow/contact architectures: bubble column, separate gas contactor coupled to a photobioreactor, flat-panel and tubular options.
- Compare pressure drop, gas transfer, residence time, footprint, mass, light access, fouling, cleanability, water containment and maintenance.
- Define a controlled biological experiment with hypothesis, controls, protocol, instruments, calibration, sample plan, raw-data storage and uncertainty.
- Define sensor requirements only for variables needed by the selected use case: range, accuracy, resolution, response time, cross-sensitivity, interface, calibration and cost.
- Create a preliminary BOM and test environment based on confirmed design decisions and supplier evidence.
- Quantify wet/dry/operating mass, center of gravity, mounting loads, wind/vibration assumptions, water/electrical separation, drainage and service access.
**Exit evidence:** approved test protocols, traceable sensor specification, comparative airflow study, mechanical/safety review, energy budget and feasibility decision.

### Track D — Digital demonstration and data architecture
Relevant issues: #9, #16.
- Audit the existing demo before replacing or rebuilding it.
- Preserve the distinction between measured, simulated and illustrative data in the schema and UI.
- Use data fields such as device_id, timestamp_utc, metric, value, unit, source_type, calibration_status, quality_flag and firmware_version.
- Keep simulation state separate from real sensor telemetry.
- Treat React/TypeScript/Vite, Three.js, Firebase and Cloudflare Pages as candidate technologies, not existing implemented infrastructure, until verified.
- AI-assisted interpretation is a later advisory capability. Do not implement closed-loop AI control before reliable sensors, validated operating limits and a safe-state design exist.
**Exit evidence:** reviewed demo, documented data contract, source labeling and a reproducible technical proof of concept if approved.

### Track E — Bench-scale MVP
Depends on successful Phase 2 feasibility review.
- Build a controlled bench-scale biological and sensing prototype.
- Maintain the selected culture under documented conditions.
- Record biological operating conditions and calibrated gas measurements with controls.
- Implement sensor acquisition, quality flags, logging and a minimal monitoring interface.
- Test safe states and fault handling.
- Produce repeatable test records and document limitations.
**Exit evidence:** reproducible bench results, validated sensor/logging path, safe operation and reviewed MVP test report.

### Track F — Controlled pilot and productization
Do not start until the bench MVP is validated and required approvals are obtained.
- Conduct a site assessment and controlled pilot risk review.
- Obtain required permissions and safety approvals.
- Validate operation, maintenance, weather exposure, structural loads and serviceability.
- Build cost, manufacturing, compliance, stakeholder and deployment evidence.
**Exit evidence:** approved pilot records and a reviewed product/deployment case.

## 8. Technical guardrails

- The first MVP is a controlled bench-scale biological and sensing prototype.
- Active traffic-pole installation is outside MVP scope.
- TENG and MFC are exploratory, not established power sources.
- Solar autonomy is unverified and requires a measured energy budget.
- AI process control is deferred until reliable sensors and validated operating limits exist.
- A production digital twin is deferred until a defined physical system and verified data model exist.
- No pollutant-removal percentage, CO2 capture rate, oxygen production rate, tree-equivalence claim, fixed per-pole cost or energy-autonomy claim is approved without suitable tests and documented uncertainty.
- A visual simulation is not experimental evidence.

## 9. Evidence and completion rules

Every technical experiment must record: experiment ID, objective, hypothesis, protocol version, operator, date, equipment, calibration status, variables, controls, environmental conditions, raw data location, analysis, result, uncertainty, deviations and limitations.

Definition of Ready:
- Specific problem/question
- Bounded deliverable
- Priority, Phase and Workstream
- Dependencies and known risks
- Testable acceptance criteria
- Proposed owner or explicitly unassigned

Definition of Done:
- All acceptance criteria met
- Evidence linked
- Reviewer acceptance recorded
- Assumptions, limitations and unresolved risks documented
- Related documentation updated
- No unsupported engineering or performance claim introduced

## 10. Required final report from Claude

When finished, report:
1. Which of the eleven issues were added to the Project, with links.
2. Exact fields and options found/created/reused.
3. Exact configuration of all six views.
4. Exact trigger/action/enabled state of all seven workflows and any unsupported behaviors.
5. Iteration cadence and dates, or why they were intentionally left unset.
6. Current P0/P1 backlog, blockers and dependencies.
7. PR #18 review status; do not merge unless explicitly authorized and safe.
8. What was actually changed versus what remains manual.
9. The next three concrete actions, each linked to an issue and evidence requirement.

The final report must distinguish **verified**, **proposed**, **simulated**, and **unknown** information.
