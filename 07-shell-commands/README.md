# 07-shell-commands

마우스 대신 **글자로 컴퓨터에 명령하는 창**. 서버는 화면 없이 원격으로 다루는 일이 많아서 운영할 때 꼭 쓴다.

## cmd vs PowerShell 한눈에

> **비유:** cmd는 오래된 **무전기**, PowerShell은 최신 **스마트폰**.

| | cmd (명령 프롬프트) | PowerShell (파워셸) |
|---|---|---|
| 정체 | MS-DOS 시절 방식을 이어받은 윈도우 기본 명령 창 | 2006년에 나온 마이크로소프트의 새 명령 창 + 스크립트 언어 |
| 명령어 모양 | 짧은 단어: `dir`, `cd`, `ipconfig` | 동사-명사: `Get-Process`, `Stop-Service` |
| 결과 형태 | 그냥 글자 | **객체** → 걸러내기·정렬·표로 만들기 쉬움 |
| 잘하는 일 | 간단한 확인, 옛날 배치 파일 실행 | IIS·서비스·방화벽·이벤트 로그 등 서버 관리 전반 |
| 스크립트 파일 | `.bat`, `.cmd` | `.ps1` |
| 지금 위상 | 호환용으로 남아 있음 | 윈도우 서버 관리의 표준 |

- PowerShell 안에서도 `dir`, `cd`, `ipconfig` 같은 cmd 명령 대부분이 그대로 된다.
- 그래서 새로 배운다면 **PowerShell 위주**로 익히면 된다.
- 리눅스에서 같은 역할을 하는 건 **bash** (→ `03-linux`).

## 여는 방법
| 창 | 방법 |
|---|---|
| cmd | `Win + R` → `cmd` → Enter |
| PowerShell | 시작 메뉴에서 "PowerShell" 검색 |
| 관리자 권한 | 아이콘 우클릭 → **관리자 권한으로 실행** (서비스·IIS 제어에 필요) |
| Windows Terminal | 탭으로 cmd·PowerShell·리눅스(WSL)를 같이 쓰는 앱 |

## 파일
- [`01-cmd.md`](01-cmd.md) — cmd 명령어 정리
- [`02-powershell.md`](02-powershell.md) — PowerShell 명령어 정리

## ⚠️ 안전 규칙
- 관리자 권한 창에서는 명령 한 줄로 서비스를 멈추거나 파일을 지울 수 있다.
- 회사 서버에서는 **뭘 하는 명령인지 확실할 때만** 실행. 처음엔 내 PC에서 연습.
- `Stop-`, `Remove-`, `del`, `rd`, `iisreset` 은 특히 조심.
