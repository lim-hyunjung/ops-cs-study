# 03-linux

리눅스 서버를 **들어가서 보고, 찾고, 확인하는** 데 필요한 최소한의 명령어.

> **비유:** 리눅스 서버는 **창문 없는 기계실**이다. 화면 대신 명령어(bash)로만 들여다본다.
> 윈도우의 cmd·PowerShell과 대응표는 → `07-shell-commands`

| # | 파일 | 한 줄 요약 |
|---|---|---|
| 1 | [01-basic-commands.md](01-basic-commands.md) | 이동·보기·찾기·권한, 처음 들어가서 쓰는 명령 |
| 2 | [02-process-port.md](02-process-port.md) | 무엇이 실행 중이고 어느 포트를 쓰는지 |
| 3 | [03-resource-check.md](03-resource-check.md) | CPU·메모리·디스크 상태 확인 |

## 윈도우 ↔ 리눅스 한눈에
| 하고 싶은 것 | 윈도우 (PowerShell) | 리눅스 (bash) |
|---|---|---|
| 목록 | `Get-ChildItem` / `dir` | `ls -al` |
| 파일 보기 | `Get-Content` | `cat`, `less` |
| 로그 실시간 | `Get-Content -Tail 50 -Wait` | `tail -f` |
| 글자 찾기 | `Select-String` | `grep` |
| 프로세스 | `Get-Process` | `ps -ef`, `top` |
| 포트 | `Get-NetTCPConnection` | `ss -tlnp` |
| 서비스 | `Get-Service` | `systemctl status` |
| 디스크 | `Get-PSDrive` | `df -h` |
