<p align="right"><b>한국어</b> | <a href="README.en.md">English</a></p>
<p align="center">
  <img src="docs/images/logo.png" width="120" alt="Senbrino"/>
</p>
<h1 align="center">Senbrino PLC</h1>
<p align="center">아두이노 호환 보드를 <b>PLC처럼</b> 쓰게 해주는 래더 개발 환경</p>
<p align="center">
  <a href="https://github.com/going-kr/Release.Senbrino/releases/latest"><b>⬇ Senbrino-win-Setup.exe 내려받기</b></a> &nbsp;·&nbsp; <a href="https://intosen.com/senbrino/"><b>제품 페이지</b></a>
  &nbsp;·&nbsp; Windows 10/11 x64 &nbsp;·&nbsp; 한국어 / English UI
</p>

---

이 저장소는 설치 파일과 자동 업데이트 산출물만 배포합니다. 소스 코드는 비공개로 관리하고 있습니다.

## Senbrino는 무엇인가

Senbrino는 [Going](https://github.com/going-kr)에서 만드는 산업용 아두이노 PLC 개발 도구입니다. PLC 엔지니어에게 익숙한 래더(LD)로 프로그램을 작성하면 Senbrino가 Arduino C++ 코드를 생성해서 컴파일하고 보드에 업로드합니다. 업로드에 쓴 시리얼 연결로 실시간 모니터링과 진단까지 할 수 있습니다. 자사 보드인 GO-RP2040-CB08과 GO-LINK 확장 모듈, 그리고 컴팩트 모델 GO-Pico-IO8R을 기본 지원하고, Arduino Due, Mega2560, Raspberry Pi Pico 같은 범용 보드도 보드 패키지를 붙여서 쓸 수 있습니다.

<p align="center"><img src="docs/images/ladder.png" width="900" alt="래더 편집기"/></p>

## 주요 기능

### 래더 편집기
접점, 코일, 펑션(TON/TOFF/CTU/CTD/SETOUT/RSTOUT/MCS 등), 병렬 분기, 에지 검출을 키보드와 마우스로 배치합니다. P0, M10, D127 같은 주소 대신 심볼 이름으로 작성할 수 있고, 저장할 때마다 정적 린트가 돌면서 이중 코일, 끊긴 렁, 해제되지 않는 래치, 리셋 없는 카운터, 미정의 이름, 범위를 벗어난 설정값 같은 문제를 찾아냅니다.

### 심볼 테이블
이름과 주소의 매핑에 경로, 설명, 단위, 접근권한을 붙여서 관리합니다. 심볼을 유지(retentive)로 지정하면 값이 보드의 영속 메모리에 저장되고 부팅할 때 복원됩니다.

<p align="center"><img src="docs/images/symbols.png" width="900" alt="심볼"/></p>

### 보드 패키지와 I/O 매핑
메인 보드의 IN/OUT/ADC/DAC와 확장 슬롯에 릴레이 출력 RY08, 입력 IN08 같은 카드를 장착하면 PLC 주소가 자동으로 배정됩니다. 슬롯 번호는 카드의 로터리 스위치 위치를 그대로 따릅니다. 보드 패키지(`board.xml` + 드라이버)는 보드 관리 화면에서 가져오기, 복제, 편집이 가능해서 새 하드웨어를 붙일 때 앱 코드를 고칠 필요가 없습니다.

<p align="center"><img src="docs/images/project.png" width="900" alt="프로젝트 · 보드 구성"/></p>
<p align="center">
  <img src="docs/images/io-mapping.png" width="445" alt="I/O 매핑"/>
  <img src="docs/images/board-manager.png" width="445" alt="보드 관리"/>
</p>

### 코드 생성과 빌드
빌드할 때마다 래더, 심볼, 핀 정의, 통신 구성에서 `Ladder.ino`, `Symbols.h`, `Peripheral.ino`, `Communication.ino`를 다시 생성하고, 내장된 arduino-cli로 컴파일해서 업로드합니다. 결과물은 평범한 Arduino 스케치입니다. 손으로 코드를 써야 할 부분이 있으면 `Logic.ino` 한 파일에 C++를 쓰면 되고, 이 파일은 빌드가 덮어쓰지 않습니다. 컴파일 에러가 나면 해당하는 래더 셀 위치를 되짚어서 알려줍니다.

<p align="center"><img src="docs/images/code.png" width="900" alt="생성 코드"/></p>

### 실시간 모니터링과 진단
업로드에 쓰는 USB 연결 그대로, 접점·코일·타이머·워드 값을 래더 위에 실시간으로 표시합니다. 진단 모드에서는 미리 허가한 주소에 한해 값을 강제(force)하거나 쓸 수 있습니다. 허가하지 않은 주소는 장비 쪽에서 거부하도록(fail-closed) 되어 있고, 비상정지나 인터록처럼 안전에 관련된 심볼은 허가 다이얼로그에 따로 표시됩니다.

<p align="center"><img src="docs/images/monitor.png" width="900" alt="실시간 모니터링"/></p>
<p align="center"><img src="docs/images/diag-arm.png" width="445" alt="진단 시작: 쓰기 허가"/></p>

### 통신: Modbus RTU/TCP
보드가 선언한 시리얼/이더넷 포트에 Modbus 장치를 붙입니다. 슬레이브로 쓰면 PLC 메모리가 그대로 노출되고, 마스터로 쓰면 모니터(폴링 블록)와 바인드(원격↔로컬 매핑) 표를 통해 상대 장비를 읽고 씁니다. W5500 이더넷에는 워치독과 스택 재기동이 들어 있어 문제가 생겨도 스스로 복구합니다.

<p align="center"><img src="docs/images/modbus-tcp.png" width="520" alt="Modbus TCP 슬레이브 설정"/></p>

### AI 워크플로우 (MCP)
Senbrino에는 MCP 서버가 내장되어 있어서, Claude Code나 Codex 같은 AI 코딩 도구가 래더·심볼·통신·보드 구성을 도구 호출로 읽고 쓸 수 있습니다. 인터뷰, 설계, 계획, 구현, 검증으로 이어지는 진행 단계와 산출물은 AI 페이지에서 확인합니다. 진단 모드에서는 AI도 허가된 범위 안에서만 장비 값을 읽고 실험합니다.

<p align="center"><img src="docs/images/ai.png" width="900" alt="AI 진행 상태"/></p>

## 지원 보드

| 보드 | 비고 |
|---|---|
| **GO-RP2040-CB08** (Going) | 자사 메인보드. IN 4 · OUT 4 · ADC 2 · DAC 2, 이더넷(W5500), CH1/CH2 시리얼, ID 로터리 스위치, EEPROM 유지 메모리, GO-LINK 확장 모듈(RY08 릴레이 출력, IN08 입력 등) |
| **GO-Pico-IO8R** (Going) | 자사 컴팩트 보드. IN 4(포토커플러 절연, DC9~24V) · OUT 4(릴레이 접점, AC250V/DC30V 5A) · ADC 2(12bit), CH1 RS232C, CH2 RS485, ID 로터리 스위치. 이더넷·확장 모듈·유지 메모리는 없어 Modbus RTU 전용 |
| Arduino Due | 표준 이더넷 쉴드, 12bit ADC/DAC |
| Arduino Mega2560 | 표준 이더넷 쉴드, 내장 EEPROM 유지 메모리 |
| Raspberry Pi Pico | W5500 모듈 |
| 그 외 | 보드 패키지(`board.xml` + `board.cpp` 드라이버)를 작성해서 추가 |

## 설치

1. [최신 릴리스](https://github.com/going-kr/Release.Senbrino/releases/latest)에서 `Senbrino-win-Setup.exe`를 내려받아 실행합니다.
2. 설치기가 서명되어 있지 않아서 Windows SmartScreen 경고가 뜰 수 있습니다. "추가 정보"를 누른 뒤 "실행"을 선택하면 됩니다.
3. .NET 9 데스크톱 런타임이 없으면 설치기가 알아서 내려받아 설치합니다. 이때 관리자 확인 창이 한 번 뜰 수 있습니다.
4. 설치 위치는 사용자 계정 아래(`%LocalAppData%\Senbrino`)라서 관리자 권한이 필요 없습니다. arduino-cli는 첫 실행 때 설치를 안내합니다.

## 업데이트

설치한 뒤에는 앱이 시작할 때 새 버전이 있는지 확인합니다. 도움말 › 업데이트 확인에서 내려받아 재시작하면 되고, 이 페이지에 다시 올 필요는 없습니다.

## 릴리스 파일 안내

| 파일 | 용도 |
|---|---|
| `Senbrino-win-Setup.exe` | **처음 설치할 때 받는 파일** |
| `Senbrino-x.y.z-full.nupkg`, `*-delta.nupkg` | 자동 업데이트 패키지. 직접 받을 일 없음 |
| `RELEASES`, `releases.win.json`, `assets.win.json` | 자동 업데이트 메타데이터 |

## 문의

버그나 요청은 이 저장소의 [Issues](https://github.com/going-kr/Release.Senbrino/issues)에 남겨 주세요.

---

© Going. All rights reserved. 바이너리는 있는 그대로 제공됩니다. [NOTICE.md](NOTICE.md) 참고.
