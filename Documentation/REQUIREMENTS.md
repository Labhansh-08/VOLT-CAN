# Requirements

## Status and interpretation

All requirements are proposed and **not implemented or verified**. Status is
limited to `Planned` or `Open`. Numeric limits, operating ranges, and
acceptance criteria that have not been determined are explicitly left open;
they must be approved before the corresponding verification test can pass.
The defined pack is 4S only.

## Functional requirements

| ID | Testable requirement | Rationale | Status | Planned verification |
| --- | --- | --- | --- | --- |
| REQ-F-001 | The system shall acquire and report the voltage of each of the four series cells individually. Before test execution, the accepted measurement range, accuracy/error limits, and test conditions shall be specified; measured results shall be compared with an appropriate reference across that approved range. | Detect cell-level conditions and provide reliable monitoring. | Planned | TST-SIM-001, TST-CELL-001 |
| REQ-F-002 | The system shall acquire pack current with defined polarity and a documented range and accuracy target; results shall be compared with a traceable reference under the approved operating and fault test conditions. | Support protection, diagnostics, and SoC estimation. | Open | TST-CURRENT-001 |
| REQ-F-003 | The system shall acquire thermistor-based temperature measurements and detect open, shorted, or otherwise invalid inputs according to a documented sensor model and acceptance criteria. | Enable thermal monitoring and fault handling. | Open | TST-TEMP-001 |
| REQ-F-004 | The system shall provide passive balancing for the 4S configuration, and shall inhibit balancing when its approved measurement-validity, thermal, and fault prerequisites are not met. | Limit cell imbalance without unsafe or unobservable operation. | Open | TST-BAL-001 |
| REQ-F-005 | The system shall provide charge and discharge protection actions through the defined switching path; permitted states and the safe response to detected faults shall be documented for each path. | Control energy transfer in response to system state. | Open | TST-SW-001 |
| REQ-F-006 | Overcurrent faults shall be detected and cause the specified protective action within a response limit approved before verification; protection shall be evaluated independently of normal firmware execution. | Reduce dependence on firmware for time-critical protection. | Open | TST-OC-001, TST-TIME-001 |
| REQ-F-007 | Short-circuit fault handling shall have a documented detection path, trip-latency acceptance limit, and resulting hardware action; the response shall be evaluated independently of normal firmware execution. | Address high-energy faults without assuming a firmware response. | Open | TST-SC-001, TST-TIME-001 |
| REQ-F-008 | High-side NFET switching shall have defined charge/discharge states and safe startup, shutdown, loss-of-control, and fault behavior, including reviewed gate-drive/charge-pump behavior. | Ensure the intended topology behaves predictably under normal and fault conditions. | Open | TST-SW-001, TST-THERM-001 |
| REQ-F-009 | Faults designated as latched shall remain inhibited until their documented recovery conditions are satisfied; reset, power-cycle, and operator recovery behavior shall be specified per fault. | Prevent uncontrolled return to service after a fault. | Open | TST-FAULT-001 |
| REQ-F-010 | The system shall estimate and report SoC using a documented method, inputs, initialization assumptions, and approved accuracy/acceptance criteria; no accuracy is presumed. | Provide useful battery-state telemetry. | Open | TST-SOC-001 |
| REQ-F-011 | The controller shall exchange defined FDCAN messages through an isolated communication interface; loss, corruption, or bus faults shall not disable local hardware protection. | Provide robust external communication without making it a safety dependency. | Open | TST-FDCAN-001 |
| REQ-F-012 | The system shall provide defined telemetry and diagnostic information, including relevant measurements, operating state, fault state, and communication health, to the selected monitoring interface. | Support monitoring and fault investigation. | Open | TST-TELEM-001 |
| REQ-F-013 | The system shall validate configuration values, ranges, versions, and integrity before applying them; invalid or incompatible configuration shall be rejected into a documented safe state. | Prevent unsafe operation from malformed or incompatible configuration. | Open | TST-CONFIG-001 |
| REQ-F-014 | Startup shall keep switching and balancing in defined safe states until configuration, AFE/controller status, communication required for local operation, and measurement plausibility checks pass; shutdown shall drive the system to its documented safe state. | Avoid uncontrolled outputs during transitions. | Open | TST-START-001 |

## Non-functional and safety requirements

| ID | Testable requirement | Rationale | Status | Planned verification |
| --- | --- | --- | --- | --- |
| REQ-N-001 | Before implementation acceptance, each monitored signal, protection function, and fault response shall have an approved timing/response limit; measured behavior shall meet those limits under documented test conditions. No numeric timing limit is assumed here. | Make timing behavior reviewable and verifiable without inventing specifications. | Open | TST-TIME-001, TST-SC-001 |
| REQ-N-002 | Initial protection validation shall use a resistive cell-simulator ladder, not real cells. Real-cell testing shall not begin until simulator-based validation succeeds, an independently reviewed test procedure is approved, and appropriate fusing and protection are present. | Limit exposure during early protection development. | Planned | TST-SIM-001, TST-EVID-001 |
| REQ-N-003 | Overcurrent and short-circuit protection behavior shall be evaluated independently of normal firmware execution, and hardware protection shall not depend solely on the MCU or communication interface. | Preserve local protection through software or communication failure. | Planned | TST-OC-001, TST-SC-001, TST-TIME-001 |
| REQ-N-004 | The design shall document and review the FDCAN isolation boundary, power arrangement, grounding strategy, isolation ratings, and fault behavior; measurement connections and instrument grounding shall not unintentionally bridge the boundary. | Control isolation and measurement hazards. | Open | TST-FDCAN-001, TST-EVID-001 |
| REQ-N-005 | Before hardware validation, the design review shall address MOSFET safe operating area, thermal limits, fault energy, transient behavior, creepage/clearance, isolation ratings, and measurement safety; acceptance criteria shall be documented without presuming compliance. | Address major power-electronics and test hazards. | Open | TST-THERM-001, TST-SAFETY-001, TST-EVID-001 |
| REQ-N-006 | Verification evidence shall identify the requirement/test IDs, hardware and firmware/configuration revisions where applicable, equipment and calibration status, procedure revision, conditions, raw results, and reviewer; another engineer shall be able to reproduce the result from the recorded provenance. | Establish reproducible and auditable verification. | Planned | TST-EVID-001 |

## Requirements-to-test traceability

This matrix is normative and is duplicated in [Testing](TESTING.md). Each
requirement has at least one planned test; it does not imply execution or
coverage completion.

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
