# Sovol SV01 Pro - S50ZT Custom Firmware

Independent custom firmware development for the Sovol SV01 Pro
3D printer, based on the original Sovol firmware and Marlin 2.0.9.2.

## Current development version

**V1.2.0-S50ZT.1**

> **WARNING: DEVELOPMENT BUILD**
>
> Compilation has completed successfully.
> Physical hardware compatibility, EEPROM compatibility,
> touchscreen operation and OctoPrint integration have not
> yet been validated.
>
> This firmware is not approved for public installation.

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

Hardware validation remains pending.

## Documentation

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
