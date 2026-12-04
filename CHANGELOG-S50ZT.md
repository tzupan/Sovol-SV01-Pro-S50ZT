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

- MOD-003: Host print completion using M77 S1.
  - Preserve ordinary M77 behavior.
  - Synchronize queued movements before completion.
  - Protect active and paused SD printing.
  - Preserve elapsed print duration.
  - Return the RTS display to its main menu.
  - Do not clear the command queue or initiate homing.
  - Do not modify heater targets or EEPROM settings.

### Planned

- Compile and validate the custom firmware.
- Verify physical mainboard and EEPROM compatibility.
- Perform hardware and OctoPrint integration tests.

### Requirements

- Preserve original EEPROM layout.
- Preserve thermal protection.
- Preserve original SD printing.
- Preserve original touchscreen firmware.
- Preserve normal M77 behavior.
- Preserve original STOP and PAUSE behavior.

### Validation

- Compilation: SUCCESS (reference development build).
- Physical mainboard verification: not separately confirmed.
- Hardware functional testing: 9/9 PASS.
- EEPROM settings preservation: PASS on the tested printer.
- Firmware installation: SUCCESS.


### Repository and documentation

- Complete original Sovol Git history preserved.
- Original S50ZT development commit IDs preserved.
- Both histories connected without firmware source changes.
- Original GPL license and upstream README preserved.
- Build environment information recorded.
- Hardware validation checklist added.
- Firmware installation and physical functional testing completed.


### Physical validation - 2026-12-04

- Successfully installed on a physical Sovol SV01 Pro.
- All nine reported functional tests passed.
- Existing EEPROM settings preserved.
- OctoPrint and SD card printing confirmed.
- Touchscreen operation confirmed.
- PAUSE, RESUME and CANCEL confirmed.
- Automatic touchscreen main menu return after OctoPrint
  print completion confirmed.
- Installed firmware transfer binary confirmed by the tester.
- Archived and transfer binaries have identical SHA-256 checksums.
- No firmware source changes or recompilation performed.
- Original firmware tag retained.

See TEST-REPORT-S50ZT.md for the validation scope and
remaining limitations.

## 2026-12-04 - Public pre-release approval

- Public pre-release distribution approved.
- GitHub download integrity independently verified.
- Release package contents verified: 16/16 files.
- All nine documented hardware functional tests passed.
- Git repository recovery successfully tested.
- Original firmware binary and build tag preserved.
- No firmware recompilation performed.
- GitHub designated as the canonical development repository.
- Existing hardware validation limitations remain applicable.
