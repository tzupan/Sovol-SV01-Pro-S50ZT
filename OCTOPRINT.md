# OctoPrint and Slicer Integration

## MOD-003 - Host print completion

Firmware V1.2.0-S50ZT.1 introduces the custom command:

    M77 S1

The command completes the host print timer and requests
a return of the original RTS touchscreen to its main menu.

## OrcaSlicer configuration

Open the Sovol SV01 Pro printer profile.

Navigate to:

    Printer settings
    Machine G-code
    Machine end G-code

Preserve the existing end G-code.

Add the following command at the end of the successful
print completion sequence:

    ; S50ZT firmware - return touchscreen to main menu
    M77 S1

Retain the original heater shutdown, fan, movement and
other required print completion commands.

Save the printer profile and slice the model again.

The command must be present in the generated G-code.

Previously sliced files are not automatically updated.

## OctoPrint configuration

No additional OctoPrint plugin is required.

When M77 S1 is included in the slicer end G-code, do not
add another copy to the OctoPrint completion script.

Use this command only with compatible S50ZT firmware.

Do not add it to pause or cancellation scripts.

## Confirmed operation

Physical testing on 2026-12-04 confirmed automatic return
to the touchscreen main menu after an OctoPrint print.

The tester confirmed that M77 S1 was included in the G-code.

## Important limitations

M77 S1 does not replace normal heater shutdown commands,
printer safety mechanisms or the complete end G-code.

The implementation includes SD printing guards and
synchronization of queued movements.

Individual SD protection edge cases and repeated command
behavior have not been independently validated.

When waitway is nonzero, the print timer may stop without
the touchscreen returning to its main menu.

See TEST-REPORT-S50ZT.md for the complete validation scope.

## Returning to original firmware

Remove M77 S1 from the slicer profile before using the
original firmware.

Re-slice existing models when necessary.
