# Changelog

Project changes are recorded here. Dates are calendar dates; this file records
documentation scope only and does not represent hardware or software
verification.

## 2026-12-27 — Documentation-only foundation

- Established the VOLT-CAN project scope as a 4S smart BMS and isolated FDCAN
  ECU with BQ76952 and STM32G474RE as known project targets.
- Added proposed architecture, requirements, hardware decision register,
  verification inventory, and candidate toolchain documentation.
- Recorded mandatory resistive cell-simulator-first and independent protection
  validation constraints.
- No firmware, schematics, PCB layouts, simulation models, scripts, or test
  results were added; no requirements are implemented or verified.

## 2026-12-27 — Safety review verification refinement

- Added `TST-SAFETY-001`, a Not Run document-only electrical and safety design
  review covering the safety topics in `REQ-N-005`.
- Updated the REQ-N-005 verification mapping in the requirements and testing
  traceability tables; the two tables remain aligned.
- No architecture, hardware scope, or requirement text was changed, and no
  implementation artifacts or test evidence were added.
