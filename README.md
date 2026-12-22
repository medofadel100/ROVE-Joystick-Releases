<div align="center">

# ROVE Pilot Console — Official Releases

**Integrated Custom ROV Control System • Hardware • Embedded Control • Windows Desktop Console • Verified OTA**

Engineered by **Ahmed Fadel**  
*R&D Engineering — PCB Design • Embedded Systems • Software & Systems Integration*

![Latest Release](https://img.shields.io/badge/release-v1.4.0-0A66C2?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows-1D4ED8?style=flat-square)
![Integrity](https://img.shields.io/badge/downloads-SHA--256%20Verified-059669?style=flat-square)
![Channel](https://img.shields.io/badge/channel-stable-D97706?style=flat-square)

</div>

---

## Overview

**ROVE Pilot Console** is a complete, field-ready control platform built as one cohesive product — uniting a **custom multi-zone isolated control board**, **safety-first embedded firmware**, and a **modern Windows desktop console** with built-in firmware deployment and verified over-the-air updates.

> This public repository hosts **release artifacts, update manifests, and release notes only** (no source code).

---

## Latest Release — `v1.4.0`

- **Full Windows Installer (`.exe`):** `ROVE-Pilot-Console-Setup-v1.4.0.exe` (`37,594,141` bytes)  
  `SHA-256`: `6e9400ebeded6d8fd845b54cbd756811cd0ad1609810196e6702427a10effaf3`  
  *Recommended for regular PC use — clean installation, Start Menu/Desktop shortcuts, smooth upgrades, settings safely preserved in `%APPDATA%`.*
- **Portable USB Edition (`.zip`):** `ROVE-Pilot-Console-v1.4.0-portable.zip` (`51,366,017` bytes)  
  `SHA-256`: `e7f2cc329436fdc54af3b7312ba01cd34acdc4fc727a2505d0a8d41cee290f72`  
  *Extract onto any folder or USB flash drive and run directly — keeps `appdata/` beside the executable.*
- **Controller Firmware (`.hex`):** `rove_joystick_firmware_v1.4.0.hex` (`42,915` bytes)  
  `SHA-256`: `71e8543aafb27a0dfe2e9ea9c843fc2b0fcdd32181117e48016dfd8fa827a778`
- **Release Notes:** [`notes/v1.4.0.md`](notes/v1.4.0.md)
- **Download Page:** https://github.com/medofadel100/ROVE-Joystick-Releases/releases/tag/v1.4.0

---

## Why This System Stands Out

### 1. Purpose-Built Control Hardware
Designed from first principles for demanding, electrically noisy field environments — never assembled from fragile generic modules:
- **Multi-Zone Isolation Architecture:** Field/power, control logic, and PC communication domains are separated to reduce noise coupling, ground loops, and transient disturbances.
- **Protected Power Conditioning:** Fused input protection, regulated supply stages, and isolated power delivery keep the control core stable under real-world loads.
- **Clean Analog Acquisition:** Dedicated external analog conversion path delivers smooth, stable, and repeatable multi-axis control readings.
- **Isolated & Protected Output Stages:** Eight independent output channels feature electrical isolation and protection layers built for real industrial/robotics switching loads.
- **Standalone Field Operation:** The PC is strictly a setup, calibration, diagnostics, and maintenance tool — during normal operation, the board runs **100% standalone**.
- **Service-Friendly Mechanical Layout:** Practical connectors, clear terminal labeling, and maintainable layout accelerate workshop commissioning and field support.

### 2. Safety-First Embedded Control Engine
Engineered for predictable, deterministic real-time behavior:
- **Safe Startup:** All output channels initialize to a safe OFF state before control logic activates.
- **Validated Persistent Memory:** Calibration, polarity, input roles, output routing, and safety timeouts persist in internal non-volatile memory with integrity checks and safe-default recovery.
- **Layered Safety Controls:** Software E-Stop, latched input/output lock modes, and automatic communication-loss failsafe protection.
- **Dynamic Input Remapping:** The spare analog channel can be reassigned purely by software (independent control or drop-in replacement for axes/buttons) with no hardware modification.
- **Hardware-Consistent Telemetry:** A single unified output evaluation path ensures physical outputs and reported telemetry states stay perfectly aligned across normal, test, and simulation modes.
- **Built-In Diagnostics:** Real-time streaming, link-health monitoring, input probing, and direct per-channel output testing simplify field verification.

---

## Desktop Console — Complete Page-by-Page Overview

**ROVE Pilot Console** replaces scattered command-line utilities with one clean, high-contrast engineering application designed for both developers and field technicians:

| # | Page | Purpose & Key Capabilities |
|---|---|---|
| **1** | **Dashboard** | Live system overview showing connection state, operating mode, USB link health, E-Stop, lock status, analog link health, and real-time output states. Includes immediate safety controls, one-click board config loading, **auto-load on connect**, and a smart pending-sync banner whenever local changes have not yet been committed to the board. |
| **2** | **I/O Map & Live** | Side-by-side live view connecting every input channel (`X`, `Y`, `Z`, `SP`, buttons, zero button, USB link) to every output terminal (`OUT1..OUT8`) — displaying raw values, mapped sources, live `ON`/`OFF` states, and clear human-readable trace descriptions. |
| **3** | **Calibration & Mapping** | Complete axis calibration (`Zero`, `Deadband`, `Min`, `Max` with live reading capture), dynamic spare-input role configuration, button polarity control, enable/disable toggle for the physical zero-capture button, and flexible 8-channel output mapping. Save locally, pull from board, commit permanently to internal board memory, or export reproducible setup bundles. |
| **4** | **Simulation & Control** | Safe bench and field testing without moving physical controls. Manual on-screen controls, customizable keyboard mapping, and USB gamepad/joystick support — with automatic simulation-mode switching and live output feedback pills reported directly from the board. |
| **5** | **Firmware / Burn** | Built-in direct firmware flashing with **zero external tools or developer software required** on the client PC. Features automatic serial port handling, live stage/progress tracking, setup bundle export, and a **One-Click Complete Setup** flow (flash firmware + apply all settings + save permanently to internal memory). |
| **6** | **Updates (OTA)** | Checks the official release manifest automatically or on demand, compares desktop app and connected board firmware versions **independently**, shows release notes, and verifies **SHA-256 checksums** before any downloaded file can be used. |
| **7** | **Wiring / Guide** | Quick-reference terminal connection guide paired with a **live active configuration summary** that reflects the board's current output mapping, spare-input role, polarity, and zero-button state. |
| **8** | **About / Board Info** | High-level overview of the custom board architecture, embedded control capabilities, and desktop platform philosophy. |
| **9** | **Settings / Logs** | Split-pane engineering diagnostics console with a permanently visible **Serial Monitor** (`Auto-scroll` freeze, `Pause`/`Resume` buffering, telemetry filter, exportable logs, and pinned manual command bar) right beside **Quick Commands**, **Test Modes**, **Per-Channel Output Test** (`OUT1..OUT8` + `ALL OFF`), **Application Log**, and a **Command Reference**. |

---

## How OTA Updates Work

1. On startup (or when clicking **Check for Updates**), the desktop console reads the public manifest:  
   `https://raw.githubusercontent.com/medofadel100/ROVE-Joystick-Releases/main/latest.json`
2. It compares the **installed desktop version** and **connected board firmware version** independently against the latest published release.
3. Operators review release notes and download either the **Desktop App Package** or **Controller Firmware** separately.
4. Every download is automatically checked against its published **SHA-256 digest** before use.

### Release Policy
- **Private Repository:** Full engineering source code, hardware design documentation, firmware, and build pipelines.
- **Public Repository (this repo):** Signed/hashed release artifacts, update manifest, and operator documentation only.

---

## Manual Downloads

All published versions are available directly from GitHub Releases:  
https://github.com/medofadel100/ROVE-Joystick-Releases/releases

---

## Author

**Ahmed Fadel**  
*R&D Engineering — PCB Design • Embedded Systems • Desktop Software • System Integration*
