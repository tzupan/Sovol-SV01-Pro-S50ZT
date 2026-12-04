# Installation Guide

## Sovol SV01 Pro - V1.2.0-S50ZT.1

This is unofficial community firmware based on the original
Sovol V1.2.0 firmware and Marlin 2.0.9.2.

## Compatibility

- Printer: Sovol SV01 Pro
- Build target: STM32F103RET6_creality
- EEPROM version: V85
- Original RTS touchscreen

Functional testing was successful on one physical printer.

Verify the actual mainboard, MCU and bootloader compatibility
before installing this firmware on another printer.

Do not install this firmware on a different printer model.

## Before installation

1. Finish any active print.
2. Allow the printer to cool down.
3. Record the current firmware version.
4. Back up existing EEPROM settings using M503.
5. Obtain the original Sovol V1.2.0 recovery firmware.
6. Read ROLLBACK.md and TEST-REPORT-S50ZT.md.
7. Verify the downloaded firmware SHA-256 checksum.

M503 reports stored configuration values. It is not a
complete binary EEPROM backup.

## Firmware file

    SV01-Pro-V1.2.0-S50ZT.1.bin

Size: 149004 bytes

SHA-256:

    2f4d8bbd95946c95a84b3cc6a85706cfaec3340c8064710993b8dac06655fe82

## Prepare the memory card

Sovol specifies a TF/microSD card with a capacity of 2-16 GB.

Back up the card contents before formatting.

Use the filesystem and allocation unit settings specified
in the original Sovol flashing instructions.

The exact formatting parameters shown in the manufacturer's
illustrations have not yet been independently verified for
this guide.

Copy only the intended mainboard firmware BIN file to the
prepared memory card.

## Flash the mainboard firmware

1. Disconnect the OctoPrint USB connection.
2. Turn off the printer.
3. Insert the prepared memory card.
4. Turn on the printer.
5. Allow the firmware update and startup to finish.
6. Do not interrupt power during the update.
7. Open Settings and Printer info on the touchscreen.
8. Verify the new firmware version.

Expected version:

    V1.2.0-S50ZT.1

If the firmware version has not changed, consult the original
Sovol instructions. The manufacturer recommends using a
different firmware filename for another flashing attempt.

Renaming the BIN file does not change its contents.

If the printer does not start normally, stop and investigate
before attempting further updates.

After a successful update, turn off the printer and remove
the memory card. Remove the firmware BIN from the card
before using it again for normal printing.

## Touchscreen firmware

This release modifies the mainboard firmware only.

No touchscreen firmware update is included or required
for the tested original touchscreen configuration.

Do not flash DWIN_SET as part of this installation.

## EEPROM

The original EEPROM layout is retained.

Existing EEPROM settings were preserved on the tested printer.

Do not automatically execute M502 or M500 after installation.

Review the reported settings and investigate any unexpected
changes before operating the printer.

## Initial verification

Before normal printing, verify:

- Correct printer and firmware identification.
- Plausible temperature sensor readings.
- Existing EEPROM settings.
- Touchscreen operation.
- Endstop and homing behavior.
- Controlled movement of all axes.
- Fan operation.
- Controlled hotend and heated bed operation.

Monitor the printer during initial tests.

Stop immediately if unexpected movement, heating or other
abnormal behavior occurs.

## OctoPrint integration

See OCTOPRINT.md for the optional M77 S1 command.

## Manufacturer reference

Original document:

    How to flash the firmware for Sovol SV01 Pro.docx

Official manufacturer website:

    https://sovol3d.com/

This guide does not replace the manufacturer's hardware
compatibility and recovery instructions.

## Validation limitations

See TEST-REPORT-S50ZT.md and TESTING-S50ZT.md.

Public pre-release distribution was approved on 2026-12-04. All documented hardware compatibility and testing limitations remain applicable.
