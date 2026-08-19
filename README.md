<p align="right"><b>한국어</b> | <a href="README.en.md">English</a></p>
<p align="center">
  <img src="docs/images/logo.png" width="120" alt="Senbrino"/>
</p>
<h1 align="center">Senbrino PLC</h1>
<p align="center">아두이노 호환 보드를 <b>PLC 처럼</b> 쓰게 해 주는 래더 개발 환경</p>
<p align="center">
  <a href="https://github.com/going-kr/Release.Senbrino/releases/latest"><b>⬇ Senbrino-win-Setup.exe 내려받기</b></a>
  &nbsp;·&nbsp; Windows 10/11 x64 &nbsp;·&nbsp; 한국어 / English UI
</p>

---

이 저장소는 **설치 파일과 자동 업데이트 산출물만** 배포합니다. 소스 코드는 비공개로 관리됩니다.

## Senbrino 는 무엇인가

**Senbrino** 는 [Going](https://github.com/going-kr) 의 산업용 아두이노 PLC 개발 도구입니다. PLC 엔지니어에게 익숙한 **래더(LD)** 로 프로그램을 짜면, Senbrino 가 이를 Arduino C++ 로 생성해 컴파일·업로드하고, 같은 시리얼 링크로 **실시간 모니터링과 진단**까지 수행합니다. 자사 보드 **GO-RP2040-CB08** 과 GO-LINK 확장 모듈을 기본 지원하며, Arduino Due · Mega2560 · Raspberry Pi Pico 같은 범용 보드도 보드 패키지로 붙습니다.

<p align="center"><img src="docs/images/ladder.png" width="900" alt="래더 편집기"/></p>

## 주요 기능

### 래더 편집기 — 익숙한 문법, 심볼 기반
접점·코일·펑션(TON/TOFF/CTU/CTD/SETOUT/RSTOUT/MCS…)·병렬 분기·에지 검출을 키보드와 마우스로 배치합니다. 주소(P0, M10, D127…) 대신 **심볼 이름**으로 작성하고, 저장 시 **정적 린트**가 이중 코일·끊긴 렁·래치 미해제·리셋 없는 카운터·미정의 이름·설정값 범위 이탈을 잡아 줍니다.

### 심볼 테이블
이름 ↔ 주소 매핑, 경로·설명·단위·접근권한, 그리고 **유지(retentive) 심볼** — 체크 하나로 값이 보드 영속 메모리에 자동 저장·복원됩니다.

<p align="center"><img src="docs/images/symbols.png" width="900" alt="심볼"/></p>

### 보드 패키지 & I/O 매핑 — GO-RP2040-CB08 과 GO-LINK 확장
메인 보드의 IN/OUT/ADC/DAC 와 확장 슬롯(릴레이 출력 RY08 · 입력 IN08 등)을 카드로 장착하면 PLC 주소가 자동으로 배정됩니다. 로터리 스위치 위치가 곧 슬롯 번호. 보드 패키지(`board.xml` + 드라이버)는 **보드 관리**에서 가져오기·복제·편집할 수 있어 새 하드웨어도 앱 코드 수정 없이 붙습니다.

<p align="center"><img src="docs/images/project.png" width="900" alt="프로젝트 · 보드 구성"/></p>
<p align="center">
  <img src="docs/images/io-mapping.png" width="445" alt="I/O 매핑"/>
  <img src="docs/images/board-manager.png" width="445" alt="보드 관리"/>
</p>

### 코드 생성 & 빌드 — 결과물이 그대로 Arduino 스케치
래더·심볼·핀 정의·통신 구성에서 `Ladder.ino` `Symbols.h` `Peripheral.ino` `Communication.ino` 를 매 빌드 재생성하고, 내장 **arduino-cli** 로 컴파일·업로드합니다. 손코딩이 필요하면 `Logic.ino` 한 곳에 C++ 를 쓰면 되고(덮어쓰지 않음), 컴파일 에러는 **래더 셀 좌표로 역매핑**되어 표시됩니다.

<p align="center"><img src="docs/images/code.png" width="900" alt="생성 코드"/></p>

### 실시간 모니터링 & 진단
같은 USB 링크로 접점·코일·타이머·워드 값을 **래더 위에 실시간 표시**합니다. 진단 모드에서는 허가한 주소만 골라 값을 **강제(force)** 하거나 쓸 수 있고 — 허가하지 않은 주소는 장비가 거부합니다(fail-closed). 안전 관련 심볼(비상정지·인터록)은 다이얼로그가 표시해 줍니다.

<p align="center"><img src="docs/images/monitor.png" width="900" alt="실시간 모니터링"/></p>
<p align="center"><img src="docs/images/diag-arm.png" width="445" alt="진단 시작: 쓰기 허가"/></p>

### 통신 — Modbus RTU/TCP 슬레이브 · 마스터
보드가 선언한 시리얼/이더넷 포트에 Modbus 장치를 붙입니다. 슬레이브는 PLC 메모리를 그대로 노출하고, 마스터는 모니터(폴링 블록)·바인드(원격↔로컬 매핑) 표로 상대 장비를 읽고 씁니다. W5500 이더넷은 유계화된 자가 회복(워치독·스택 재기동)을 갖췄습니다.

<p align="center"><img src="docs/images/modbus-tcp.png" width="520" alt="Modbus TCP 슬레이브 설정"/></p>

### AI 워크플로우 (MCP)
Senbrino 는 **MCP 서버**를 내장해 Claude Code · Codex 같은 AI 코딩 도구가 래더·심볼·통신·보드를 도구 호출로 읽고 씁니다. 인터뷰 → 설계 → 계획 → 구현 → 검증 단계와 산출물 진행이 AI 페이지에 표시되고, 진단 모드에서는 AI 가 허가된 범위 안에서 장비 값을 읽고 실험합니다.

<p align="center"><img src="docs/images/ai.png" width="900" alt="AI 진행 상태"/></p>

## 지원 보드

| 보드 | 비고 |
|---|---|
| **GO-RP2040-CB08** (Going) | 자사 메인보드. IN 4 · OUT 4 · ADC 2 · DAC 2, 이더넷(W5500), CH1/CH2 시리얼, ID 로터리 스위치, EEPROM 유지 메모리, **GO-LINK 확장 모듈**(RY08 릴레이 출력 · IN08 입력 등) |
| Arduino Due | 표준 이더넷 쉴드, 12bit ADC/DAC |
| Arduino Mega2560 | 표준 이더넷 쉴드, 내장 EEPROM 유지 메모리 |
| Raspberry Pi Pico | W5500 모듈 |
| 그 외 | 보드 패키지(`board.xml` + `board.cpp` 드라이버)를 작성해 추가 |

## 설치

1. [최신 릴리스](https://github.com/going-kr/Release.Senbrino/releases/latest) 에서 **`Senbrino-win-Setup.exe`** 를 내려받아 실행합니다.
2. 설치기는 서명되어 있지 않아 Windows SmartScreen 경고가 뜰 수 있습니다 → **"추가 정보" → "실행"**.
3. .NET 9 데스크톱 런타임이 없으면 설치기가 자동으로 내려받아 설치합니다(관리자 확인 창이 한 번 뜰 수 있음).
4. 사용자 계정 아래(`%LocalAppData%\Senbrino`)에 설치되며 관리자 권한이 필요 없습니다. 첫 실행 시 arduino-cli 설치를 안내합니다.

## 업데이트

설치된 앱은 시작 시 새 버전을 조용히 확인하고, **도움말 › 업데이트 확인** 에서 내려받아 재시작합니다. 이 페이지에서 다시 내려받을 필요가 없습니다.

## 릴리스 파일 안내

| 파일 | 용도 |
|---|---|
| `Senbrino-win-Setup.exe` | **처음 설치 시 받는 파일** |
| `Senbrino-x.y.z-full.nupkg`, `*-delta.nupkg` | 자동 업데이트 패키지 — 직접 받지 않음 |
| `RELEASES`, `releases.win.json`, `assets.win.json` | 자동 업데이트 메타데이터 |

## 문의

버그·요청은 이 저장소의 [Issues](https://github.com/going-kr/Release.Senbrino/issues) 에 남겨 주세요.

---

© Going. All rights reserved. 바이너리는 있는 그대로 제공됩니다. [NOTICE.md](NOTICE.md) 참고.
