# 02. 프로세스와 포트 확인

> **한 줄 비유:** 프로세스 = 지금 **일하고 있는 직원**, PID = 그 직원의 **사번**, 포트 = 그 직원이 받는 **내선번호**.

## 1. 프로세스 확인
| 명령 | 하는 일 | 예 |
|---|---|---|
| `ps -ef` | 실행 중인 전체 프로세스 | `ps -ef \| grep java` |
| `top` / `htop` | 실시간 CPU·메모리 순위 (q로 종료) | |
| `kill PID` | 정상 종료 요청 | `kill 12345` |
| `kill -9 PID` ⚠️ | 강제 종료 (정리 작업 없이 즉시) | 최후의 수단 |

```bash
# 우리 앱이 떠 있는지
ps -ef | grep app.jar | grep -v grep
```

## 2. 포트 확인
| 명령 | 하는 일 | 예 |
|---|---|---|
| `ss -tlnp` | 열려서 **기다리는(LISTEN)** 포트 + 프로세스 | `ss -tlnp \| grep 8080` |
| `netstat -tlnp` | 위와 같음 (구버전 명령) | |
| `lsof -i :8080` | 8080을 쓰는 프로세스 | |
| `curl` | 서버 안에서 직접 요청해 보기 | `curl -I http://localhost:8080/health` |

> `curl localhost:8080` 이 **서버 안에서는 되는데 밖에서는 안 되면** → 방화벽이나 바인딩 주소(`127.0.0.1` vs `0.0.0.0`) 문제.

## 3. 서비스 관리 (systemd)
요즘 리눅스는 대부분 `systemctl` 로 서비스를 관리한다. (윈도우의 "서비스"와 같은 개념)

| 명령 | 하는 일 |
|---|---|
| `systemctl status 이름` | 상태 (active / failed) + 최근 로그 몇 줄 |
| `systemctl start / stop / restart 이름` ⚠️ | 시작 / 중지 / 재시작 |
| `systemctl enable 이름` | 부팅할 때 자동 시작 |
| `journalctl -u 이름 -f` | 그 서비스 로그를 실시간으로 |

## 4. 장애 때 쓰는 순서
1. 프로세스가 살아 있나? → `ps -ef | grep 앱이름` / `systemctl status`
2. 포트를 열고 기다리고 있나? → `ss -tlnp | grep 포트`
3. 서버 안에서 응답하나? → `curl localhost:포트`
4. 밖에서도 되나? → 다른 PC에서 `Test-NetConnection` (안 되면 방화벽)

## 한 줄 정리
> **살아 있나(ps) → 귀 열었나(ss) → 대답하나(curl)** 순서.
