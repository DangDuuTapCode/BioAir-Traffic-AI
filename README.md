# BioAir Traffic AI

**An urban air-quality monitoring and bio-inspired environmental technology concept, supported by an interactive 3D simulation platform.**

BioAir Traffic AI is a student-led innovation project exploring how bio-inspired air-treatment concepts, environmental sensing, smart-city infrastructure and digital visualization could work together to address urban air-quality challenges.

The project is being developed in the context of **P-Innovation 2027 at the Posts and Telecommunications Institute of Technology (PTIT)**. Its long-term direction is a research-backed, testable product. The current work is at the concept and prototype-planning stage; it is not yet a validated air-purification product or deployed monitoring network.

## Project overview

| Attribute | Current definition |
|---|---|
| Domain | Environmental technology, urban air quality, IoT and 3D simulation |
| Competition context | P-Innovation 2027, PTIT |
| Current stage | Concept development and visual prototype preparation |
| Product ambition | A testable environmental monitoring and bio-inspired air-treatment system |
| Status | [Project status](docs/PROJECT_STATUS.md) |
| Roadmap | [Product roadmap](docs/PRODUCT_ROADMAP.md) |

## Problem being explored

Urban traffic corridors concentrate emissions and expose people to changing outdoor air conditions. BioAir Traffic AI investigates whether a modular environmental system could combine local air-quality measurement, a carefully engineered air-treatment module and a digital layer that makes environmental conditions easier to understand.

The project does not assume that a visual concept proves pollutant removal. Each proposed treatment mechanism must be supported by credible research and measured experiments before performance claims are made.

## Product direction

| System layer | Intended role | Validation required |
|---|---|---|
| Physical environmental module | Explore a compact, serviceable bio-inspired air-treatment concept | Airflow, contact time, pollutant-specific removal, safety, maintenance and structural feasibility |
| Sensing and embedded system | Measure selected environmental parameters and report device status | Sensor selection, calibration, placement, reliability and data quality |
| Digital platform | Present measurements and clearly labelled simulation data through a 3D urban interface | Data provenance, synchronization, usability and separation of real versus simulated data |

The exact biological process, reactor geometry, airflow architecture, sensor set and deployment configuration remain engineering decisions.

## Current development status

**Current phase: Project Foundation and Concept Prototype preparation.**

The GitHub repository has been initialized. The project charter, status baseline, roadmap, technical architecture direction, risk register and contribution process are being documented. A previous Blender concept scene has been explored in project discussions, but its dimensions and engineering performance are illustrative until independently checked.

There is no verified MVP, field deployment, validated purification result or live sensor network at this stage.

## Roadmap

| Phase | Outcome | Exit condition |
|---|---|---|
| 0. Foundation | Defined problem, scope, ownership and evidence standards | Project charter and initial work plan reviewed |
| 1. Concept prototype | Clear visual and interactive explanation of the proposed system | Prototype communicates the concept without implying unverified performance |
| 2. Engineering feasibility | Research-backed architecture and test plans | Critical technical risks have testable answers |
| 3. MVP development | Limited, measurable prototype integrating selected hardware and software | Functional tests and documented measurements completed |
| 4. Controlled pilot | Evaluation in a controlled and appropriately authorized setting | Safety, reliability and performance evidence reviewed |
| 5. Productization | Maintainable design, operating model and commercialization case | Product, regulatory, operational and business requirements assessed |

## Technology direction

The current planning direction is to use Blender for 3D asset development and export, a web-based 3D frontend for visualization, and a separately designed data layer for simulation and future sensor integration. Candidate technologies include React, TypeScript, Vite and Three.js for the web experience, with a managed realtime database considered for shared simulation state.

These are proposed choices, not a completed or deployed stack. Final selection will follow a technical proof of concept and documented architecture decision.

## Evidence and integrity policy

All measurements must identify their source, timestamp, units, calibration status and whether they are real, simulated or manually entered. Simulated values must never be presented as live sensor readings.

No pollutant-removal percentage, health benefit, energy-autonomy claim, cost estimate, deployment readiness or equivalence to trees will be published as a project result without a reproducible method and supporting evidence.

## Repository structure

The repository currently contains project documentation and governance. Implementation directories will be added when the corresponding work is ready. Empty folders and speculative code scaffolding are intentionally avoided.

## Competition context

P-Innovation 2027 is organized by PTIT and its Innovation and Entrepreneurship Center. The published program describes a student innovation and startup competition with stages from selection and interview to incubation, MVP completion, semifinal and final.

Official information: [P-Innovation 2027 – PTIT IEC](https://iec.ptit.edu.vn/p-innovation-2027-chinh-thuc-khoi-dong-tiep-noi-hanh-trinh-doi-moi-sang-tao/).

The published registration deadline is 25 November 2026. The team must verify whether its application was submitted and whether updated instructions have been announced. This repository does not imply that the team has passed any selection round.

## License

The repository currently contains an MIT License. Before distributing physical designs, 3D assets, datasets, branding or third-party materials, the project will define ownership and licensing boundaries for each asset class. The presence of an MIT license file should not be interpreted as permission to redistribute third-party materials.

---

**BioAir Traffic AI is a research-led innovation project. The goal is not to make the strongest claim; it is to build the strongest evidence.**
