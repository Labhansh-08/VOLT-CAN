# Toolchain and Development Environment

## Status convention

`Selected`, `Installed`, and `Verified` describe separate facts:

- **Selected** means the project has approved a tool for a defined purpose.
- **Installed** means its presence in the project development environment has
  been confirmed.
- **Verified** means its use has been validated for a documented workflow.

No software toolchain is selected, installed, or verified by this
documentation. No version numbers or environment checks are asserted.

## Known target hardware

| Target | Role | State |
| --- | --- | --- |
| TI BQ76952 | Battery-monitoring AFE target. | Known target; implementation and configuration not established. |
| STM32G474RE | Primary controller target. | Known target; implementation and configuration not established. |

These hardware targets are not toolchain selections and do not imply that
development hardware is present.

## Candidate tools

Candidates below require evaluation and explicit selection. They are not
claims of installation, validation, or required versions.

| Purpose | Candidate | Selected | Installed | Verified |
| --- | --- | --- | --- | --- |
| MCU configuration and firmware development | STM32CubeIDE and/or STM32CubeMX | No | Not established | No |
| MCU programming/debug | STM32CubeProgrammer or a compatible debug/programming workflow | No | Not established | No |
| Firmware compiler/build | ARM GNU toolchain or a compatible STM32G4-supported compiler workflow | No | Not established | No |
| AFE configuration and communication evaluation | TI-supported BQ76952 configuration/evaluation tooling | No | Not established | No |
| Hardware schematic and PCB design | KiCad or another engineering-reviewed EDA workflow | No | Not established | No |
| Simulation and analysis | Suitable circuit/power-electronics simulation tools | No | Not established | No |
| FDCAN and bench diagnostics | Compatible CAN/FDCAN interface, analyzer, and diagnostic software | No | Not established | No |
| Automation and evidence processing | Python or another reviewed scripting environment | No | Not established | No |
| Source and documentation revision control | Git | No | Not established | No |

## Selection and verification gates

Before tool adoption, document the intended workflow, supported target/device
configuration, licensing and reproducibility considerations, and required
versions. Before claiming installation, capture the environment check.
Before claiming verification, record a repeatable smoke test, tool version,
configuration, and evidence in the project verification records.

Do not use tools or generated outputs as a substitute for independent design
review, electrical safety analysis, or the simulator-first validation gate in
[Testing](TESTING.md).
