# Technical Validation Plan

## Purpose and evidence standard

This plan identifies the highest-risk scientific and engineering assumptions. A claim is acceptable only when its test method, baseline, variables, instruments, calibration state, sample size, environmental conditions, raw data, analysis, uncertainty and limitations are documented. A visual simulation is not experimental evidence.

## Scientific validation

| Question | Investigation | Required evidence |
|---|---|---|
| Is the selected Chlorella strain suitable? | Review strain characteristics and define culture conditions | Traceable references and culture protocol |
| Can the culture remain stable? | Monitor biomass or optical density, pH, temperature, light and nutrients | Time-series dataset and repeatability record |
| Is CO2 uptake measurable? | Controlled chamber test with baseline/control and calibrated gas measurement | Concentration series, control comparison and uncertainty |
| Is oxygen production measurable? | Define controlled measurement protocol and account for background effects | Calibrated measurements and mass-balance discussion |
| Does the contact method transfer gas effectively? | Compare candidate reactor/contact architectures | Airflow, gas-liquid contact, residence time and measured outcomes |

No pollutant-removal efficiency is assumed in advance.

## Air-handling architecture

The airflow path is unresolved. Candidate concepts include bubble-column, separate gas-contactor coupled to a photobioreactor, flat-panel photobioreactor and tubular photobioreactor. Compare gas-transfer efficiency, pressure drop, fouling, cleanability, light access, water containment, footprint and serviceability.

The selected architecture must define inlet, outlet, flow direction, fan or passive driving mechanism, expected flow range, contact area, residence time, condensate management and isolation method.

## Mechanical and structural validation

The preliminary 2.5 m mounting reference is not a certified installation height. Existing Blender dimensions are illustrative unless explicitly measured.

Quantify dry mass, water mass, operating mass, center of gravity, load path, attachment, torsional restraint, wind loading, vibration, fatigue, maintenance access and emergency removal. Compare slim tubes, flat panels and split serviceable cells to reduce mass and simplify maintenance.

No active traffic-pole installation should occur before structural review and required permissions.

## Electrical and environmental safety

Address water ingress, cable routing, cable glands, conduit, drip loops, drainage, condensation, corrosion, UV exposure, temperature, electrical isolation, overcurrent protection, grounding and service isolation. Electronics must be separated from wet biological zones.

## Sensor validation

Each sensor specification must identify target variable, range, accuracy, resolution, response time, operating conditions, cross-sensitivity, interface, calibration method and estimated cost. Calibration and plausibility checks are required before readings support performance claims.

The digital system must preserve raw readings and label missing, invalid, stale, simulated and illustrative data.

## Energy validation

Create an energy budget before selecting a generation method. Measure consumption of sensors, controller, communications, pumps, fans, lighting and display components. Compare the load profile with realistic generation and storage estimates.

TENG and MFC remain exploratory. Do not describe them as powering the complete system until measured output is compared with the complete energy budget.

## Test sequence

| Stage | Test | Exit gate |
|---|---|---|
| V0 | Literature and requirements review | Testable hypothesis and method approved |
| V1 | Culture stability test | Culture maintained under documented conditions |
| V2 | Controlled gas measurement | Method distinguishes treatment effect from controls |
| V3 | Air-contact prototype test | Airflow and gas-transfer behavior characterized |
| V4 | Sensor and control test | Readings, fault states and safe responses reproducible |
| V5 | Integrated bench prototype | Biological, mechanical, electrical and software interfaces work |
| V6 | Controlled pilot assessment | Safety review and approvals completed |

## Experiment record

Every experiment must record ID, objective, hypothesis, protocol version, operator, date, equipment, calibration status, variables, controls, environmental conditions, raw data location, analysis, result, uncertainty, deviations and limitations.

## Claims register

| Claim | Current status | Evidence required |
|---|---|---|
| Removes a defined percentage of PM2.5 | Unverified | Controlled particulate measurement and suitable controls |
| Captures a defined amount of CO2 | Unverified | Calibrated gas measurement, baseline and mass-balance analysis |
| Produces net oxygen at a stated rate | Unverified | Controlled oxygen measurement |
| Operates continuously using TENG/MFC/solar | Unverified | Measured generation, load profile, storage and duty-cycle evidence |
| Equivalent to a stated number of trees | Not approved | Defensible comparison method and reviewable data |
| Costs a fixed amount per pole | Not approved | BOM, fabrication, installation, maintenance and scale assumptions |

Claims remain qualified until evidence exists.