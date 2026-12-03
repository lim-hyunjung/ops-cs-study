# 02. PowerShell (파워셸)

> 윈도우 서버 관리의 표준 도구. 명령어가 **동사-명사** 규칙이라 외우기보다 "짐작"이 된다.

## 기본 규칙
- 모양: `동사-명사` → `Get-Process`(프로세스 가져오기), `Stop-Service`(서비스 멈추기)
- 자주 나오는 동사: `Get`(조회) · `Set`(변경) · `Start` / `Stop` / `Restart` · `New`(생성) · `Remove`(삭제) · `Test`(테스트)
- 도움말: `Get-Help 명령어 -Examples`
- 명령 찾기: `Get-Command *Service*`
- **파이프 `|`**: 앞 결과를 뒤로 넘겨서 거르고 정렬한다. 여기서 cmd와 차이가 확 난다.

```powershell
# CPU 많이 쓰는 프로세스 상위 5개
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
```

## 1. 폴더·파일
| 명령 | 하는 일 | 예시 |
|---|---|---|
| `Get-ChildItem` (`ls`, `dir`) | 목록 보기 | `Get-ChildItem C:\logs -Filter *.log` |
| `Set-Location` (`cd`) | 폴더 이동 | `cd C:\logs` |
| `Get-Content` (`cat`) | 파일 내용 보기 | `Get-Content app.log -Tail 100` (마지막 100줄) |
| 실시간 로그 보기 | 새 줄이 생길 때마다 출력 | `Get-Content app.log -Tail 50 -Wait` |
| `Select-String` | 글자 찾기 (grep 같은 것) | `Select-String -Path *.log -Pattern "ERROR"` |
| `Copy-Item` / `Move-Item` | 복사 / 이동 | `Copy-Item app.jar D:\backup\` |
| `Remove-Item` ⚠️ | 삭제 | `Remove-Item old.log` |

> `Get-Content -Wait` 는 리눅스의 `tail -f`. 장애 때 로그를 실시간으로 볼 때 쓴다.

## 2. 네트워크
| 명령 | 하는 일 | 예시 |
|---|---|---|
| `Get-NetIPAddress` | 내 IP 목록 | `Get-NetIPAddress -AddressFamily IPv4` |
| `Test-Connection` | ping | `Test-Connection 10.0.0.5` |
| `Test-NetConnection` ⭐ | **서버+포트까지 열려 있는지** | `Test-NetConnection 10.0.0.5 -Port 443` |
| `Resolve-DnsName` | DNS 조회 (nslookup) | `Resolve-DnsName github.com` |
| `Get-NetTCPConnection` | 열린 포트·연결 | `Get-NetTCPConnection -LocalPort 8080` |

> ⭐ `Test-NetConnection` 결과에서 `TcpTestSucceeded : True` 면 길이 열려 있다.
> `False` 면 서버가 꺼졌거나, 방화벽·VPN·보안그룹에서 막힌 것.

## 3. 프로세스·서비스
| 명령 | 하는 일 | 예시 |
|---|---|---|
| `Get-Process` | 실행 중인 프로그램 | `Get-Process java` |
| `Stop-Process` ⚠️ | 강제 종료 | `Stop-Process -Id 1234` |
| `Get-Service` | 서비스 상태 | `Get-Service W3SVC` |
| `Restart-Service` ⚠️ | 서비스 재시작 | `Restart-Service 서비스이름` |

## 4. IIS (관리자 권한 + WebAdministration 모듈)
```powershell
Import-Module WebAdministration
```
| 명령 | 하는 일 |
|---|---|
| `Get-Website` | IIS 사이트 목록·상태 |
| `Get-ChildItem IIS:\AppPools` | 앱 풀 목록·상태 |
| `Restart-WebAppPool -Name 이름` ⚠️ | 특정 앱 풀만 재시작 (iisreset보다 영향 범위 작음) |
| `Start-Website` / `Stop-Website` ⚠️ | 사이트 시작 / 중지 |

> **앱 풀(Application Pool):** IIS 안에서 사이트를 돌리는 작업 공간. 실행 파일 이름이 `w3wp.exe`.
> 사이트 하나만 이상하면 `iisreset`(전체) 대신 그 사이트의 앱 풀만 재시작하는 게 안전하다.

## 5. 시스템 상태 (CPU·메모리·디스크)
```powershell
# CPU 사용률 (%)
Get-Counter '\Processor(_Total)\% Processor Time'

# 남은 메모리 (MB)
Get-Counter '\Memory\Available MBytes'

# 디스크 남은 용량
Get-PSDrive -PSProvider FileSystem

# 시스템 이벤트 로그 최근 오류 20개
Get-WinEvent -LogName System -MaxEvents 200 | Where-Object LevelDisplayName -eq '오류' | Select-Object -First 20
```
> 영문 윈도우에서는 `'오류'` 대신 `'Error'`.

## 6. cmd ↔ PowerShell 대응표
| 하고 싶은 것 | cmd | PowerShell |
|---|---|---|
| 목록 보기 | `dir` | `Get-ChildItem` |
| 파일 내용 | `type` | `Get-Content` |
| 글자 찾기 | `findstr` | `Select-String` |
| 연결 확인 | `ping` | `Test-Connection` / `Test-NetConnection` |
| 포트 확인 | `netstat -ano` | `Get-NetTCPConnection` |
| 프로세스 | `tasklist` / `taskkill` | `Get-Process` / `Stop-Process` |
| 서비스 | `sc query` / `net stop` | `Get-Service` / `Stop-Service` |

## 한 줄 정리
> 장애 때 PowerShell 4종 세트:
> **`Test-NetConnection` → `Get-Service` → `Get-Content -Tail -Wait` → `Get-Counter`**
> (길 열렸나? → 서비스 살았나? → 로그에 뭐라고? → 자원 터졌나?)

## 출처
- Microsoft Learn: PowerShell 문서, WebAdministration 모듈, Windows 명령 참조
