# Technical Architecture

**Status:** Proposed, not implemented. **Last reviewed:** 30 November 2026.

## Architecture objective

Separate the physical environmental system, sensing and data layer, and public-facing visualization platform. This prevents simulated dashboards from being mistaken for measured performance and allows independent subsystem testing.

## Logical architecture

Physical system → data acquisition → data service → digital experience.

The physical system contains the treatment module, sensors and embedded controller. Data acquisition adds timestamps, units, calibration status, device health and source metadata. The data service validates, stores and distributes information under access controls. The digital experience provides a web dashboard, 3D urban visualization, shared simulation controls and future live or historical views. This is a logical diagram, not a completed circuit, airflow design or deployment.

## Physical subsystem

The module needs a defined inlet, outlet, flow path, service access, drainage strategy and safe separation between wet and electrical components. The treatment mechanism and reactor type remain open. Compare candidates using pollutant target, airflow, contact time, pressure drop, media or liquid volume, mass, energy, maintenance, biological stability and safety.

A large liquid volume mounted near public infrastructure is a structural concern. Evaluate slim, modular and serviceable cells or panel/tube geometries before accepting a high-volume design.

## Sensing subsystem

Select only measurements needed for the chosen use case. Evaluate range, accuracy, response time, cross-sensitivity, environmental rating, calibration requirements and cost. The data contract should contain device_id, timestamp_utc, metric, value, unit, source_type, calibration_status, quality_flag and firmware_version. source_type must distinguish real_sensor, simulation and manual input.

## Digital platform direction

React, TypeScript and Vite are candidates for the web application; Three.js for browser-based 3D rendering; Blender for source-model development and GLB/GLTF export. Firebase Realtime Database is a candidate for shared simulation state. Cloudflare Pages is a candidate for static frontend hosting and automatic deployment. These are proposals and require a technical proof of concept.

## Simulation versus telemetry

Shared simulation state is not sensor telemetry. Simulation controls may synchronize in realtime. Real device measurements need timestamps and source metadata. Synthetic values must carry a persistent simulation label and must not imply a connected physical device.

## Security

Store secrets in deployment environment variables, never in the repository. Deny unauthenticated database writes by default. Separate device-ingestion credentials from public client credentials. Validate payload shape, timestamps, units and allowed metric names.

## Open decisions

Treatment mechanism, reactor geometry, airflow architecture, sensor set, controller, device transport, database, frontend stack, hosting, authentication roles, data retention and privacy remain open. Material decisions must be recorded in DECISION_LOG.md.
