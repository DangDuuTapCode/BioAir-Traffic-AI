# Engineering Risk Register

**Status:** Initial qualitative register. **Last reviewed:** 30 November 2026.

Ratings are preliminary planning judgments, not quantified engineering assessments.

| ID | Risk | Severity | Mitigation or required evidence |
|---|---|---|---|
| R-01 | Treatment mechanism may not achieve meaningful removal for the target pollutant | Critical | Review credible evidence and define controlled inlet/outlet testing |
| R-02 | Airflow path and gas-liquid or media contact are undefined | Critical | Compare reactor/contacting architectures and produce flow schematic |
| R-03 | Reactor liquid volume creates excessive mass | Critical | Rework geometry, create mass budget and evaluate modular low-volume options; 88 L of water alone is about 88 kg |
| R-04 | Mounting, wind and vibration loads are unverified | Critical | Define load path and design loads; obtain qualified structural review before deployment |
| R-05 | Water and electrical systems are insufficiently isolated | High | Specify enclosures, cable glands, conduit, drip loops, drainage and isolation |
| R-06 | Sensor readings may be inaccurate or misleading | High | Select sensors against specifications and document calibration and uncertainty |
| R-07 | Simulation data may be mistaken for real measurements | High | Label source type in data contracts, UI and exports |
| R-08 | Biological subsystem may be unstable or maintenance-intensive | High | Define operating envelope, maintenance and monitoring procedure |
| R-09 | Energy demand may exceed available supply | High | Measure subsystem loads before considering energy harvesting or autonomy |
| R-10 | Active traffic infrastructure may require permissions | High | Keep public-pole deployment out of MVP until permissions and review |
| R-11 | Concept dimensions may be mistaken for validated dimensions | Medium | Mark illustrative dimensions and maintain controlled drawing revisions |
| R-12 | Scope expands before core feasibility is demonstrated | High | Enforce phase gates and defer non-MVP features |

## Mandatory design review

Before physical prototype approval, identify the target pollutant, removal mechanism, measured airflow, contact time, pressure drop, inlet/outlet measurement method, wet and dry mass, wind/vibration load path, water/electrical isolation and service procedure.

No device may be installed on active public infrastructure based solely on a visual model or bench demonstration. A controlled prototype, risk assessment, structural review, electrical safety review and relevant permissions are prerequisites.
