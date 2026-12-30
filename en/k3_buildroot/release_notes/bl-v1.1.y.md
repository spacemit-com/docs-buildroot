---
sidebar_position: 1
---

# Buildroot 1.1

## v1.1.1 Release Notes

Release Date: 2026-12-29

Compared with 1.0, version 1.1 fixes several issues and provides a new kernel branch, `k3-br-v1.1.y`, containing every change.

### Major Updates

- Upgraded the kernel baseline to 6.18.58 and the OpenSBI baseline to v1.9.
- Added support for SpacemiT K3 and K3 A100 perf events and CPU type labels for raw events.
- Fixed a DP display activation issue caused by asynchronous power management.
- Fixed QSPI pin pull-up/pull-down settings to match BROM.
- Fixed abnormal flashing speeds when a USB device is connected to a board using USB as the secondary boot medium.
- Fixed an OpenSBI Debian installation script that failed to report firmware write errors.