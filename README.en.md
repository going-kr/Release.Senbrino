<p align="right"><a href="README.md">한국어</a> | <b>English</b></p>
<p align="center">
  <img src="docs/images/logo.png" width="120" alt="Senbrino"/>
</p>
<h1 align="center">Senbrino PLC</h1>
<p align="center">Ladder-logic development environment that turns Arduino-compatible boards into a <b>PLC</b></p>
<p align="center">
  <a href="https://github.com/going-kr/Release.Senbrino/releases/latest"><b>⬇ Download Senbrino-win-Setup.exe</b></a>
  &nbsp;·&nbsp; Windows 10/11 x64 &nbsp;·&nbsp; Korean / English UI
</p>

---

This repository distributes **installers and auto-update artifacts only**. The source code is maintained privately.

## What is Senbrino

**Senbrino** is [Going](https://github.com/going-kr)'s industrial Arduino-PLC toolchain. Write your program in **ladder logic (LD)** — the notation PLC engineers already know — and Senbrino generates Arduino C++, compiles and uploads it, then **monitors and diagnoses** the running board over the same serial link. Going's **GO-RP2040-CB08** board and GO-LINK expansion modules are supported out of the box; generic boards such as Arduino Due, Mega2560 and Raspberry Pi Pico attach through board packages.

<p align="center"><img src="docs/images/ladder.png" width="900" alt="Ladder editor"/></p>

## Features

### Ladder editor — familiar notation, symbol-based
Place contacts, coils, function blocks (TON/TOFF/CTU/CTD/SETOUT/RSTOUT/MCS…), parallel branches and edge detection with keyboard and mouse. Write with **symbol names** instead of raw addresses (P0, M10, D127…), and a **static linter** catches double coils, broken rungs, unreleased latches, counters without reset, undefined names and out-of-range presets on save.

### Symbol table
Name ↔ address mapping with path, description, unit and access, plus **retentive symbols** — one checkbox and the value is persisted to on-board memory and restored on boot.

<p align="center"><img src="docs/images/symbols.png" width="900" alt="Symbols"/></p>

### Board packages & I/O mapping — GO-RP2040-CB08 and GO-LINK expansions
Attach the main board's IN/OUT/ADC/DAC and expansion slots (relay-output RY08, input IN08, …) as cards and PLC addresses are assigned automatically; the rotary-switch position is the slot number. Board packages (`board.xml` + driver) can be imported, duplicated and edited in **Board Manager**, so new hardware needs no changes to the app.

<p align="center"><img src="docs/images/project.png" width="900" alt="Project · board configuration"/></p>
<p align="center">
  <img src="docs/images/io-mapping.png" width="445" alt="I/O mapping"/>
  <img src="docs/images/board-manager.png" width="445" alt="Board Manager"/>
</p>

### Code generation & build — the output is a plain Arduino sketch
Every build regenerates `Ladder.ino` `Symbols.h` `Peripheral.ino` `Communication.ino` from ladder, symbols, pin definitions and communication settings, then compiles and uploads with the bundled **arduino-cli**. Hand-written C++ goes in one place, `Logic.ino` (never overwritten). Compile errors are **mapped back to ladder cells**.

<p align="center"><img src="docs/images/code.png" width="900" alt="Generated code"/></p>

### Live monitoring & diagnostics
Contact, coil, timer and word values are shown **live on the ladder** over the same USB link. In diagnostics mode you pick exactly which addresses may be **forced** or written — the board rejects everything else (fail-closed). Safety-related symbols (E-stop, interlocks) are flagged in the dialog.

<p align="center"><img src="docs/images/monitor.png" width="900" alt="Live monitoring"/></p>
<p align="center"><img src="docs/images/diag-arm.png" width="445" alt="Start diagnostics: write permission"/></p>

### Communication — Modbus RTU/TCP slave · master
Attach Modbus devices to the serial/Ethernet ports the board declares. Slaves expose PLC memory directly; masters read and write remote devices through monitor (polling block) and bind (remote ↔ local) tables. W5500 Ethernet has bounded self-recovery (watchdog, stack restart).

<p align="center"><img src="docs/images/modbus-tcp.png" width="520" alt="Modbus TCP slave settings"/></p>

### AI workflow (MCP)
Senbrino embeds an **MCP server** so AI coding tools such as Claude Code and Codex can read and edit ladder, symbols, comms and boards through tool calls. The AI page tracks interview → design → plan → implement → verify phases and artifacts, and in diagnostics mode the AI can read and experiment with device values within the allowed range.

<p align="center"><img src="docs/images/ai.png" width="900" alt="AI progress"/></p>

## Supported boards

| Board | Notes |
|---|---|
| **GO-RP2040-CB08** (Going) | Going's main board. IN 4 · OUT 4 · ADC 2 · DAC 2, Ethernet (W5500), CH1/CH2 serial, ID rotary switch, EEPROM retentive memory, **GO-LINK expansion modules** (RY08 relay output, IN08 input, …) |
| Arduino Due | Standard Ethernet shield, 12-bit ADC/DAC |
| Arduino Mega2560 | Standard Ethernet shield, built-in EEPROM retentive memory |
| Raspberry Pi Pico | W5500 module |
| Others | Add by writing a board package (`board.xml` + `board.cpp` driver) |

## Install

1. Download **`Senbrino-win-Setup.exe`** from the [latest release](https://github.com/going-kr/Release.Senbrino/releases/latest) and run it.
2. The installer is unsigned — if Windows SmartScreen warns, choose **"More info" → "Run anyway"**.
3. The .NET 9 Desktop Runtime is downloaded and installed automatically if missing (a one-time admin prompt may appear).
4. The app installs per-user (`%LocalAppData%\Senbrino`), no admin rights required. arduino-cli setup is guided on first run.

## Update

The installed app checks for a new version quietly on startup; use **Help › Check for Updates** to download and restart. No need to come back here.

## Release assets

| File | Purpose |
|---|---|
| `Senbrino-win-Setup.exe` | **The file to download for a first install** |
| `Senbrino-x.y.z-full.nupkg`, `*-delta.nupkg` | Auto-update packages — not for manual download |
| `RELEASES`, `releases.win.json`, `assets.win.json` | Auto-update metadata |

## Feedback

Please file bugs and requests in this repository's [Issues](https://github.com/going-kr/Release.Senbrino/issues).

---

© Going. All rights reserved. Binaries are provided as-is; see [NOTICE.md](NOTICE.md).
