# Proposed System Architecture

## Status and boundary

This is a proposed logical architecture, not an implemented or validated
design. The project targets a **4S** pack only. No electrical ratings,
protection thresholds, timing limits, component selections beyond the known
targets, or safety claims are established here. The TI BQ76952's wider
supported cell-count range does not change this project's 4S scope.

The architecture is intentionally conceptual. It is not a schematic, layout,
construction guide, or instruction to energize a pack. See
[Hardware](HARDWARE.md), [Requirements](REQUIREMENTS.md), and
[Testing](TESTING.md) for open decisions and planned verification.

## Functional block diagram

```mermaid
flowchart LR
    subgraph BAT["Battery / pack domain — 4S"]
        C["Four series cells"]
        CS["Cell sense connections"]
        IS["Pack-current sensing path"]
        TS["Thermistor inputs"]
        SW["High-side NFET charge/discharge path"]
        BAL["Passive balancing paths"]
        C --> CS
        C --> SW
        C --> BAL
        IS --> AFE
        TS --> AFE
        CS --> AFE
    end

    subgraph CTRL["Control / sensing domain"]
        AFE["TI BQ76952 AFE\nmonitoring and configured\nhardware-protection functions"]
        MCU["STM32G474RE\nsupervision, estimation,\npolicy, diagnostics"]
        AFE <-->|"AFE control/status interface\nand configured protection path"| MCU
        AFE -->|"sense / protection interfaces\n(subject to design review)"| SW
        AFE -->|"balance control (subject to\nconfiguration and review)"| BAL
    end

    subgraph ISO["Communication / external domain"]
        ISOIF["Isolated FDCAN interface\ntransceiver and isolation boundary"]
        BUS["External FDCAN network"]
        DASH["Future dashboard /\nmonitoring interface"]
        MCU <-->|"local controller interface"| ISOIF
        ISOIF <-->|"isolated bus"| BUS
        BUS --> DASH
    end

    PWR["Battery-side and isolated-side\npower arrangements — TBD"]
    PWR -. "domain feeds; topology TBD" .-> AFE
    PWR -. "domain feeds; topology TBD" .-> MCU
    PWR -. "isolated-side feed TBD" .-> ISOIF
```

Dashed power relationships show only that power domains must be resolved;
they do not specify a regulator, isolation method, or connection topology.
The actual isolation boundary may encompass additional circuitry and must be
documented in the selected design.

## Functional blocks and responsibilities

### Cells, measurement connections, and AFE

The pack consists of four series-connected cells. Cell sense connections
provide the AFE with cell-voltage inputs. The BQ76952 is the known AFE target
for cell, current, and temperature monitoring and for supported protection
and balancing-related functions, subject to final configuration and design
review. Exact input networks, protection settings, accuracy, diagnostics,
interface, and use of AFE protection outputs remain open.

The AFE may perform configured hardware protection functions without waiting
for normal MCU firmware execution, provided the sensing, configuration, power,
and hardware actuation paths support those functions. Which faults are
autonomous, their settings, and their physical effect on the switching path
must be established and independently tested. This is not a claim that any
particular protection is configured or validated.

### High-side charge/discharge switching

The intended concept uses high-side NFET switching to control charge and
discharge paths. Gate drive and any charge-pump arrangement must be designed
and reviewed for the selected MOSFET topology, startup, shutdown, transient,
fault, and loss-of-power behavior. The AFE protection path and MCU-supervised
control path must be clearly distinguished. The MCU may request or supervise
switching, but safety-critical interruption must not depend solely on MCU
execution or communication.

### Pack current and temperature

A pack-current sensing path is required. The sensor technology, placement,
range, accuracy, polarity convention, filtering, and fault behavior are
unselected. Thermistors are the intended temperature-sensing approach; their
count, placement, excitation, conversion, fault detection, and operating
limits remain open. Sensor input plausibility and out-of-range handling must
be specified before implementation.

### Passive balancing

