# ROVE Pilot Console — Releases

Official public release channel for **ROVE Pilot Console** (desktop app + firmware release files + update manifest).

This repository is for **downloads and update metadata only** (no source code).  
It supports the full system created by **Ahmed Fadel**: custom PCB + embedded firmware + desktop control software.

---

## What this repo provides
- `latest.json` update manifest (used by the desktop app)
- Firmware release files (`.hex`)
- Desktop app portable packages (`.zip`)
- Release notes / version metadata

---

## Latest release: v1.3.0
- Firmware: `firmware/rove_joystick_firmware_v1.3.0.hex` (SHA-256 `a627560e...ab31e78`)
- App: `app/ROVE-Pilot-Console-v1.3.0-portable.zip` (SHA-256 `c626d59d...3c74d5a1`)
- Notes: [`notes/v1.3.0.md`](notes/v1.3.0.md)
- Downloads: https://github.com/medofadel100/ROVE-Joystick-Releases/releases/tag/v1.3.0

---

## About the project (release view)

### Custom control board (PCB)
A custom controller board designed for real-world operation, not a demo setup:
- separated board zones for cleaner behavior in noisy environments
- isolation-minded design between field/power/control/PC sides
- stable analog input handling for joystick/control channels
- protected output driving for safer switching
- service-friendly design for maintenance and revisions

### Embedded firmware (MCU)
The firmware is built for safe and dependable operation:
- safe boot behavior
- standalone operation after settings are saved to internal MCU memory
- calibration/mapping logic and persistent configuration
- diagnostics/status/telemetry command interface
- safety features (emergency stop, lock modes, communication timeout/failsafe)

### Desktop app (ROVE Pilot Console)
The app is the operator/technician interface for the full system:
- live dashboard and I/O monitoring
- calibration and mapping tools
- simulation (keyboard/gamepad)
- diagnostics console and log export
- built-in firmware flashing (no external flashing tool required on client machine)
- one-click full setup workflow (flash + apply settings + save to internal memory)
- update checks with release notes and SHA-256 verified downloads

---

## How updates work
1. The desktop app reads `latest.json` from this repository.
2. It compares current versions with the latest published versions.
3. If a newer version is available, the app shows release notes and update options.
4. Downloaded files are verified using SHA-256 before use.

### Manifest URL used by the app
`https://raw.githubusercontent.com/medofadel100/ROVE-Joystick-Releases/main/latest.json`

---

## Manual downloads
You can also download release files directly from GitHub Releases:
- https://github.com/medofadel100/ROVE-Joystick-Releases/releases

---

## Maintainer checklist (publishing a release)
1. Build firmware HEX / app package
2. Upload assets to a GitHub Release tag (example: `v1.3.0`)
3. Update `latest.json` (version, URL, sha256, size, notes)
4. Push `latest.json`
5. Verify from the desktop app (**Updates** page)

---

## Author
**Ahmed Fadel** — PCB design, embedded firmware, desktop software, and full system integration.
