# Verification and Test Plan

## Status and mandatory test sequence

Every test below is **Not Run**. No result, safety validation, hardware
behavior, or implementation is claimed. Prerequisites are gates, not
instructions to energize a pack. Detailed procedures, limits, equipment,
instrument connections, and acceptance criteria require engineering approval
before execution.

**Protection validation must begin with a resistive cell-simulator ladder,
not real cells.** Real-cell testing is conditional on successful
simulator-based validation, independent review and approval of the test
procedure, and the presence of appropriate fusing and protection. Until every
condition is met, real-cell testing is not authorized by this plan.

Overcurrent and short-circuit tests must assess protection independently of
normal firmware execution. Hardware protection must not depend solely on the
MCU or communication interface. Review MOSFET safe operating area, thermal
limits, fault energy, transient behavior, creepage/clearance, isolation
ratings, and measurement safety before relevant testing.

## Test inventory

| Test ID | Name | Requirement(s) | Status | Prerequisites | Planned method | Required evidence |
| --- | --- | --- | --- | --- | --- |
| TST-SIM-001 | Cell simulator validation | REQ-F-001, REQ-N-002 | Not Run | Reviewed resistive four-cell simulator design; documented safe bench arrangement; calibrated/traceable measurement equipment; approved procedure and acceptance criteria. | Validate simulator outputs and fault-injection cases against references; use the simulator as the initial source for protection validation; compare cell-channel readings with references across the approved range. No real cells. | Approved procedure/revision; simulator configuration; equipment IDs and calibration status; raw measurements; anomalies; reviewer disposition. |
| TST-CELL-001 | Cell-voltage measurement accuracy | REQ-F-001 | Not Run | TST-SIM-001 passed; approved cell-voltage accuracy target and conditions; reference instrument and configuration recorded. | Compare each of four reported cell voltages with the reference across approved simulator levels and conditions; evaluate error against the pre-approved limit. | Per-channel raw/reference data; calculation and acceptance result; setup and revisions; calibration and provenance records. |
| TST-CURRENT-001 | Current measurement accuracy | REQ-F-002 | Not Run | Selected current-sensing path and safe current stimulus; approved range, polarity, accuracy target, and test procedure. | Apply controlled, documented current stimuli using an approved setup; compare reported current and polarity with a suitable reference across approved points. | Raw stimulus/reference/readout data; error calculation; equipment/calibration; design and configuration revisions; review record. |
| TST-TEMP-001 | Temperature measurement | REQ-F-003 | Not Run | Selected thermistor model and input circuit; approved temperature points and fault criteria; safe calibrated reference. | Compare acquired temperatures with a reference at approved points; exercise approved open/short/invalid-input cases and verify detection/reporting. | Sensor/configuration details; raw readings and reference; fault-case results; calibration; analysis and reviewer. |
| TST-BAL-001 | Cell-balancing behavior | REQ-F-004 | Not Run | Reviewed balancing circuit and thermal limits; successful simulator validation; safe simulator and instrumentation; approved inhibit conditions. | With the resistive simulator, verify commanded passive-balancing behavior and confirm inhibition for invalid measurements, thermal limits, and faults defined by the design. | Channel command/state logs; measurements; thermal observations; fault/inhibit results; procedure and revisions. |
| TST-SW-001 | Charge/discharge switching | REQ-F-005, REQ-F-008 | Not Run | Reviewed high-side NFET and gate-drive/charge-pump design; safe simulator-based setup; approved transition/fault criteria and measurement plan. | Exercise approved charge/discharge state transitions, startup/shutdown, loss-of-control, and fault cases on an appropriately reviewed non-cell setup; inspect switch/gate behavior against approved limits. | State traces; gate/switch measurements; setup and probe references; criteria; anomalies; independent review. |
| TST-OC-001 | Overcurrent response | REQ-F-006, REQ-N-003 | Not Run | Reviewed independent hardware protection path; simulator/controlled stimulus; approved overcurrent conditions, limits, containment, and procedure. | Trigger the defined overcurrent cases and measure detection/action while normal firmware execution is prevented from being the sole protective mechanism. | Raw stimulus and response traces; latency/action analysis; firmware-dependency assessment; equipment and setup provenance; review. |
| TST-SC-001 | Short-circuit trip latency | REQ-F-007, REQ-N-001, REQ-N-003 | Not Run | Formal hazard review; independently reviewed and contained short-circuit test method; approved fault-energy controls, hardware protection path, latency limit, and instrumentation. | Use an approved controlled fault-injection setup—not a real-cell pack—to assess hardware trip path and latency independently of normal firmware execution. | Approved procedure and hazard review; stimulus/response waveform; latency calculation; containment/setup record; independent reviewer approval. |
| TST-FAULT-001 | Fault latching and recovery | REQ-F-009 | Not Run | Defined fault-by-fault latch and recovery policy; simulator-based safe setup; approved reset/power-cycle conditions. | Inject each designated latchable fault; verify inhibition persists and recovery occurs only under the documented conditions, including reset/power-cycle cases. | Fault matrix; state/event logs; reset and recovery traces; policy revision; pass/fail analysis. |
| TST-SOC-001 | SoC estimation | REQ-F-010 | Not Run | Selected SoC method; documented initialization and conditions; approved reference method and acceptance criteria; controlled non-real-cell or otherwise independently authorized setup. | Compare reported SoC with the approved reference over the defined test profile and conditions; evaluate against pre-approved metrics. | Input/profile data; reference and estimate traces; method/configuration revision; error analysis and review. |
| TST-FDCAN-001 | FDCAN communication and isolation | REQ-F-011, REQ-N-004 | Not Run | Selected transceiver/isolation and power architecture; documented isolation boundary and grounding strategy; approved bus-fault and safe measurement procedure. | Verify intended message exchange and behavior under defined loss/corruption/bus-fault cases; assess isolation boundary and power/fault behavior using approved methods without bridging it through instruments. | Message traces; fault-case results; boundary/power/grounding documentation; instrument connection record; isolation evidence and review. |
| TST-TELEM-001 | Telemetry and dashboard | REQ-F-012 | Not Run | Defined telemetry/diagnostic schema and dashboard/interface; working test harness; expected values and fault cases documented. | Compare reported measurements, state, faults, and communication health against injected/known inputs; check display/consumer behavior and error handling. | Captured messages and interface outputs; input-to-output comparison; schema and revision; test logs and review. |
| TST-CONFIG-001 | Configuration validation | REQ-F-013 | Not Run | Defined configuration schema, ranges, version/integrity rules, and safe-state behavior; test build and controlled test environment. | Exercise valid, out-of-range, malformed, incompatible-version, and integrity-failure configurations; confirm acceptance/rejection and safe-state behavior. | Configuration vectors; logs/state traces; software/configuration revisions; expected-versus-actual results; review. |
| TST-START-001 | Startup and shutdown behavior | REQ-F-014 | Not Run | Defined safe output states and startup/shutdown criteria; reviewed simulator setup; approved power/reset/communication test plan. | Exercise startup and shutdown with valid and invalid configuration, unavailable AFE/controller status, implausible measurement, and communication loss cases; confirm outputs remain safe until authorization. | Sequence traces; output/switch/balancing state; injected condition; revisions; analysis and review. |
| TST-TIME-001 | Firmware timing and fault response | REQ-F-006, REQ-F-007, REQ-N-001, REQ-N-003 | Not Run | Approved timing limits and measurement points; reviewed independent protection path; calibrated time-correlated acquisition; safe fault-injection setup. | Measure response from defined stimulus to defined protective action under relevant operating conditions; show response does not rely solely on normal firmware scheduling. | Time-correlated raw traces; latency calculations; approved limits; equipment/calibration; configuration and reviewer record. |
| TST-THERM-001 | Thermal behavior | REQ-F-008, REQ-N-005 | Not Run | Reviewed power-stage design and MOSFET safe operating area; defined thermal limits and test conditions; safe simulator/controlled load; calibrated temperature instrumentation. | Assess switching-device and relevant board thermal behavior under approved normal/fault conditions; compare observations with approved component/design limits. | Temperature and electrical traces; conditions/duration; component/layout revision; limit comparison; setup and review evidence. |
| TST-SAFETY-001 | Electrical and safety design review | REQ-N-005 | Not Run | Relevant design documentation, component datasheets, electrical and thermal analysis, isolation information, and documented design requirements are available for review; a qualified reviewer is assigned. If these inputs do not exist, the review remains Not Run. No hardware energization is a prerequisite or part of this test. | Conduct a document-only review; assess MOSFET safe operating area and electrical ratings, thermal limits and thermal design, fault energy and protection coordination, transient behavior, creepage and clearance, isolation ratings and boundaries, and measurement safety including grounding, instrument ratings, and probing strategy against documented design requirements and applicable component limits. Identify missing inputs and do not infer that a design exists or energize hardware. | Review checklist; supporting calculations; relevant datasheets; identified design revisions (or record that none are available); findings; qualified reviewer disposition. |
| TST-EVID-001 | Verification evidence reproducibility and provenance | REQ-N-002, REQ-N-004, REQ-N-005, REQ-N-006 | Not Run | Documented evidence template, revision-control method, reviewer role, procedure and artifact identifiers; no real-cell test is required. | Perform a controlled evidence-package/reproduction exercise using an approved safe test record; confirm IDs, revisions, equipment/calibration, conditions, raw data, and reviewer can be traced and the result independently reconstructed. Confirm that any proposed real-cell test remains blocked unless simulator validation succeeded, the procedure was independently approved, and appropriate fusing and protection are documented. | Evidence package; source/procedure revision identifiers; raw data and provenance; independent reconstruction; reviewer disposition; real-cell test gate review. |

