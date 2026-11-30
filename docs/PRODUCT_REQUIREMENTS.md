# Product Requirements

## Purpose

This is the initial requirements baseline for BioAir Traffic AI. Requirements remain provisional until reviewed against research, stakeholder needs and feasibility tests. The current project is a concept, not a validated air-purification device.

## Product definition

A proposed modular biological air-treatment and environmental-monitoring platform for urban traffic environments. The concept includes biological treatment, air handling, environmental sensing, embedded control, a digital interface, mechanical packaging and power.

## User and stakeholder needs

| ID | Need | Verification |
|---|---|---|
| UN-01 | Understand local environmental conditions | Calibrated sensor data and traceable provenance |
| UN-02 | Understand system operating state | Clear status and fault reporting |
| UN-03 | Service modules safely | Maintenance task analysis and access inspection |
| UN-04 | Distinguish measurements from simulated data | UI and data-source labeling review |
| UN-05 | Avoid obstructing pedestrian circulation | Site-specific layout assessment |

## Functional requirements

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-01 | Acquire selected environmental measurements | Must | Timestamped readings include sensor identity and units |
| FR-02 | Expose sensor health and data quality | Must | Missing, stale, invalid and out-of-range readings are flagged |
| FR-03 | Label measured, simulated and illustrative values | Must | Every displayed value has a visible source label |
| FR-04 | Monitor selected biological operating conditions | Must | Parameters are recorded at a documented interval |
| FR-05 | Enter a safe state after a critical fault | Must | Fault-injection test confirms safe response |
| FR-06 | Display subsystem state and recent measurements | Should | UI shows status, timestamp, units and data source |
| FR-07 | Provide AI-assisted interpretation | Could | Evaluated against a baseline and marked advisory |

## Non-functional requirements

| ID | Requirement | Acceptance criteria |
|---|---|---|
| NFR-01 | Measurement traceability | Source, timestamp, units, calibration and conditions recorded |
| NFR-02 | Maintainability | Modules can be serviced without dismantling unrelated subsystems |
| NFR-03 | Electrical safety | Wet and electrical zones separated with documented protection |
| NFR-04 | Structural safety | Mounting and enclosure loads calculated for intended conditions |
| NFR-05 | Data integrity | Invalid readings are never silently replaced by plausible values |
| NFR-06 | Demonstration honesty | Mock data cannot be mistaken for live measurements |
| NFR-07 | Modularity | Subsystem interfaces are documented |

## MVP boundary

The first MVP should be a controlled bench-scale biological and sensing prototype. It should test whether a selected microalgae culture can be maintained and whether measurable changes can be detected with a defensible experimental method. It should include a minimal monitoring and data-logging interface.

The MVP does not require traffic-pole installation, autonomous energy harvesting, TENG, MFC, a production digital twin or a claim of city-scale air purification.

## Deferred scope

| Item | Decision | Reason |
|---|---|---|
| TENG as system power | Deferred | Usable output not measured against system demand |
| MFC as primary power | Deferred | Output and stability unverified |
| Solar autonomy | Deferred | Panel area, irradiance, storage and load profile unknown |
| Active traffic-pole installation | Excluded from MVP | Structural, safety, access and permission requirements unresolved |
| AI process control | Deferred | Requires reliable sensors and validated operating limits |
| Digital twin | Deferred | Requires a defined physical system and verified data model |

Any change to the treatment mechanism, target pollutant, installation concept, MVP boundary or safety assumptions must be recorded in the decision log.