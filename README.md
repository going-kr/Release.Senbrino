# Senbrino PLC — Releases

**Senbrino** 는 아두이노 호환 보드를 PLC 처럼 쓰게 해 주는 래더 개발 환경입니다 — 래더 편집 · 심볼 · Arduino 코드 생성 · 시리얼 모니터/진단 · Modbus RTU/TCP · 보드 패키지 · AI 워크플로우(MCP). 이 저장소는 **설치 파일과 자동 업데이트 산출물만** 배포합니다. 소스 코드는 비공개로 관리됩니다.

> **Senbrino** turns Arduino-compatible boards into a PLC-style controller — ladder editor, symbols, Arduino code generation, serial monitor/diagnostics, Modbus RTU/TCP, board packages, AI workflow (MCP). This repository distributes **installers and auto-update artifacts only**; the source code is maintained privately.

---

## 설치 / Install

1. [최신 릴리스](https://github.com/going-kr/Release.Senbrino/releases/latest) 에서 **`Senbrino-win-Setup.exe`** 를 내려받아 실행합니다.
2. 설치기는 서명되어 있지 않아 Windows SmartScreen 경고가 뜰 수 있습니다 → **"추가 정보" → "실행"**.
3. .NET 9 데스크톱 런타임이 없으면 설치기가 자동으로 내려받아 설치합니다(관리자 확인 창이 한 번 뜰 수 있음).
4. 앱은 사용자 계정 아래(`%LocalAppData%\Senbrino`)에 설치되며 관리자 권한이 필요 없습니다.

Download **`Senbrino-win-Setup.exe`** from the [latest release](https://github.com/going-kr/Release.Senbrino/releases/latest) and run it. The installer is unsigned — if SmartScreen warns, choose **"More info" → "Run anyway"**. The .NET 9 Desktop Runtime is installed automatically if missing. The app installs per-user (`%LocalAppData%\Senbrino`), no admin rights required.

## 업데이트 / Update

설치된 앱은 시작 시 새 버전을 조용히 확인하고, **도움말 › 업데이트 확인** 에서 내려받아 재시작합니다. 이 페이지에서 다시 내려받을 필요가 없습니다.

The installed app checks for updates on startup; use **Help › Check for Updates** to download and restart. No manual re-download needed.

## 요구사항 / Requirements

| | |
|---|---|
| OS | Windows 10 / 11 (x64) |
| .NET | 9.0 Desktop Runtime — 설치기가 자동 설치 / installed by the setup if missing |
| arduino-cli | 첫 실행 시 앱이 안내에 따라 자동 설치 / installed on first run (guided) |
| 보드 / Boards | Arduino Due, Mega2560, Raspberry Pi Pico(W5500), GO-RP2040-CB08 등 — 보드 코어는 앱 안에서 설치 |

## 릴리스 파일 안내 / Release assets

| 파일 / File | 용도 / Purpose |
|---|---|
| `Senbrino-win-Setup.exe` | **처음 설치 시 받는 파일** / first-time installer |
| `Senbrino-x.y.z-full.nupkg`, `*-delta.nupkg` | 자동 업데이트 패키지 — 직접 받지 않음 / auto-update packages, not for manual download |
| `RELEASES`, `releases.win.json`, `assets.win.json` | 자동 업데이트 메타데이터 / auto-update metadata |

## 문의 / Feedback

버그·요청은 이 저장소의 [Issues](https://github.com/going-kr/Release.Senbrino/issues) 에 남겨 주세요. / Please file bugs and requests in this repository's Issues.

---

© Going. All rights reserved. Binaries are provided as-is; see [NOTICE.md](NOTICE.md).