## Requirements-to-test traceability

This matrix must match the matrix in [Requirements](REQUIREMENTS.md) exactly.
Every listed test is planned and Not Run; coverage is not evidence of execution.

| Requirement ID | Planned test ID(s) |
| --- | --- |
| REQ-F-001 | TST-SIM-001, TST-CELL-001 |
| REQ-F-002 | TST-CURRENT-001 |
| REQ-F-003 | TST-TEMP-001 |
| REQ-F-004 | TST-BAL-001 |
| REQ-F-005 | TST-SW-001 |
| REQ-F-006 | TST-OC-001, TST-TIME-001 |
| REQ-F-007 | TST-SC-001, TST-TIME-001 |
| REQ-F-008 | TST-SW-001, TST-THERM-001 |
| REQ-F-009 | TST-FAULT-001 |
| REQ-F-010 | TST-SOC-001 |
| REQ-F-011 | TST-FDCAN-001 |
| REQ-F-012 | TST-TELEM-001 |
| REQ-F-013 | TST-CONFIG-001 |
| REQ-F-014 | TST-START-001 |
| REQ-N-001 | TST-TIME-001, TST-SC-001 |
| REQ-N-002 | TST-SIM-001, TST-EVID-001 |
| REQ-N-003 | TST-OC-001, TST-SC-001, TST-TIME-001 |
| REQ-N-004 | TST-FDCAN-001, TST-EVID-001 |
| REQ-N-005 | TST-THERM-001, TST-SAFETY-001, TST-EVID-001 |
| REQ-N-006 | TST-EVID-001 |
