# S50ZT Firmware Testing and Validation

## V1.2.0-S50ZT.1

Status: HARDWARE-TESTED RELEASE CANDIDATE

### Completed checks

- [x] Original source archived
- [x] Original license preserved
- [x] Reference firmware compiled
- [x] Custom firmware compiled
- [x] Firmware SHA-256 recorded
- [x] Source revision recorded
- [x] Git history preserved

### Pre-installation checks

- [ ] Verify physical mainboard model
- [ ] Verify physical MCU identification
- [ ] Verify flash capacity and bootloader compatibility
- [ ] Verify original firmware recovery procedure
- [ ] Verify EEPROM backup and restoration procedure
- [ ] Verify touchscreen compatibility
- [ ] Review thermal protection configuration

### Initial hardware checks

- [ ] Verify successful startup
- [ ] Verify firmware identification using M115
- [x] Verify EEPROM settings without resetting them
- [ ] Verify temperature sensor readings
- [ ] Verify emergency stop operation
- [ ] Verify endstop status
- [ ] Verify safe homing
- [x] Verify controlled axis movement
- [ ] Verify heater control and safety protections
- [ ] Verify fan operation

### Original printer functionality

- [x] Verify SD card printing
- [ ] Verify SD print pause and resume
- [ ] Verify SD print cancellation
- [ ] Verify touchscreen STOP operation
- [ ] Verify touchscreen PAUSE operation
- [ ] Verify touchscreen navigation
- [ ] Verify ordinary M77 behavior

### OctoPrint integration

- [ ] Verify serial connection
- [ ] Verify printer identification
- [ ] Verify host print start
- [ ] Verify host print pause and resume
- [ ] Verify host print cancellation
- [x] Verify successful host print completion

### MOD-003: M77 S1

- [ ] Verify queued movement synchronization
- [ ] Verify elapsed print duration preservation
- [x] Verify return to the RTS main menu
- [ ] Verify display progress reset
- [ ] Verify remaining time display reset
- [ ] Verify active SD print protection
- [ ] Verify paused SD print protection
- [ ] Verify open SD file protection
- [ ] Verify pending touchscreen operation protection
- [ ] Verify behavior when waitway is nonzero
- [ ] Verify no unintended homing
- [ ] Verify no unintended command queue clearing
- [ ] Verify no unintended heater target changes
- [ ] Verify no unintended EEPROM changes
- [ ] Verify repeated command behavior

### Known validation concern

When waitway is nonzero, the print timer may stop while the
RTS display does not return to its main menu.
This specific edge case still requires hardware validation.

### Release approval

- [ ] Complete hardware validation
- [ ] Complete EEPROM compatibility validation
- [ ] Complete OctoPrint integration validation
- [ ] Complete regression testing
- [ ] Document all observed limitations
- [x] Approve release for public pre-release distribution (2026-12-04)

No hardware test is considered successful until its actual
result has been recorded.


## Physical validation results - 2026-12-04

All nine reported functional tests passed on one physical
Sovol SV01 Pro printer.

See TEST-REPORT-S50ZT.md for the complete confirmed results,
binary identification and validation limitations.

Unchecked items remain unverified as separate test cases.
Successful functional testing does not imply completion of
all safety, regression or hardware compatibility tests.
