<div align="center">

# ROVE Pilot Console

**Vertically Integrated Custom ROV Control Platform**  
*Custom Isolated Hardware • Deterministic Safety-First Firmware • Windows Engineering Console • Verified Dual-Edition OTA*

Engineered from first principles by **Ahmed Fadel**  
*R&D Engineer*

![Release](https://img.shields.io/badge/release-v1.4.0-0A66C2?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows-1D4ED8?style=flat-square)
![Distribution](https://img.shields.io/badge/edition-Installer%20%2B%20Portable%20USB-059669?style=flat-square)
![Protocol](https://img.shields.io/badge/protocol-ASCII%20Serial%20v1-6366F1?style=flat-square)
![Integrity](https://img.shields.io/badge/OTA-SHA--256%20Verified-D97706?style=flat-square)
![Operation](https://img.shields.io/badge/runtime-100%25%20Standalone-0F766E?style=flat-square)

</div>

---

## Executive Summary

**ROVE Pilot Console** is a field-ready, full-stack robotic control platform designed, architected, and integrated as **one cohesive engineering system** — spanning custom multi-zone isolated hardware, real-time embedded control firmware, a 9-page Windows desktop engineering console, a zero-toolchain onboard firmware updater, and an independent SHA-256 verified OTA release pipeline.

Instead of combining fragile off-the-shelf breakouts with ad-hoc scripts, every layer shares explicit electrical, timing, protocol, and safety contracts built around three engineering principles:

1. **Electrical Isolation & Field Noise Immunity** — Galvanic separation between noisy power/load wiring, analog acquisition, control logic, and the host PC interface.
2. **Deterministic Standalone Safety** — Once configured, the controller executes **100% standalone** from integrity-checked internal non-volatile memory, enforcing boot-safe states, latched lockouts, emergency stop, and failsafe transitions with zero blocking waits.
3. **Zero-Friction Deployment & Lifecycle Management** — Operators and technicians calibrate, map, simulate, diagnose, flash firmware, and pull verified updates from a single Windows console — with **zero developer tools required on the client machine**.

> **Public Distribution Notice:** This repository hosts **official compiled release artifacts, versioned OTA manifests, and engineering reference documentation only**. Internal schematics, BOMs, component selections, and source code are maintained separately in a private engineering repository.

---

## Latest Release — `v1.4.0`

[![Download Setup EXE](https://img.shields.io/badge/Download-Full%20Installer%20(.exe)%20v1.4.0-0A66C2?style=for-the-badge)](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/ROVE-Pilot-Console-Setup-v1.4.0.exe)
[![Download Portable ZIP](https://img.shields.io/badge/Download-Portable%20USB%20(.zip)%20v1.4.0-059669?style=for-the-badge)](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/ROVE-Pilot-Console-v1.4.0-portable.zip)
[![Download Firmware HEX](https://img.shields.io/badge/Download-Firmware%20(.hex)%20v1.4.0-D97706?style=for-the-badge)](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/rove_joystick_firmware_v1.4.0.hex)

| Edition / Artifact | Direct Download | Size | SHA-256 Digest | Best For |
|---|---|---|---|---|
| **Full Windows Installer** | [`ROVE-Pilot-Console-Setup-v1.4.0.exe`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/ROVE-Pilot-Console-Setup-v1.4.0.exe) | `37.6 MB` | `6e9400ebeded6d8fd845b54cbd756811cd0ad1609810196e6702427a10effaf3` | Regular PC installations & clean in-place upgrades (preserves settings in `%APPDATA%`) |
| **Portable USB Edition** | [`ROVE-Pilot-Console-v1.4.0-portable.zip`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/ROVE-Pilot-Console-v1.4.0-portable.zip) | `51.4 MB` | `e7f2cc329436fdc54af3b7312ba01cd34acdc4fc727a2505d0a8d41cee290f72` | Running directly off a USB flash drive or folder (stores `appdata/` beside the EXE) |
| **Controller Firmware** | [`rove_joystick_firmware_v1.4.0.hex`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/rove_joystick_firmware_v1.4.0.hex) | `42.9 KB` | `71e8543aafb27a0dfe2e9ea9c843fc2b0fcdd32181117e48016dfd8fa827a778` | Bundled inside both desktop editions and delivered independently over OTA |

### All Releases — Quick Direct Links

| Version | Full Installer (`.exe`) | Portable USB (`.zip`) | Firmware (`.hex`) | Notes |
|---|---|---|---|---|
| **`v1.4.0`** *(Latest)* | [Download `.exe`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/ROVE-Pilot-Console-Setup-v1.4.0.exe) | [Download `.zip`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/ROVE-Pilot-Console-v1.4.0-portable.zip) | [Download `.hex`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.4.0/rove_joystick_firmware_v1.4.0.hex) | [v1.4.0](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/tag/v1.4.0) |
| **`v1.3.1`** | — | [Download `.zip`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.3.1/ROVE-Pilot-Console-v1.3.1-portable.zip) | [Download `.hex`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.3.1/rove_joystick_firmware_v1.3.1.hex) | [v1.3.1](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/tag/v1.3.1) |
| **`v1.3.0`** | — | [Download `.zip`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.3.0/ROVE-Pilot-Console-v1.3.0-portable.zip) | [Download `.hex`](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/download/v1.3.0/rove_joystick_firmware_v1.3.0.hex) | [v1.3.0](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/tag/v1.3.0) |

**Release Notes:** [`notes/v1.4.0.md`](notes/v1.4.0.md)

---

## System Architecture

The platform enforces strict **domain boundaries** across power, signal acquisition, deterministic control, output actuation, host diagnostics, and cloud release verification:

```mermaid
flowchart LR
  subgraph FIELD["Field & Power Zone"]
    PWR["External Supply<br/>Protection & Regulation"]
    JOY["Control Inputs<br/>4x Analog Axes + 2x Switches"]
    LOADS["8x Actuated Loads<br/>OUT1 .. OUT8"]
  end

  subgraph ISO["Isolation & Conditioning Barrier"]
    DCDC["Isolated Logic Supply<br/>Galvanic Power Separation"]
    ADC["External Precision ADC<br/>Dedicated Analog Acquisition"]
    INISO["Isolated Digital Input Stage<br/>Noise & Transient Barrier"]
    OUTISO["Isolated High-Side Stage<br/>Protected 8-Channel Drive"]
  end

  subgraph CORE["Real-Time Control Zone"]
    MCU["Control Core<br/>Non-Blocking Loop<br/>Integrity-Checked Memory"]
    ZERO["Zero-Capture Input<br/>Threshold-Guarded"]
  end

  subgraph HOST["PC & Maintenance Zone"]
    LINK["USB-Serial Bridge<br/>Telemetry + Direct Flashing"]
    APP["ROVE Pilot Console<br/>9-Page Desktop Suite"]
    STORAGE["Adaptive Storage<br/>%APPDATA% or USB appdata/"]
  end

  subgraph CLOUD["Release & OTA Channel"]
    MAN["Versioned Manifest<br/>latest.json"]
    ART["Verified Artifacts<br/>Installer + Portable + HEX"]
  end

  PWR --> DCDC
  DCDC --> MCU
  JOY --> ADC
  JOY --> INISO
  ADC -->|Digital Bus| MCU
  INISO --> MCU
  ZERO --> MCU
  MCU -->|8 Control Lines| OUTISO
  OUTISO --> LOADS
  MCU <-->|ASCII Protocol v1| LINK
  LINK <-->|Serial + Built-In Flasher| APP
  APP <--> STORAGE
  MAN -->|Version Check| APP
  ART -->|SHA-256 Verified Download| APP
```

---

## Deterministic Control Loop & Safety Pipeline

Every control cycle executes in a strict, bounded, **non-blocking order** so communication bursts, noisy inputs, or mode transitions can never stall safety enforcement or leave outputs in an ambiguous state:

```mermaid
flowchart TD
  A["1. Host Command Polling<br/>Strict parse + range validation"] --> B["2. Monotonic Timestamp Capture<br/>Overflow-safe link watchdog"]
  B --> C{"USB Link Timeout?"}
  C -->|Yes| D["Force Failsafe:<br/>Clear Sim • Outputs Safe • Return RUN"]
  C -->|No| E["3. Multi-Channel Input Acquisition<br/>External ADC + Link-Health Bit"]
  D --> E
  E --> F["4. Signal Conditioning & Filtering<br/>Zero / Deadband / Range / Debounce"]
  F --> G["5. Dynamic Role & 8x10 Routing Matrix<br/>Spare Channel Remap + Source Eval"]
  G --> H["6. Unified Safety Arbiter<br/>E-Stop • Lock Modes • Test Overrides"]
  H --> I["7. Actuate Physical Outputs<br/>OUT1 .. OUT8"]
  I --> J["8. 20 Hz Telemetry Broadcast<br/>Identical Output Truth"]
  J --> A
```

---

## Operating Modes & Safety State Machine

```mermaid
stateDiagram-v2
  [*] --> BOOT_SAFE : Power On (All Outputs LOW)
  BOOT_SAFE --> RUN_JOYSTICK : Integrity-Checked Config Loaded

  RUN_JOYSTICK --> TEST_NO_OUT : MODE 1 (Safe Logic Validation)
  TEST_NO_OUT --> RUN_JOYSTICK : MODE 0 / RESET

  RUN_JOYSTICK --> TEST_WITH_OUT : MODE 2 (Per-Channel HW Test)
  TEST_WITH_OUT --> RUN_JOYSTICK : MODE 0 / RESET / Timeout

  RUN_JOYSTICK --> SIM_GUI : MODE 3 (On-Screen / Gamepad)
  RUN_JOYSTICK --> SIM_KEYBOARD : MODE 4 (Keyboard Sim)
  SIM_GUI --> RUN_JOYSTICK : MODE 0 / Timeout
  SIM_KEYBOARD --> RUN_JOYSTICK : MODE 0 / Timeout

  RUN_JOYSTICK --> ESTOP_LATCHED : ESTOP_ON
  TEST_WITH_OUT --> ESTOP_LATCHED : ESTOP_ON
  SIM_GUI --> ESTOP_LATCHED : ESTOP_ON
  SIM_KEYBOARD --> ESTOP_LATCHED : ESTOP_ON
  ESTOP_LATCHED --> RUN_JOYSTICK : ESTOP_OFF / RESET
```

---

## Engineering Pillars

### 1. Custom Isolated Hardware Architecture
Purpose-built for harsh, electrically noisy robotics environments where inductive transients, long tether runs, and ground loops compromise unprotected designs:

| Engineering Domain | Architecture & Operational Value |
|---|---|
| **3-Zone Isolation Topology** | Physically and electrically partitioned **Field/Power**, **Control Logic**, and **Host PC** zones dramatically reduce cross-domain noise, ground bounce, and spurious resets. |
| **Hardened Power Conditioning** | Input fusing, reverse-polarity resilience, regulated field rail, bulk/local decoupling, and isolated logic power delivery protect the control core under dynamic load changes. |
| **Dedicated Analog Acquisition** | External multi-channel analog conversion with per-axis RC conditioning isolates sensitive joystick measurements from switching noise and ensures repeatable centering. |
| **Isolated Digital Inputs** | Galvanically isolated discrete switch channels decouple external operator pushbuttons from the low-voltage control domain. |
| **Protected 8-Channel Output Drive** | Optically isolated, protected high-side output stage drives eight independent field loads safely while shielding logic from inductive kickback and wiring faults. |
| **Single-Cable Host Interface** | Integrated USB-serial interface handles live telemetry, bidirectional configuration sync, diagnostics, and direct onboard firmware updates over one cable. |
| **Commissioning & Serviceability** | Clear terminal labeling, modular connectors, status indication, and dedicated isolation/test access points accelerate bench validation and field repairs. |

### 2. Safety-First Embedded Control Engineering
Designed as a deterministic, resource-disciplined control core suitable for unattended standalone operation:

- **Boot-Safe Guarantee:** All eight physical outputs initialize to a guaranteed safe OFF state before peripherals, persistent memory, or control logic become active.
- **Integrity-Checked Persistent Storage:** Complete configuration profile (calibration axes, deadbands, range gates, polarity, filter parameters, failsafe timeout, spare-channel role, output routing matrix, and zero-capture enable flag) stored in internal non-volatile memory with header magic, schema versioning, and **checksum validation** — automatically recovering to safe defaults on corruption or mismatch.
- **External ADC Link-Health Verification:** Protocol-level response validation distinguishes a valid full-scale analog reading from a disconnected or unpowered acquisition stage.
- **Multi-Stage Signal Conditioning:** Per-axis center/deadband/min/max gating, configurable button polarity, consecutive-sample confirmation, and non-blocking time-based debouncing prevent false actuation under vibration or electrical noise.
- **Threshold-Guarded Zero Capture:** Hardware zero-calibration requires a valid released state after boot plus high-confidence voltage threshold confirmation, and can be persistently enabled/disabled from the desktop console without removing hardware.
- **Software-Defined Spare Channel:** The 4th analog input can be reassigned purely by software to act independently (analog/threshold source) or as a drop-in replacement for any axis or button — enabling field adaptation with zero rewiring.
- **Single Source of Truth (`effectiveOutput`):** One shared arbitration function drives both physical output pins and telemetry reporting — ensuring the GUI always reflects actual hardware state across normal operation, E-Stop, lockouts, simulation, and test overrides.
- **Silent Keepalive & Safe Diagnostics:** `20 Hz` structured key-value telemetry paired with silent host keepalives keeps the live serial monitor clean and uncluttered while maintaining continuous watchdog supervision.

### 3. Resource Discipline & Runtime Footprint

The firmware leaves generous flash and memory headroom for future protocol extensions, safety logic, and field diagnostics — using static allocation inside the control loop:

```mermaid
xychart-beta
  title "Firmware Resource Budget (% of Available MCU Capacity)"
  x-axis ["Program Flash", "Runtime RAM"]
  y-axis "Utilization (%)" 0 --> 100
  bar [49, 47]
```

| Metric | Value | Engineering Implication |
|---|---|---|
| **Program Flash Utilization** | `~49%` used (`~51%` headroom) | Room for future features, diagnostics, and safety modules |
| **Static RAM Utilization** | `~47%` used (`~53%` headroom) | Wide stack safety margin; predictable runtime memory |
| **Control Loop Style** | Non-blocking monotonic scheduler | Fast serial command response with deterministic timing |
| **Telemetry Stream Rate** | `20 Hz` (`50 ms` interval) | Smooth real-time visualization without saturating serial bandwidth |
| **Failsafe Watchdog** | Configurable `100 – 10,000 ms` | Immediate return to safe standalone state on host loss |

---

## Desktop Engineering Console — Complete 9-Page Reference

**ROVE Pilot Console** replaces fragmented serial terminals, flash scripts, and manual spreadsheets with one high-contrast Windows application tailored for both R&D engineers and field technicians:

| # | Page | Role | Key Controls & Engineering Value |
|---|---|---|---|
| **1** | **Dashboard** | Live Operations & Safety | Serial connection management, **`Auto-load settings from board on connect`** toggle + manual **`Load Settings from Board`**, instant safety buttons (**Emergency Stop**, **Release E-Stop**, **Reset**, **Save Zero**, **Factory Reset**), live status cards (`MODE`, `USB LINK`, `E-STOP`, `LOCK`, `SAVE INPUT`, `ADC LINK`, `OUTPUTS`), persistent top status pills, and a smart **Pending Sync Banner** that triggers strictly when board-affecting parameters diverge locally. |
| **2** | **I/O Map & Live** | Real-Time Signal Tracing | Side-by-side live matrix linking every **Input** (`X`, `Y`, `Z`, `SP`, `BT1`, `BT2`, `SAVE_POS`, `USB LINK`) with raw reading, meaning, and **downstream outputs driven**, next to every **Output** (`OUT1..OUT8`) with mapped source ID, source label, live `ON`/`OFF` state, and plain-language status. Turns commissioning and fault isolation into a glance. |
| **3** | **Calibration & Mapping** | Tuning & Standalone Persistence | Configure failsafe timeout, button polarity, persistent **`SAVE_POS` enable/disable**, and dynamic **spare-channel role**. Full **Axes Calibration Table** (`Zero`, `Deadband`, `Min`, `Max`, live reading, suggested zero, one-click `Capture Zero`, safe-default deadband). Flexible **8-Channel Output Matrix**, bidirectional **Load from Board** / **Apply to Board**, JSON import/export, and reproducible bundle generation. |
| **4** | **Simulation & Control** | Hardware-in-the-Loop Bench Testing | Ten tactile manual triggers (`X±`, `Y±`, `Z±`, `SP±`, `BT1`, `BT2`) that automatically switch the controller into simulation mode and actuate real mapped outputs. Includes a **Live Feedback from Board** strip with **8 real-time `OUT1..OUT8` pills**, `Clear All Sim` & `Exit SIM -> RUN`, customizable **Keyboard Mapping** (press-key capture), and native **USB Gamepad / Joystick Mapping** (live axis/button capture). |
| **5** | **Firmware / Burn** | Zero-Toolchain Deployment | Clean scrollable workflow housing a **built-in direct firmware flasher** (no external flashing software or developer IDE on the client PC). Automatically closes/reopens the serial session around updates, displays live stage progress, generates complete deployment bundles, and offers **One-Click Complete Setup** (flash firmware → reconnect → push all settings → commit permanently). |
| **6** | **Updates (OTA)** | Dual-Edition Verified Updates | Displays app version, live board firmware version, **detected Edition** (`Installed` vs. `Portable`), and active data directory. Checks `latest.json` automatically or on demand, renders release notes, and provides three independent **SHA-256 verified** downloads: **Full Installer (`.exe`)**, **Portable Edition (`.zip`)**, and **Controller Firmware (`.hex`)** — with clean close-and-launch upgrades for the installer. |
| **7** | **Wiring / Guide** | Field Reference That Stays Live | Operator-friendly terminal guide paired with a **live Active Board Configuration panel** that updates instantaneously whenever settings are pulled from the controller, edited, or saved — displaying live `OUT1..OUT8` assignments, spare-channel role, polarity, and zero-capture state. |
| **8** | **About / Board Info** | System Overview | Concise summary of the custom control hardware design, safety-first embedded philosophy, and integrated desktop workflow directly inside the application. |
| **9** | **Settings / Logs** | Split-Pane Diagnostics Workbench | Draggable dual-pane layout keeps a high-speed **Serial Monitor** pinned on the left with **`Auto-scroll` freeze**, **`Pause` / `Resume (N)`** buffering (never pauses telemetry parsing or disk logging), **`Hide TELEM`** filter, log export, and a **permanently visible command bar**. The independently scrollable right pane hosts **Quick Commands**, **Test Modes**, **Per-Channel Output Test** (`OUT1..OUT8 ON/OFF` + `ALL OFF`, auto-switches to output test mode with live readout), **Application Log**, and a **Command Reference**. |

### Internal Software Architecture Highlights
- **Bidirectional Atomic Config Sync:** Reading active board settings parses the full configuration snapshot and updates **all 9 pages simultaneously** — guaranteeing edits always begin from the controller's true live state rather than stale local files.
- **Adaptive Dual-Edition Storage:** Installed builds store user configuration and logs under `%APPDATA%\ROVE-Pilot-Console\` so upgrades never erase calibration; Portable USB builds store `appdata/` right next to the executable so the entire workstation travels on one flash drive.
- **Thread-Safe Serial & Logging Engine:** Dedicated background I/O thread with queued TX, silent keepalive, guarded UI signal dispatch, automatic session logging to disk, and deterministic clean teardown on exit.
- **Independent Cryptographic Verification:** Every downloaded binary — installer, portable archive, or firmware image — is validated against its published `SHA-256` digest before it can be executed or flashed.

---

## Serial Protocol Overview (`PROTO_VER=1`)

Human-readable, line-delimited ASCII protocol designed for both automated desktop control and transparent bench diagnostics:

| Category | Capabilities |
|---|---|
| **Discovery & Health** | Connectivity probe, silent host keepalive, firmware/protocol identity, runtime status snapshot, full config readback, self-documenting command help |
| **Acquisition & Diagnostics** | On-demand single telemetry frame, continuous stream toggle, raw analog-bus link diagnostic, multi-pin voltage/pull diagnostic |
| **Safety & Mode Control** | Mode switching (`RUN`, `TEST_NO_OUT`, `TEST_WITH_OUT`, `SIM_GUI`, `SIM_KEYBOARD`), latched locks (`NONE`, `INPUTS`, `OUTPUTS`, `BOTH`), E-Stop assert/release, runtime reset, factory reset |
| **Persistent Calibration** | Zero capture, explicit commit, boot auto-zero toggle, failsafe timeout, input polarity, zero-button enable/disable, spare-channel role, per-axis calibration, per-output routing |
| **Bench Simulation & Test** | Per-source simulation inputs, bulk simulation clear, per-channel hardware output override, bulk output clear |

---

## Verified OTA Release Flow

```mermaid
flowchart LR
  A["1. Desktop App<br/>Startup / Check Updates"] --> B["2. Fetch Manifest<br/>latest.json"]
  B --> C["3. Independent Version Check<br/>App • Portable • Firmware"]
  C --> D["4. Stream Artifact<br/>Save to temp .part file"]
  D --> E{"5. SHA-256 Match?"}
  E -->|Yes| F["6. Atomic Finalize<br/>Rename .part to final file"]
  F --> G["Install .exe (auto-close)<br/>Extract .zip • Flash .hex"]
  E -->|No| H["Abort Safely<br/>Delete .part file"]
```

---

## Repository Structure

### Split-Repository Engineering Model

| Repository | Visibility | Responsibility |
|---|---|---|
| `ROVE-Joystick-Control` | **Private** | Complete engineering source: hardware design files, embedded firmware, desktop source code, packaging pipelines, specifications, and validation tooling. |
| `ROVE-Joystick-Releases` *(this repo)* | **Public** | Distribution & OTA channel only (zero source code): versioned manifests, compiled binaries, firmware images, checksums, and release notes. |

### Public Release Repository Layout

```text
ROVE-Joystick-Releases/
├── latest.json              # Active OTA manifest (app installer, portable zip, firmware hex + SHA-256)
├── notes/
│   └── v1.4.0.md            # Versioned release notes (v1.3.x archived alongside)
├── app/                     # Historical desktop package metadata / assets
├── firmware/                # Historical firmware release assets
└── README.md                # Technical overview & release documentation
```

*(Compiled binary assets for each version are hosted under GitHub Releases tags with published byte sizes and `SHA-256` digests.)*

---

## Getting Started

1. **Choose your edition** from the [`v1.4.0` Release Page](https://github.com/medofadel100/ROVE-Joystick-Releases/releases/tag/v1.4.0):
   - **PC Installation:** Run `ROVE-Pilot-Console-Setup-v1.4.0.exe` (upgrades previous installations smoothly while keeping saved settings).
   - **USB Flash Drive:** Extract `ROVE-Pilot-Console-v1.4.0-portable.zip` to any folder or flash drive and run `ROVE-Pilot-Console.exe`.
2. **Connect** the controller over USB, open **Dashboard**, select the serial port, and click **CONNECT**.
3. Active controller settings automatically synchronize across every page.
4. Use **Updates** anytime to check and pull verified updates for either the desktop console or controller firmware independently.

---

## Manual Downloads

All releases and historical versions:  
https://github.com/medofadel100/ROVE-Joystick-Releases/releases

---

## Author

**Ahmed Fadel**  
*R&D Engineer*
