# S50ZT Firmware Build Instructions

## Reference build

- Firmware: V1.2.0-S50ZT.1
- Marlin: 2.0.9.2
- PlatformIO Core: 6.2.0
- Environment: STM32F103RET6_creality
- EEPROM version: V85
- Reference operating system: Linux

## Source revision

The existing compiled development firmware was produced from:

    30b57a8e78b5007f03bc7db81e2b29206eacf97f

Later documentation commits do not represent a new compiled release.

## Prepare PlatformIO

Use an isolated Python virtual environment:

    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install platformio==6.2.0

See BUILD-INFO-S50ZT for recorded reference package versions.

## Compile

From the repository root:

    pio run -e STM32F103RET6_creality

## Locate generated firmware

    find .pio/build/STM32F103RET6_creality -maxdepth 1 -type f -name '*.bin'

## Build records

Record the following for every build:

- Source commit
- PlatformIO version
- Python package versions
- PlatformIO package versions
- Compiler output
- Firmware SHA-256 checksum

## Reproducibility

Compilation succeeded in the original reference environment.

An independent rebuild using these instructions has not yet been
validated. Matching PlatformIO Core alone does not guarantee
identical dependencies or binary output.

## Installation

Installation instructions will be finalized after physical
mainboard identification, recovery preparation and hardware validation.

Do not install an unverified development build on a production printer.
