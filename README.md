# Sovol SV01 Pro - S50ZT Custom Firmware


## Current release status

**V1.2.0-S50ZT.1 - Hardware-tested release candidate**

Physical functional testing completed on 2026-12-04.

All nine reported functional tests passed on one physical
Sovol SV01 Pro printer, including:

- Printer and firmware identification.
- Preservation of existing EEPROM settings.
- Touchscreen operation.
- Hotend and heated bed operation.
- Movement of all printer axes.
- OctoPrint and SD card printing.
- PAUSE, RESUME and CANCEL.
- Automatic touchscreen main menu return after OctoPrint
  print completion.

The tester confirmed installation of the original firmware
transfer binary.

The firmware source and original release tag remain unchanged.

### Validation documentation

- [Physical validation report](TEST-REPORT-S50ZT.md)
- [Detailed testing checklist](TESTING-S50ZT.md)
- [Release status](RELEASE-STATUS.txt)
- [Changelog](CHANGELOG-S50ZT.md)
- [Build instructions](BUILD-S50ZT.md)

### Firmware identification

- Version: V1.2.0-S50ZT.1
- Base: Sovol V1.2.0 / Marlin 2.0.9.2
- Target: STM32F103RET6_creality
- EEPROM: V85
- Build commit: 30b57a8e78b5007f03bc7db81e2b29206eacf97f

### Distribution status

Public pre-release distribution was approved on 2026-12-04. The release remains subject to the documented validation limitations.

This is unofficial community firmware. Testing on one printer
does not establish compatibility with every hardware revision.

Extended safety, regression and recovery testing remains
subject to the documented validation limitations.


---


Independent custom firmware development for the Sovol SV01 Pro
3D printer, based on the original Sovol firmware and Marlin 2.0.9.2.

## Current firmware version

**V1.2.0-S50ZT.1**

> **HARDWARE-TESTED RELEASE CANDIDATE**
>
> Compilation and nine reported physical functional tests
> completed successfully on one Sovol SV01 Pro printer.
>
> Extended compatibility, safety and regression testing
> remain subject to the documented validation limitations.
>
> Public pre-release distribution has been approved by the project maintainer on 2026-12-04.

## Project objectives

- Preserve original printer functionality.
- Improve OctoPrint and host printing integration.
- Correct printer identification.
- Preserve compatibility with the original RTS touchscreen.
- Preserve the original EEPROM layout.
- Preserve thermal protection and safety mechanisms.
- Document and version all custom modifications.

## Technical information

| Parameter | Value |
|---|---|
| Printer | Sovol SV01 Pro |
| Original firmware | V1.2.0 |
| Marlin base | 2.0.9.2 |
| Custom firmware | V1.2.0-S50ZT.1 |
| Build target | STM32F103RET6_creality |
| EEPROM version | V85 |
| PlatformIO Core | 6.2.0 |
| License | GNU GPL v3 |

The build target is not a substitute for physical mainboard verification.

## Implemented modifications

| ID | Description |
|---|---|
| FIX-001 | Correct WString.h filename for Linux builds |
| MOD-001 | Correct Sovol SV01 Pro printer identification |
| MOD-002 | Introduce S50ZT firmware version identification |
| MOD-003 | Add RTS host print completion using M77 S1 |

## Host print completion

The custom M77 S1 command is intended to complete a successful
host-controlled print and return the RTS touchscreen to its main menu.

The implementation includes SD printing guards and synchronization
of previously queued movements.

Ordinary M77 behavior is intended to remain unchanged.

This extension does not replace slicer end G-code, heater shutdown
commands or normal printer safety mechanisms.

The expected main menu return was confirmed on physical hardware.
Individual regression and edge-case tests remain unverified.

## Documentation

- [Installation guide](INSTALLATION.md)
- [Rollback guide](ROLLBACK.md)
- [OctoPrint integration](OCTOPRINT.md)
- [Physical validation report](TEST-REPORT-S50ZT.md)

- [Changelog](CHANGELOG-S50ZT.md)
- [Build instructions](BUILD-S50ZT.md)
- [Testing and validation](TESTING-S50ZT.md)
- [Current release status](RELEASE-STATUS.txt)
- [Build environment information](BUILD-INFO-S50ZT/)
- [Original upstream README](README-UPSTREAM.md)
- [Original source commit](SOURCE-COMMIT.txt)

## Source history

The complete original Sovol Git history and original S50ZT
development commits are preserved.

Original source commit:

    5b8f690f590fa574690cc32afee4efcfe4bc6dd2

Source commit used for the current compiled firmware:

    30b57a8e78b5007f03bc7db81e2b29206eacf97f

The subsequent history merge preserved the complete source tree.

## Upstream projects

- Sovol: https://github.com/Sovol3d/SV01-Pro-Source-Code
- Marlin: https://github.com/MarlinFirmware/Marlin

## License

This project preserves the original GNU General Public License
and upstream copyright notices.

See [LICENSE](LICENSE) and the license notices included in
individual source files.

This is an independent custom firmware project.
It is not an official Sovol firmware release.

## Maintainer

S50ZT Firmware Development

## Public pre-release

Public distribution of V1.2.0-S50ZT.1 was approved
by the project maintainer on 2026-12-04.

This is an independent community firmware project,
not an official Sovol firmware release.

The firmware passed nine functional hardware tests
on the maintainer's Sovol SV01 Pro printer.

The public distribution approval does not establish
compatibility with every hardware revision and does
not constitute safety certification.

GitHub is the canonical source repository for
future development and firmware releases.

See [Release validation](RELEASE-VALIDATION-S50ZT.md)
for the download integrity verification results.

The original firmware build commit and release tag
remain unchanged.
