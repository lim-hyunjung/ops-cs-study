# 01. cmd (명령 프롬프트)

> 오래됐지만 아직도 어디서나 되는 기본 명령 창. 간단한 확인용으로 충분하다.

## 기본 사용법
- 명령어 뒤에 `/?` 를 붙이면 도움말이 나온다. 예: `ping /?`
- 대소문자 구분 없음.
- `Tab` 키로 파일·폴더 이름 자동 완성, `↑` 키로 이전 명령 다시 불러오기.

## 1. 폴더·파일
| 명령 | 하는 일 | 예시 |
|---|---|---|
| `cd` | 폴더 이동 | `cd C:\logs` / `cd ..` (상위로) |
| `dir` | 폴더 안 목록 보기 | `dir`, `dir *.log` |
| `type` | 파일 내용 출력 | `type app.log` |
| `more` | 긴 내용을 한 화면씩 | `type app.log \| more` |
| `findstr` | 파일에서 글자 찾기 (grep 같은 것) | `findstr "ERROR" app.log` |
| `copy` / `move` | 복사 / 이동 | `copy a.txt D:\backup\` |
| `mkdir` | 폴더 만들기 | `mkdir backup` |
| `del` ⚠️ | 파일 삭제 (휴지통 안 거침) | `del old.log` |
| `cls` | 화면 지우기 | `cls` |

## 2. 네트워크
| 명령 | 하는 일 | 예시 |
|---|---|---|
| `ipconfig` | 내 IP, 게이트웨이, DNS 확인 | `ipconfig /all` |
| `ping` | 상대 서버까지 닿는지 | `ping 10.0.0.5` |
| `tracert` | 어떤 경로로 가는지, 어디서 막히는지 | `tracert google.com` |
| `nslookup` | 도메인 → IP 변환 확인 (DNS) | `nslookup github.com` |
| `netstat` | 열린 포트·연결 상태 | `netstat -ano \| findstr :8080` |
| `ipconfig /flushdns` | DNS 캐시 비우기 | 도메인 IP가 바뀌었는데 옛 주소로 갈 때 |

> `netstat -ano` 마지막 칸 숫자가 **PID**(프로세스 번호). 이걸로 "이 포트를 누가 쓰고 있지?"를 찾는다.

## 3. 프로세스·서비스
| 명령 | 하는 일 | 예시 |
|---|---|---|
| `tasklist` | 실행 중인 프로그램 목록 | `tasklist \| findstr java` |
| `taskkill` ⚠️ | 프로그램 강제 종료 | `taskkill /PID 1234 /F` |
| `sc query` | 서비스 상태 | `sc query W3SVC` (IIS 서비스) |
| `net start` / `net stop` ⚠️ | 서비스 시작 / 중지 | `net stop 서비스이름` |
| `iisreset` ⚠️ | IIS 전체 재시작 (관리자 권한) | `iisreset` |

## 4. 시스템 정보
| 명령 | 하는 일 |
|---|---|
| `systeminfo` | OS 버전, 메모리, 부팅 시간 등 |
| `hostname` | 컴퓨터 이름 |
| `whoami` | 지금 로그인한 사용자 |
| `wmic cpu get name` | CPU 이름 (구버전 명령, 최신 윈도우에선 PowerShell 권장) |

## 한 줄 정리
> 막혔을 때 cmd 3종 세트: **`ipconfig` → `ping` → `netstat -ano`**
> (내 네트워크 정상? → 상대까지 닿나? → 그 포트 누가 쓰나?)
