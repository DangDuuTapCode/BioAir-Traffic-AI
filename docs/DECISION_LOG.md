# Architecture and Product Decision Log

This log records decisions that materially affect scope, engineering, cost, safety or maintainability.

## D-001 — Separate concept prototype from validated product

**Date:** 30 November 2026. **Status:** Accepted.

Treat the current 3D and web experience as a concept prototype. Label synthetic values as simulated. Do not describe the system as a validated purifier or live sensor network. Visual demonstrations may proceed while engineering feasibility remains open.

## D-002 — Exclude active traffic-pole deployment from MVP scope

**Date:** 30 November 2026. **Status:** Accepted.

Structural loading, wind exposure, mounting, electrical safety, maintenance and permissions have not been verified. Do not make installation on active traffic poles an MVP requirement. Evaluate a controlled test rig or otherwise authorized environment first.

## D-003 — Defer integrated energy harvesting

**Date:** 30 November 2026. **Status:** Accepted.

Defer integrated TENG/MFC or energy-autonomous operation until subsystem loads and energy-generation evidence are measured. Use a controlled power source for early testing.

## D-004 — Separate realtime simulation from sensor telemetry

**Date:** 30 November 2026. **Status:** Accepted.

Distinguish simulation, manual input and real sensor readings through explicit source metadata. Shared simulation state must not be represented as live telemetry.

## D-005 — Treat current dimensions as illustrative

**Date:** 30 November 2026. **Status:** Accepted.

Dimensions in concept models are illustrative unless a drawing is explicitly marked as reviewed and controlled. No fabrication or installation decision may rely on the concept model alone.

## Open decisions

Treatment mechanism, reactor architecture, airflow configuration, target pollutant, sensor set, embedded controller, data transport, database, authentication model, final hosting stack and asset licensing boundaries remain open.
