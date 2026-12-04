# Release validation - V1.2.0-S50ZT.1

Validation date: 2026-12-04

## Hardware validation

- Functional hardware tests: 9/9 PASS.
- Tested on the maintainer's Sovol SV01 Pro printer.
- Firmware readback was not performed.

See TEST-REPORT-S50ZT.md for the detailed test results.

## Firmware identity

- Firmware: SV01-Pro-V1.2.0-S50ZT.1.bin
- Binary size: 149004 bytes
- SHA256: 2f4d8bbd95946c95a84b3cc6a85706cfaec3340c8064710993b8dac06655fe82
- Build commit: 30b57a8e78b5007f03bc7db81e2b29206eacf97f
- Original annotated tag object: b6f71558ac61de2db20d7b06520d913180ead1bd

## GitHub download validation

The original GitHub pre-release assets were downloaded
to a separate Windows computer and verified.

| Verification | Result |
| --- | --- |
| Standalone firmware SHA256 | PASS |
| Firmware size | PASS |
| Original release ZIP SHA256 | PASS |
| ZIP checksum file | PASS |
| ZIP extraction | PASS |
| Internal SHA256 manifest | PASS |
| Manifest entries | 15/15 PASS |
| Package file count | 16/16 PASS |

Original validated release ZIP SHA256:

    0fc1a100e57b5367f3a2e090700cb419e56e0f55ffa6aad7d124dc51ac7dcf66

This checksum identifies the original private
pre-release package, before the public distribution
documentation update.

Any updated distribution package requires separate
checksum generation and validation.

## Recovery validation

- Complete Git history preserved.
- Git bundle integrity verified.
- Git repository restoration tested successfully.
- Private recovery archive verified.
- Recovery manifest: 109/109 files verified.

Private recovery data is excluded from public assets.

## Distribution approval

Public pre-release distribution was approved by
the project maintainer on 2026-12-04.

The original firmware binary and Git tag remain unchanged.

This is an independent community firmware project,
not an official Sovol firmware release.

## Remaining limitations

- Firmware readback not performed.
- Independent reproducible compilation not verified.
- Physical rollback not tested.
- Extended safety and regression tests not completed.
- Compatibility with other hardware revisions not established.
- Exact manufacturer card formatting parameters not verified.
- GitHub-generated source archives were not independently
  downloaded during the original asset validation.

Public distribution approval does not constitute
hardware certification or a guarantee of compatibility.
