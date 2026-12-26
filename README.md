# VOLT-CAN

**High-Side 4S Smart BMS & Isolated FDCAN ECU**

VOLT-CAN is a proposed engineering project for a 4-series-cell smart battery
management system (BMS) and an isolated automotive communication ECU. The
intended design combines a TI BQ76952 battery-monitoring AFE, an STM32G474RE
primary controller, high-side NFET charge/discharge protection, and isolated
FDCAN communication.

The defined pack configuration is **4S**. Although the BQ76952 supports a
wider cell-count range, this project does not define or claim support for other
pack configurations. Other cell counts are a possible future extension and
would require an explicit scope change and new requirements and verification.

## Project status

- **Stage:** Documentation-only foundation.
- **Implementation:** No firmware, schematics, PCB layouts, RTL, simulation
  models, test scripts, or construction-ready build instructions are included.
- **Verification:** No requirements have been implemented or verified; all
  planned tests are **Not Run**.
- **Hardware:** BQ76952 and STM32G474RE are known project targets. Other
  components, ratings, and operating limits remain candidates or open decisions.
- **Safety:** Initial protection validation is planned with a resistive
  cell-simulator ladder, not real cells. Real-cell testing is conditional on
  successful simulator validation, an independently reviewed test procedure,
  and appropriate fusing and protection.

This documentation is not a construction guide and does not authorize
energizing a battery pack. Do not infer electrical ratings, validated
protection behavior, or safe operating limits from the proposed architecture.

## Documentation

- [Architecture](Documentation/ARCHITECTURE.md) — proposed functional blocks,
  interfaces, power domains, and conceptual operating sequence.
- [Requirements](Documentation/REQUIREMENTS.md) — uniquely identified,
  testable requirements and verification traceability.
- [Hardware](Documentation/HARDWARE.md) — known targets, unselected candidate
  categories, safety constraints, and unresolved design decisions.
- [Testing](Documentation/TESTING.md) — planned verification inventory;
  every test is Not Run.
- [Toolchain](Documentation/TOOLCHAIN.md) — candidate tools and distinct
  selection, installation, and verification states.
- [Changelog](Documentation/CHANGELOG.md) — dated project documentation history.

## Repository layout

The `Firmware/`, `Hardware/`, `Scripts/`, `Simulation/`, `Tools/`, and
`Verification/` directories are reserved for future work and contain no
implementation artifacts yet. The `Documentation/` directory contains this
documentation foundation.

## Safety-critical constraints

- Start protection validation with a resistive cell-simulator ladder. Real-cell
  testing is permitted only after successful simulator validation and
  independent review of the test procedure.
- Appropriate fusing and protection must be present before any real-cell test.
- Review high-side switching and charge-pump behavior, MOSFET safe operating
  area and thermal limits, fault energy, transients, creepage/clearance,
  isolation ratings, and measurement safety.
- Evaluate overcurrent and short-circuit protection independently of normal
  firmware execution. Hardware protection must not depend solely on the MCU or
  communication interface.
- Document and review the isolated FDCAN isolation boundary, power
  arrangement, grounding strategy, and fault behavior before implementation.

These are design and verification constraints, not evidence that a design has
met them.
