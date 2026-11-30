# Project Status

**As of:** 30 November 2026  
**Overall status:** Project foundation established; concept development remains in progress  
**Current phase:** Phase 0 — Project Foundation, with Phase 1 — Concept Prototype work underway

## Verified repository state

| Item | Verified state |
|---|---|
| Repository | Public: DangDuuTapCode/BioAir-Traffic-AI |
| Default branch | main |
| README | Expanded project overview committed |
| Project documentation | Charter, status, requirements, technical validation, roadmap, decision log, competition brief, research matrix, risk register and operating model committed |
| LICENSE | MIT License exists; scope of coverage requires review |
| GitHub Issues | 11 open work items after reopening canonical issues #12–#14 |
| Application source code | No application source files verified in the repository |
| GitHub Projects board | Existing Project page observed with six views; seven enabled workflows reported. Exact field and automation settings still require UI inspection |

## Prior work reported in project discussions

| Work area | Reported progress | Verification status |
|---|---|---|
| Concept design | Blender assembly and exploded-scene concept discussed | Requires current file review |
| 3D assets | Blender package and GLB export discussed | Not present in this repository at baseline |
| Mechanical design | Modular components and mounting concept explored | Not structurally validated |
| Digital platform | React, TypeScript, Vite, Three.js and realtime state proposed | Proposal only |
| Hosting | Cloudflare Pages proposed | Not deployed |
| Data layer | Firebase Realtime Database and Authentication proposed | Not configured |
| Simulation | Mock environmental data proposed | Not verified as sensor data |

## Current blockers

| Priority | Blocker | Required evidence |
|---|---|---|
| Critical | P-Innovation application and selection status not confirmed | Submission confirmation and official organizer communication |
| Critical | Problem statement and target use case not frozen | Research-backed problem statement |
| Critical | Treatment mechanism not selected | Comparative evidence matrix |
| Critical | Airflow path undefined | System schematic and airflow test concept |
| High | Reactor mass and geometry concern | Mass budget and alternative geometry study |
| High | Mounting and wind loads unverified | Load path, assumptions and structural review |
| High | Sensor requirements undefined | Sensor shortlist and validation protocol |
| High | License scope may not match intended ownership of code, 3D assets and research documents | Explicit licensing decision |

## Immediate execution priorities

First confirm competition eligibility, application and selection status. Next freeze the problem statement and target urban use case, then build the evidence matrix for target pollutants and treatment mechanisms. Only after the evidence review should the team lock the first biological experiment and airflow architecture. In parallel, audit the current Blender files without overwriting the main project.

Any web demonstration using mock data must label it as simulated. TENG, MFC and solar autonomy remain exploratory. Active traffic-pole installation remains outside the MVP until structural, electrical, safety and permission requirements are resolved.

## Status policy

Done requires acceptance criteria and evidence. In Progress means work has started but is incomplete. Blocked requires a named dependency. Backlog means approved work not yet started. Update this file whenever a material status change occurs.


## Project management setup update — 30 November 2026

A dedicated setup branch, `project/management-system-setup`, has been created. It contains:
- `docs/PROJECT_SETUP_BLUEPRINT.md`: proposed fields, status policy, six-view configuration, seven workflow specifications, iteration policy, issue inventory, stage gates and review checklists.
- `.github/ISSUE_TEMPLATE/task.yml`: structured task intake.
- `.github/ISSUE_TEMPLATE/research.yml`: evidence-based research intake.
- `.github/ISSUE_TEMPLATE/bug.yml`: reproducible defect intake.

Canonical issues #12, #13 and #14 were reopened because duplicate issues #4, #5 and #6 explicitly identify them as the canonical work items. The repository now has eleven open project issues.

**Not yet applied:** GitHub Project custom-field changes, view filters/grouping, iteration dates and workflow automation edits. The available GitHub connection in this session does not expose Project-board mutation operations. Do not claim these settings are configured until they are verified in the Project UI.

**Next gate:** review the setup branch and merge it when accepted, then apply the Project UI configuration from the blueprint and record the actual settings.
