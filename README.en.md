<p align="right"><a href="README.md">한국어</a> | <b>English</b></p>
<p align="center">
  <img src="docs/images/logo.png" width="120" alt="Senbrino"/>
</p>
<h1 align="center">Senbrino PLC</h1>
<p align="center">A ladder-logic development environment that turns Arduino-compatible boards into a <b>PLC</b></p>
<p align="center">
  <a href="https://github.com/going-kr/Release.Senbrino/releases/latest"><b>⬇ Download Senbrino-win-Setup.exe</b></a> &nbsp;·&nbsp; <a href="https://intosen.com/senbrino/"><b>Product page</b></a>
  &nbsp;·&nbsp; Windows 10/11 x64 &nbsp;·&nbsp; Korean / English UI
</p>

---

This repository distributes installers and auto-update artifacts only. The source code is kept private.

## What is Senbrino

Senbrino is [Going](https://github.com/going-kr)'s industrial Arduino-PLC toolchain. You write your program in ladder logic (LD), the notation PLC engineers already know, and Senbrino generates the Arduino C++, compiles it, and uploads it to the board. The same serial link then carries live monitoring and diagnostics. Going's own GO-RP2040-CB08 board with its GO-LINK expansion modules, along with the compact GO-Pico-IO8R, are supported out of the box, and generic boards such as the Arduino Due, Mega2560 and Raspberry Pi Pico can be added through board packages.

<p align="center"><img src="docs/images/ladder.png" width="900" alt="Ladder editor"/></p>

## Features

### Ladder editor
Place contacts, coils, function blocks (TON/TOFF/CTU/CTD/SETOUT/RSTOUT/MCS and more), parallel branches and edge detection with keyboard and mouse. You write against symbol names rather than raw addresses like P0, M10 or D127. Each save runs a static linter that catches double coils, broken rungs, latches that are never released, counters without a reset, undefined names and out-of-range presets.

### Symbol table
Maps names to addresses, along with path, description, unit and access rights. Mark a symbol as retentive and its value is persisted to on-board memory and restored at boot.

<p align="center"><img src="docs/images/symbols.png" width="900" alt="Symbols"/></p>

### Board packages and I/O mapping
Attach the main board's IN/OUT/ADC/DAC and expansion-slot cards (relay-output RY08, input IN08, and so on) and PLC addresses are assigned automatically. The slot number simply follows the card's rotary switch. Board packages (`board.xml` plus a driver) can be imported, duplicated and edited in Board Manager, so supporting new hardware doesn't require changes to the app itself.

<p align="center"><img src="docs/images/project.png" width="900" alt="Project · board configuration"/></p>
<p align="center">
  <img src="docs/images/io-mapping.png" width="445" alt="I/O mapping"/>
  <img src="docs/images/board-manager.png" width="445" alt="Board Manager"/>
</p>

### Code generation and build
Every build regenerates `Ladder.ino`, `Symbols.h`, `Peripheral.ino` and `Communication.ino` from the ladder, symbols, pin definitions and communication settings, then compiles and uploads with the bundled arduino-cli. The output is a plain Arduino sketch. If you need hand-written code, it goes in a single file, `Logic.ino`, which the build never overwrites. Compile errors are traced back to the ladder cell they came from.

<p align="center"><img src="docs/images/code.png" width="900" alt="Generated code"/></p>

### Live monitoring and diagnostics
Over the same USB link used for upload, contact, coil, timer and word values are shown live on the ladder. In diagnostics mode you choose exactly which addresses may be forced or written; the board rejects everything else (fail-closed). Safety-related symbols such as E-stops and interlocks are flagged in the permission dialog.

<p align="center"><img src="docs/images/monitor.png" width="900" alt="Live monitoring"/></p>
<p align="center"><img src="docs/images/diag-arm.png" width="445" alt="Start diagnostics: write permission"/></p>

### Communication: Modbus RTU/TCP
Attach Modbus devices to whatever serial or Ethernet ports the board declares. As a slave, PLC memory is exposed directly; as a master, remote devices are read and written through monitor (polling block) and bind (remote-to-local mapping) tables. The W5500 Ethernet stack includes a watchdog and stack restart, so it recovers on its own when something goes wrong.

<p align="center"><img src="docs/images/modbus-tcp.png" width="520" alt="Modbus TCP slave settings"/></p>

### AI workflow (MCP)
Senbrino has a built-in MCP server, which lets AI coding tools such as Claude Code and Codex read and edit ladder, symbols, communication and board configuration through tool calls. The AI page tracks progress through the interview, design, plan, implementation and verification phases along with their artifacts. In diagnostics mode the AI can read device values and experiment, but only within the range you have allowed.

<p align="center"><img src="docs/images/ai.png" width="900" alt="AI progress"/></p>

## Supported boards

| Board | Notes |
|---|---|
| **GO-RP2040-CB08** (Going) | Going's main board. IN 4 · OUT 4 · ADC 2 · DAC 2, Ethernet (W5500), CH1/CH2 serial, ID rotary switch, EEPROM retentive memory, GO-LINK expansion modules (RY08 relay output, IN08 input, and more) |
| **GO-Pico-IO8R** (Going) | Going's compact board. IN 4 (opto-isolated, DC 9–24 V) · OUT 4 (relay contacts, AC 250 V / DC 30 V, 5 A) · ADC 2 (12-bit), CH1 RS232C, CH2 RS485, ID rotary switch. No Ethernet, expansion modules or retentive memory, so Modbus RTU only |
| Arduino Due | Standard Ethernet shield, 12-bit ADC/DAC |
| Arduino Mega2560 | Standard Ethernet shield, built-in EEPROM retentive memory |
| Raspberry Pi Pico | W5500 module |
| Others | Add by writing a board package (`board.xml` + `board.cpp` driver) |

## Install

1. Download `Senbrino-win-Setup.exe` from the [latest release](https://github.com/going-kr/Release.Senbrino/releases/latest) and run it.
2. The installer isn't code-signed, so Windows SmartScreen may warn. Choose "More info", then "Run anyway".
3. If the .NET 9 Desktop Runtime is missing, the installer downloads and installs it for you. A one-time admin prompt may appear.
4. The app installs per-user under `%LocalAppData%\Senbrino`, so no admin rights are needed. First run walks you through setting up arduino-cli.

## Update

Once installed, the app checks for a new version at startup. Download and restart from Help › Check for Updates; there's no need to come back to this page.

## Release assets

| File | Purpose |
|---|---|
| `Senbrino-win-Setup.exe` | **The file to download for a first install** |
| `Senbrino-x.y.z-full.nupkg`, `*-delta.nupkg` | Auto-update packages, not meant for manual download |
| `RELEASES`, `releases.win.json`, `assets.win.json` | Auto-update metadata |

## Feedback

Please file bugs and requests in this repository's [Issues](https://github.com/going-kr/Release.Senbrino/issues).

---

© Going. All rights reserved. Binaries are provided as-is; see [NOTICE.md](NOTICE.md).
