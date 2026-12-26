# Hardware Targets, Candidates, and Decisions

## Status

Only the TI BQ76952 and STM32G474RE are known project targets. No other
component has been selected, and no ratings, operating limits, validated
schematics, PCB layouts, or safety claims are established. Candidate
categories below are not parts recommendations. This document is not a
construction-ready schematic or an instruction to energize a battery pack.

The project configuration is 4S. Supporting any other series-cell count is
outside the defined scope unless explicitly proposed as a future extension.

## Known project targets

| Target | Role | State |
| --- | --- | --- |
| TI BQ76952 | Battery-monitoring AFE target for cell, current, temperature, and supported protection/balancing-related functions, subject to configuration and circuit review. | Known target; design selection, installation, and verification status are not established here. |
| STM32G474RE | Primary controller target for supervision, estimation, diagnostics, telemetry, and controller-side communications. | Known target; design selection, installation, and verification status are not established here. |

## Candidate component categories

All items in this table remain candidates until a documented decision is
approved. No specific part number, electrical rating, or suitability is
implied.

| Function | Candidate category | Selection considerations |
| --- | --- | --- |
| Cell-simulator ladder | Resistor-based four-cell simulator with suitable isolation, adjustability, and fault containment for bench validation. | Resistance and dissipation, cell-input range, tolerances, adjustment resolution, open/short fault injection, and measurement safety require analysis before use. |
| Pack-current sensing | Shunt-based or magnetic current sensor and its associated analog path. | Range, accuracy, bandwidth, polarity, common-mode/transient behavior, thermal dissipation, insertion loss, isolation needs, and independent protection path. |
| Temperature sensing | Thermistors and compatible bias/measurement circuitry. | Sensor curve, placement, wiring faults, self-heating, measurement range, and fault detection. |
| High-side switches | NFETs and associated gate-drive/charge-pump arrangement. | Topology, voltage/current stress, safe operating area, transient robustness, gate behavior, thermal limits, fault energy, and defined off-state. |
| Fusing and protection | Appropriate fuse(s), protective devices, and fault containment. | Coordination, interruption capability, fault energy, placement, and safe test configuration must be determined by engineering review before real-cell testing. |
| Isolated FDCAN | Isolated CAN/FDCAN transceiver/interface and required bus-side components. | Data-rate compatibility, isolation rating, transient environment, power method, grounding, fault behavior, and defined isolation boundary. |
| Power conversion | Battery-side and any isolated-side supplies/converters. | Input range, startup/shutdown, fault behavior, isolation, noise, thermal behavior, and domain references. |
| PCB and interconnect | Board stack-up, connectors, sense routing, power routing, and isolation features. | Creepage/clearance, routing, thermal paths, return-current strategy, noise coupling, manufacturability, and safe probing access. |

## Safety and layout considerations

- **Simulator first:** initial protection validation must use a resistive
  cell-simulator ladder rather than real cells. Real-cell testing is conditional
  on successful simulator validation and independent review of the test
  procedure. Appropriate fusing and protection must be present before real-cell
  testing.
- **Switching review:** high-side NFET switching and charge-pump behavior
  require careful design review, including startup, shutdown, transient,
  loss-of-power, and fault states.
- **Independent protection:** evaluate overcurrent and short-circuit protection
  independently of normal firmware execution. Hardware protection must not
  depend solely on the MCU or communication interface.
- **Power stage:** consider MOSFET safe operating area, thermal limits, fault
  energy, transient behavior, and the action of the complete switching path.
- **Isolation:** document the isolated FDCAN boundary, power arrangement,
  grounding strategy, isolation ratings, and fault behavior. Review creepage
  and clearance and prevent measurement connections from unintentionally
  bridging domains.
- **Measurement safety:** define reference points and safe probing methods;
  assess instrument isolation, grounding, common-mode range, and transient
  exposure before measurements. Do not connect bench equipment based on an
  assumed ground arrangement.
- **Layout:** separate and route sensing, switching, and communication paths
  according to the eventual reviewed design; evaluate return paths, coupling,
  thermal spreading, clearance, and access for non-invasive measurement.

No construction or energization steps are provided. Unknown limits and
component choices must be resolved by competent design review before
implementation or test.

## Decision register

Every row is unresolved. A decision must include rationale, applicable
requirements, evidence, and review before it is treated as selected.

| ID | Open decision | Required resolution |
| --- | --- | --- |
| HW-DEC-001 | Cell-voltage measurement range, accuracy target, input network, and acceptance conditions. | Define measurable targets and safe sensing configuration for the 4S pack. |
| HW-DEC-002 | Current-sensing technology, location, range, accuracy, bandwidth, and independent protection path. | Select and analyze the complete sensing/protection path; define acceptance limits. |
| HW-DEC-003 | Thermistor count, placement, sensor characteristics, input circuit, and invalid-input policy. | Establish thermal coverage and testable acquisition/fault criteria. |
| HW-DEC-004 | Passive-balancing implementation and thermal/enable constraints. | Review components, thermal behavior, measurement interaction, and fault inhibition. |
| HW-DEC-005 | High-side NFET topology, device selection, gate drive/charge pump, and off-state behavior. | Review ratings, safe operating area, transitions, faults, and power-loss cases. |
| HW-DEC-006 | Fuse and other protection selection, coordination, and placement. | Establish protection and fault-containment design before any real-cell test. |
| HW-DEC-007 | Isolated FDCAN interface selection and boundary definition. | Specify isolation rating, power arrangement, grounding strategy, and bus-fault behavior. |
| HW-DEC-008 | Battery-side, controller-side, and isolated-side power architecture. | Define domains, references, startup/shutdown, and loss-of-power behavior. |
| HW-DEC-009 | 4S operating limits and all voltage, current, temperature, timing, and trip thresholds. | Establish approved limits from system needs and component/design analysis; no values are presumed. |
| HW-DEC-010 | Cell-simulator design and bench instrumentation/probing strategy. | Define safe simulator characteristics, independent review, equipment, calibration, and measurement references before tests. |
| HW-DEC-011 | PCB stack-up, creepage/clearance, connector, routing, and thermal layout rules. | Document reviewed layout constraints for the selected power and isolation design. |
| HW-DEC-012 | Fault latch, reset, recovery, and operator authorization policy. | Specify fault-by-fault behavior and verification criteria. |
| HW-DEC-013 | FDCAN message definition, telemetry schema, and future dashboard interface. | Define protocol, diagnostic content, failure behavior, and interface ownership. |
| HW-DEC-014 | SoC estimation method, initialization, and accuracy acceptance criteria. | Select method and produce a validation plan with approved conditions and metrics. |
