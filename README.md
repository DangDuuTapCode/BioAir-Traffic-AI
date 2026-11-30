# BioAir Traffic AI

**An AI-assisted, microalgae-based urban air-quality treatment concept for smart traffic infrastructure.**

BioAir Traffic AI is a student-led environmental innovation project exploring how biological air-treatment modules, environmental sensing, and intelligent monitoring could be integrated with existing urban traffic infrastructure. The concept places a modular system around traffic-signal poles to investigate a space-efficient approach that does not occupy additional sidewalk area.

The project combines microalgae-based biological research using *Chlorella*, sensor-driven environmental monitoring, and an interactive digital platform for visualization and simulation. Photocatalytic treatment and alternative energy harvesting remain research directions until performance, safety, integration requirements, and energy budgets are tested.

## Project status

**Current stage: concept development and 3D proof-of-concept preparation.**

The project has an established concept, a preliminary system architecture, and an existing Blender assembly scene reported to contain approximately 120 model objects. The 3D model remains under design review. Its dimensions are illustrative unless explicitly identified as measured or verified.

The current prototype communicates the concept. It is not an operational air-purification product and does not demonstrate measured pollutant-removal performance.

## Problem and opportunity

Urban traffic corridors concentrate emissions and expose pedestrians, commuters, and nearby communities to air pollution. Monitoring can describe local conditions, but monitoring alone does not reduce pollutant exposure. BioAir investigates whether a compact, maintainable biological treatment module could complement urban environmental monitoring infrastructure.

The project does not assume that a traffic-pole installation is automatically safe or effective. Airflow, biological performance, structural loading, maintenance, electrical safety, weather resistance, and deployment permissions must be assessed before real-world installation.

## Proposed system architecture

| Subsystem | Current concept | Validation required |
|---|---|---|
| Biological treatment | Microalgae, initially *Chlorella vulgaris*, in a modular photobioreactor | Strain suitability, culture stability, gas transfer and measurable CO2 uptake |
| Air handling | A controlled path bringing air into contact with the biological system | Contact method, airflow, pressure drop, residence time and contamination control |
| Environmental sensing | Sensors for selected air-quality and operating parameters | Sensor selection, calibration, cross-sensitivity and data quality |
| Intelligent control | Monitoring and rule-based control, with AI-assisted analysis as a later capability | Control requirements, safe limits and reproducible evaluation |
| Digital platform | Dashboard and interactive 3D visualization | Data provenance and separation of live, simulated and illustrative values |
| Energy | Initial low-voltage power architecture; solar, TENG and MFC are research options | Measured energy budget, generation and storage feasibility |
| Urban mounting | Modular enclosure concept around a traffic-signal pole; preliminary 2.5 m reference | Pole compatibility, load path, wind, vibration, access and approvals |

## Development principles

**Evidence before claims.** No pollutant-removal rate, energy autonomy, cost target, tree-equivalence claim, or field effectiveness is treated as proven without a documented test and traceable data.

**Prototype before deployment.** The team will validate biological performance and sensing independently before attempting an integrated urban-scale module.

**Safety and maintainability by design.** Water, electrical components, outdoor exposure, structural loads, service access, and biological containment are first-class engineering requirements.

**Transparent data.** Every dashboard value must be identified as measured, simulated, or illustrative. Simulated data must never be presented as live sensor measurements.

**Modular development.** Biological, sensing, control, digital, and mechanical subsystems should be developed and tested independently before integration.

## Product development roadmap

| Phase | Objective | Exit evidence |
|---|---|---|
| 0. Project Foundation | Establish scope, requirements, owners, risks and decisions | Approved project baseline and prioritized backlog |
| 1. Concept Prototype | Communicate the concept through a reviewed 3D model | Approved concept model, architecture diagram and honest demonstration |
| 2. Engineering Feasibility | Test biological, airflow, sensing, power, structural and safety assumptions | Bench-test records, calculations and feasibility decision |
| 3. MVP Development | Build a controlled biological and sensing prototype | Reproducible measurements, control loop and test report |
| 4. Controlled Pilot | Evaluate an integrated module in an approved environment | Pilot protocol, safety approval, operating data and maintenance record |
| 5. Productization | Assess manufacturing, deployment, business model and compliance | Validated requirements, cost model and deployment plan |

The project is currently positioned between Phase 0 and Phase 1. The existence of a concept and Blender scene does not mean engineering feasibility or MVP development is complete.

## Repository structure

| Path | Purpose |
|---|---|
| docs/PROJECT_CHARTER.md | Project purpose, scope and governance |
| docs/TECHNICAL_ARCHITECTURE.md | Proposed physical, sensing and digital system boundaries |
| docs/RISK_REGISTER.md | Project risk ratings, owners and mitigations |
| docs/PROJECT_OPERATING_MODEL.md | Governance, workflow states, review cadence and board configuration |
| docs/PROJECT_STATUS.md | Verified progress, blockers and next actions |
| docs/PRODUCT_REQUIREMENTS.md | Product requirements and acceptance criteria |
| docs/TECHNICAL_VALIDATION.md | Scientific and engineering validation plan |
| docs/ROADMAP.md | Phases, milestones and stage gates |
| docs/DECISION_LOG.md | Architecture decisions and rationale |
| docs/RESEARCH_MATRIX.md | Scientific evidence and research questions |
| docs/RISK_REGISTER.md | Project risks, mitigation and owners |
| docs/PROJECT_OPERATING_MODEL.md | Governance, workflow and GitHub Projects configuration |
| docs/COMPETITION/P-INNOVATION-2027.md | Competition context and preparation |
| prototype/3d-model/ | Blender source files, exports and model documentation |
| prototype/web-demo/ | Interactive web demonstration |
| research-data/ | Research references, raw data and experiment records |
| hardware/ | Electronics, sensors and embedded systems |
| software/ | Digital platform, backend, frontend and simulation |

Directories will be populated as deliverables are created. Their appearance in the roadmap does not imply implementation is complete.

## Competition context

BioAir Traffic AI is being developed in the context of PTIT's P-Innovation 2027 student innovation and startup competition. Published eligibility, timeline and evaluation information is summarized in the [competition brief](docs/COMPETITION/P-INNOVATION-2027.md). The organizer's latest communication takes precedence.

## Claims and evidence policy

The project currently makes no verified claim that the proposed system can purify a defined volume of ambient air, remove a specified percentage of PM2.5 or CO2, operate continuously without external energy, replace a specified number of trees, or be manufactured for a fixed per-pole cost. Such claims require a defined test method, calibrated instruments, baseline comparison, repeatable trials, and documented uncertainty.

## Project information

| Field | Value |
|---|---|
| Project | BioAir Traffic AI |
| Category | Environmental technology, microalgae biotechnology, AI, IoT and smart-city infrastructure |
| Institution context | Posts and Telecommunications Institute of Technology (PTIT) |
| Competition | P-Innovation 2027 |
| Repository | [DangDuuTapCode/BioAir-Traffic-AI](https://github.com/DangDuuTapCode/BioAir-Traffic-AI) |
| Current maturity | Concept development and 3D proof-of-concept preparation |

---

*BioAir Traffic AI is a research and innovation project in development. Proposed performance, cost, deployment, and energy claims remain subject to validation.*
