# Rollback Guide

## Restore original Sovol SV01 Pro firmware

The rollback procedure is based on the original Sovol
mainboard flashing instructions.

Rollback has not been independently tested on physical
hardware during validation of this release.

## Original firmware

Obtain the original Sovol SV01 Pro V1.2.0 firmware from
the manufacturer.

Original archive name:

    SV01PRO V1.2.0.rar

Original mainboard firmware:

    firmware-V1.2.0.bin

Reference binary size:

    148372 bytes

Reference SHA-256:

    9305312826c8c780bacfe7470b1e8814a46107ebe82551300fe01fa359331ca9

The checksum identifies the locally archived original binary.

Official manufacturer website:

    https://sovol3d.com/

## Preparation

- Verify mainboard and bootloader compatibility.
- Finish any active print.
- Allow the printer to cool down.
- Back up and record current EEPROM settings.
- Prepare the memory card according to Sovol instructions.
- Disconnect the OctoPrint USB connection.

## Restore the mainboard firmware

1. Copy the original firmware BIN to the prepared card.
2. Turn off the printer.
3. Insert the memory card.
4. Turn on the printer.
5. Wait for the update and startup to finish.
6. Verify the original firmware version in Printer info.

Use a different firmware filename if required by the
manufacturer's bootloader procedure.

Do not interrupt power during flashing.

## After rollback

- Remove M77 S1 from the slicer end G-code.
- Verify EEPROM settings.
- Verify touchscreen operation.
- Verify temperature readings.
- Verify endstops and safe axis movement.
- Verify controlled heater and fan operation.
- Perform supervised functional testing.

Do not automatically reset or overwrite EEPROM settings.

No touchscreen firmware rollback is normally necessary
when only the mainboard firmware has been changed.

If normal startup cannot be restored, consult Sovol support.

Do not assume that the memory card procedure can recover
a damaged or incompatible bootloader.
