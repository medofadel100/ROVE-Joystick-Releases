# ROVE Pilot Console — Releases

Official public release channel for **ROVE Pilot Console** (desktop app + firmware release files + update manifest).

This repository is for **downloads and update metadata only** (no source code).

---

## What this repo provides
- `latest.json` update manifest (used by the desktop app)
- Firmware release files (`.hex`)
- Desktop app portable packages (`.zip`)
- Release notes / version metadata

---

## Latest release: v1.3.1
- Firmware: `rove_joystick_firmware_v1.3.1.hex` (SHA-256 `914f5e74...f1f09e6`)
- App: `ROVE-Pilot-Console-v1.3.1-portable.zip` (SHA-256 `f1c16338...b1e3217`)
- Notes: [`notes/v1.3.1.md`](notes/v1.3.1.md)
- Downloads: https://github.com/medofadel100/ROVE-Joystick-Releases/releases/tag/v1.3.1

---

## How updates work
1. The desktop app reads `latest.json` from this repository.
2. It compares current versions with the latest published versions (`app` and `firmware` independently).
3. If a newer version is available, the app shows release notes and update options.
4. Downloaded files are verified using SHA-256 before use.

### Manifest URL used by the app
`https://raw.githubusercontent.com/medofadel100/ROVE-Joystick-Releases/main/latest.json`

---

## Manual downloads
You can also download release files directly from GitHub Releases:
- https://github.com/medofadel100/ROVE-Joystick-Releases/releases
