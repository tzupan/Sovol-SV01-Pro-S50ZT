# Sovol SV01 Pro - S50ZT Custom Firmware

## V1.2.0-S50ZT.1

Development started: 2026-12-04

Base firmware: Sovol V1.2.0
Marlin base: 2.0.9.2
Target: STM32F103RET6_creality
EEPROM version: V85

### Implemented

- FIX-001: Correct WString.h filename for Linux.
- MOD-001: Set printer name to Sovol SV01 Pro.
- MOD-002: Set firmware version to V1.2.0-S50ZT.1.

### Planned
- MOD-003: Host print completion using M77 S1.

### Requirements

- Preserve original EEPROM layout.
- Preserve thermal protection.
- Preserve original SD printing.
- Preserve original touchscreen firmware.
- Preserve normal M77 behavior.
- Preserve original STOP and PAUSE behavior.

### Validation

- Compilation: pending.
- Physical mainboard verification: pending.
- Hardware testing: pending.
- EEPROM compatibility testing: pending.
- Firmware installation: not performed.
