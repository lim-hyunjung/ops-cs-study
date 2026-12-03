# 장애 사례 01. DB 커넥션이 3시간 동안 0개였던 날

> **한 줄 요약:** 웹은 멀쩡한데 DB에 새 연결을 못 만들어서 3시간 넘게 커넥션 풀이 비어 있었다.
> 범인은 웹 서버가 아니라 **DB 쪽 Listener가 메모리를 못 잡은 것(TNS-12531)** 이었다.

| 항목 | 내용 |
|---|---|
| 환경 | Spring Boot (HikariCP 커넥션 풀) + Oracle DB, Windows 서버 |
| 증상 | 웹 화면에서 DB 조회 실패, 로그에 커넥션 획득 Timeout |
| 지속 시간 | 약 3시간 7분 |
| 원인 | Oracle Listener 메모리 할당 실패 (`TNS-12531`) → 신규 커넥션 생성 불가 |

---

## 1. 먼저 용어

| 용어 | 비유 | 설명 |
|---|---|---|
| **커넥션 풀 (HikariCP)** | 미리 깔아둔 전화선 10개 | DB 연결을 미리 만들어두고 빌려 쓰는 곳. `total`=전체 선, `idle`=노는 선, `waiting`=선 기다리는 요청 |
| **maxLifetime** | 전화선 정기 교체 | 오래된 연결은 일정 시간 지나면 버리고 새로 만든다 (정상 동작) |
| **Oracle Listener** | DB 회사의 교환원 | 새 연결 요청을 받아 DB에 이어주는 프로세스. 얘가 죽으면 **이미 연결된 건 괜찮아도 새 연결이 안 된다** |
| **TNS-12531** | 교환원이 수첩(메모리)을 못 구함 | "TNS: 메모리를 할당할 수 없습니다" |

## 2. 웹(HikariCP) 로그에서 본 것

| 시각 | 로그 | 의미 |
|---|---|---|
| 전날 23:46 | `connection has passed maxLifetime` | 정상적인 수명 종료. **장애와 무관** (헷갈리기 쉬움) |
| 12:37:18 | `Pool stats total=0` | 풀에 커넥션이 하나도 없음 → 장애 시작 |
| 15:02:01 | `Connection is not available, request timed out after 30004ms` | 30초 기다렸는데 커넥션을 못 받음 |
| 15:44:20 | `total=0, waiting=1` | 요청은 기다리는데 줄 커넥션이 없음 |
| 15:44:50 | `total=10, idle=10` | 복구 ✅ |

### 여기서 배운 판단 포인트
- `Connection is not available ... timed out` 은 **SQL이 느린 게 아니라 "연결을 못 받은 것"**.
- `total=0` 이면 **풀 고갈이 아니다**.
  - 풀 고갈 = `total=10, active=10, idle=0` (선은 다 있는데 다 통화 중)
  - 이번 건 = `total=0` (선 자체가 없음) → **새 연결을 만드는 단계가 실패**하고 있다는 뜻
- 그래서 시선을 웹 → **DB 쪽(Listener)** 으로 옮겼다.

## 3. DB(Listener) 로그와 대조

| 시각 | 출처 | 내용 |
|---|---|---|
| 12시 전 | Listener | `TNS-12531` 기록 |
| 12:37:18 | 웹 | Pool total=0 시작 |
| 15:02:01 | 웹 | 커넥션 획득 Timeout |
| 15:42:29 | Listener | `service_update` 성공 (DB 서비스 등록 갱신, 클라이언트 연결 아님) |
| 15:44:48 | Listener | JDBC 접속 성공 (반환 코드 0) |
| 15:44:50 | 웹 | Pool total=10 복구 |

> **결정적 근거:** Listener 접속 성공 **2초 뒤** 풀이 복구됐다. → 두 로그의 시간이 딱 맞물린다.

## 4. TNS-12531 원인 후보
"메모리 부족" 이라고 꼭 **RAM이 꽉 찬 건 아니다.**
- 물리 메모리(RAM) 부족
- **Commit Limit 도달** — 윈도우가 약속해줄 수 있는 메모리(RAM + 페이지 파일) 한도에 닿음
- 프로세스 주소 공간 부족
- Listener 자체 리소스 문제

→ 그래서 "그 순간 메모리가 어땠는지" 기록이 없으면 확정이 어렵다.

## 5. 재발 대비: 메모리 모니터링 걸어두기
윈도우 **성능 모니터(Performance Monitor) 데이터 수집기**로 CSV 저장.

| 구분 | 카운터 | 왜 보나 |
|---|---|---|
| 프로세스별 | `Private Bytes` | 그 프로세스가 혼자 쓰는 메모리 (누수 확인) |
| 프로세스별 | `Working Set` | 실제 RAM에 올라와 있는 양 |
| 프로세스별 | `ID Process` | PID (프로세스 이름 같은 게 여러 개일 때 구분) |
| 시스템 | `Available MBytes` | 남은 RAM |
| 시스템 | `Committed Bytes` / `Commit Limit` | 약속한 메모리 / 한도. **둘이 가까워지면 위험** |

```powershell
# 지금 값 바로 보기
Get-Counter '\Memory\Available MBytes','\Memory\Committed Bytes','\Memory\Commit Limit'
```

## 6. 장애 대응 흐름 정리 (이번 건 기준)
```mermaid
flowchart TD
  A[웹: 커넥션 Timeout] --> B{풀 상태?}
  B -- "total=10, active=10" --> C[풀 고갈: 느린 쿼리·커넥션 누수 의심]
  B -- "total=0" --> D[새 연결 생성 실패: DB/네트워크 쪽 의심]
  D --> E[DB Listener 로그 확인]
  E --> F[TNS-12531 발견]
  F --> G[웹·DB 로그 시간 대조로 확정]
  G --> H[재발 대비: 메모리 카운터 수집]
```

## 한 줄 정리
> 커넥션 Timeout이 나면 **`total` 값부터 본다.** 0이면 웹이 아니라 **DB로 가는 길(Listener)** 을 의심하고,
> 웹 로그와 DB 로그를 **시간순으로 나란히 놓으면** 원인이 보인다.
