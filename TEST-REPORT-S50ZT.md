# S50ZT Firmware - Physical Validation Report

## Release identification

- Firmware: V1.2.0-S50ZT.1
- Printer: Sovol SV01 Pro
- Base firmware: Sovol V1.2.0
- Marlin version: 2.0.9.2
- Build target: STM32F103RET6_creality
- EEPROM version: V85
- Validation date: 2026-12-04
- Validation performed by: S50ZT
- Test environment: Physical Sovol SV01 Pro printer

## Source revision

    30b57a8e78b5007f03bc7db81e2b29206eacf97f

## Release candidate binary

Filename:

    SV01-Pro-V1.2.0-S50ZT.1.bin

Size:

    149004 bytes

SHA-256:

    2f4d8bbd95946c95a84b3cc6a85706cfaec3340c8064710993b8dac06655fe82

The archived build binary and firmware transfer binary were
verified to be byte-for-byte identical.

The tester explicitly confirmed that the firmware transfer
binary was used for the successful installation.
The transfer binary and archived build binary have identical
SHA-256 checksums.

No firmware readback comparison was performed.

## Confirmed functional tests

| ID | Test | Result |
| --- | --- | --- |
| HW-001 | Printer and firmware identification | PASS |
| HW-002 | Preservation of existing EEPROM settings | PASS |
| HW-003 | Touchscreen operation | PASS |
| HW-004 | Hotend and heated bed operation | PASS |
| HW-005 | Movement of all printer axes | PASS |
| HW-006 | Printing from OctoPrint | PASS |
| HW-007 | Printing from SD card | PASS |
| HW-008 | PAUSE, RESUME and CANCEL operation | PASS |
| HW-009 | Automatic return to the touchscreen main menu after OctoPrint print completion | PASS |

Confirmed functional tests: 9 of 9 passed.

## MOD-003 validation

The expected user-visible behavior was successfully confirmed
on physical hardware.

After completion of an OctoPrint print, the touchscreen
automatically returned to its main menu.

## EEPROM compatibility

Existing EEPROM settings were preserved during the tested
firmware installation.

The tester confirmed preservation of existing EEPROM settings.

## Validation scope and limitations

The results represent functional testing on one physical
Sovol SV01 Pro printer.

They do not establish compatibility with every hardware
revision, mainboard, MCU or bootloader.

The following were not independently confirmed as separate
test cases:

- Physical mainboard and MCU identification.
- Emergency stop and thermal protection fault testing.
- Ordinary M77 regression testing.
- Active, paused and open SD file protection edge cases.
- Pending touchscreen operations.
- Behavior when waitway is nonzero.
- Repeated M77 S1 command behavior.
- Long-term reliability and endurance testing.
- Independent reproducible firmware compilation.
- Original firmware rollback testing.

The original detailed validation checklist remains available
in TESTING-S50ZT.md.

## Known validation concern

When waitway is nonzero, the print timer may stop while the
RTS display does not return to its main menu.

This specific edge case has not been independently validated.

## Conclusion

All nine reported physical functional tests passed.

The firmware demonstrated successful operation on the
tested Sovol SV01 Pro printer.

These results support preparation of a hardware-tested
release, subject to the documented validation limitations
and the documented limitations of this public pre-release. Distribution approval was granted on 2026-12-04.

This is an unofficial community firmware modification.