Passive cell balancing is planned. The final balancing network, thermal
design, enable conditions, interactions with measurements, and behavior
during faults or communication loss are unresolved. Balancing must remain
inhibited unless the selected implementation has valid measurements and
approved safety conditions.

### STM32G474RE firmware

The STM32G474RE is the known primary-controller target. Planned firmware
responsibilities include:

- Supervising the AFE and validating communicated measurements and status.
- Applying system policy for charge/discharge requests, balancing, fault
  latching, and recovery.
- Estimating state of charge (SoC) using a method to be selected and validated.
- Managing configuration validation, startup/shutdown sequencing, diagnostics,
  and telemetry.
- Operating the controller-side FDCAN interface and reporting communication
  status.

Firmware supervision does not replace autonomous hardware protection. Exact
tasks, rates, deadlines, and fault response times are not yet selected.

### Isolated FDCAN and monitoring interface

The intended communication path is STM32G474RE to an isolated FDCAN interface
and then to an external FDCAN network. The transceiver, isolation technology,
power arrangement, grounding strategy, boundary definition, and behavior under
loss of power, bus faults, and isolation faults are open. A future automotive-
style dashboard or monitoring interface may consume diagnostics and telemetry;
its protocol, host, and safety role are not selected. External communication
must not be required for local protection.

### Fault detection, shutdown, recovery, and diagnostics

The AFE's configured hardware protection functions and the MCU's supervised
fault policy are separate layers:

| Layer | Proposed role | Dependency and open points |
| --- | --- | --- |
| AFE/hardware path | Detect configured input conditions and, where supported by the selected circuit, assert a protection action without normal firmware scheduling. | Actual autonomous functions, thresholds, path, power-loss behavior, and action require design definition and independent verification. |
| MCU/firmware | Validate status, apply system policy, latch and report faults, control permitted recovery, and provide diagnostics. | Firmware timing, fault priority, reset persistence, and recovery conditions are open. |
| Isolated communication | Convey telemetry and diagnostics to external equipment. | Not a protection dependency; loss or corruption must not defeat local protection. |

On a fault, the intended behavior is to inhibit or interrupt affected
charge/discharge operation through the designed hardware path, record/report
the condition when possible, and require the specified recovery policy. The
policy for each fault—including latching, reset/power-cycle behavior, and
operator action—must be specified. No automatic recovery behavior is assumed.

## Power domains and isolation boundaries

The design must identify the battery-referenced sensing/control domain, any
controller supply domains, and the external network domain. Whether MCU and AFE
share a reference, how each domain is powered, and where galvanic isolation is
provided are unresolved. Isolated FDCAN requires a documented boundary,
power arrangement, grounding strategy, isolation ratings, and defined
fault behavior. Creepage/clearance, transient exposure, measurement references,
and safe instrument connections require review for the eventual design.

## Conceptual startup and shutdown

This sequence describes intent only; it is not an energization procedure.

1. **Startup:** establish valid power and reset conditions; keep charge,
   discharge, and balancing outputs in their defined safe state; initialize
   the AFE and controller; validate configuration, communication, and
   measurement plausibility; then permit only explicitly authorized operation.
2. **Operation:** monitor AFE status and measurements, supervise switching and
   balancing policy, calculate SoC, and report diagnostics/telemetry. Hardware
   protection remains independent of normal firmware scheduling.
3. **Fault/shutdown:** inhibit balancing and request or assert the designed
   protective switching action; latch and diagnose the fault as specified;
   ensure communication loss does not prevent protection.
4. **Recovery:** permit restart only under a defined, fault-specific recovery
   policy after required measurements and hardware status are valid. The
   policy is not yet decided.

Real-cell testing is prohibited until the resistive cell-simulator validation
has succeeded, an independent reviewer has approved the test procedure, and
appropriate fusing and protection are present. See the mandatory sequence in
[Hardware](HARDWARE.md) and [Testing](TESTING.md).
