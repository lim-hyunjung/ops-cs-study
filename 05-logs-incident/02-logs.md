# 02. 로그 읽는 법

> **한 줄 비유:** 로그는 서버의 **블랙박스 영상**. 사고 시각을 알면 그 앞뒤만 돌려보면 된다.

## 1. 로그 종류
| 로그 | 누가 남기나 | 주로 보는 것 |
|---|---|---|
| **애플리케이션 로그** | Spring Boot (Logback 등) | 에러, 예외(Exception), 비즈니스 흐름 |
| **웹서버 액세스 로그** | IIS / Nginx | 누가, 언제, 어떤 URL, 상태 코드, 걸린 시간 |
| **웹서버 에러 로그** | Nginx error.log 등 | 프록시 실패, 설정 오류 |
| **OS 로그** | 윈도우 이벤트 뷰어 / 리눅스 `/var/log`, `journalctl` | 서비스 크래시, 재부팅, 디스크 오류 |
| **DB 로그** | DB 서버 | 느린 쿼리, 락, 연결 오류 |

## 2. 로그 레벨
| 레벨 | 뜻 | 운영에서 |
|---|---|---|
| TRACE / DEBUG | 개발용 상세 정보 | 보통 꺼둠 (켜면 로그 폭증) |
| **INFO** | 정상 흐름 기록 | 기본 |
| **WARN** | 이상하지만 일단 동작 | 쌓이면 주의 |
| **ERROR** | 실패 | **장애 때 1순위로 찾기** |

## 3. 자바 예외(스택트레이스) 읽는 법
```
2026-12-03 14:10:05 ERROR c.e.api.ListController - 목록 조회 실패
org.springframework.dao.QueryTimeoutException: ... ← ① 무슨 에러인지 (맨 위 한 줄)
    at com.example.repo.ListRepository.find(ListRepository.java:42)  ← ② 우리 코드 중 첫 줄
    at com.example.service.ListService.get(ListService.java:18)
    at org.springframework....  (프레임워크 줄들은 대부분 건너뛰어도 됨)
Caused by: java.sql.SQLTimeoutException: ORA-01013 ... ← ③ 진짜 원인 (맨 아래 Caused by)
```
- **① 맨 위 예외 이름** → 무슨 종류의 문제인지
- **② `com.회사패키지`로 시작하는 첫 줄** → 우리 코드 어디서 터졌는지 (파일명:줄번호)
- **③ 마지막 `Caused by`** → 근본 원인

### 자주 보는 예외
| 예외 | 의미 |
|---|---|
| `NullPointerException` | 값이 없는데 썼음 |
| `OutOfMemoryError` | 메모리 부족 |
| `SQLTimeoutException`, `QueryTimeoutException` | 쿼리가 너무 오래 걸림 |
| `Connection refused`, `ConnectException` | 상대 서버·DB에 연결 못 함 |
| `SocketTimeoutException` | 연결은 됐는데 응답이 안 옴 |
| `CannotGetJdbcConnectionException` / pool exhausted | DB 연결이 다 사용 중 |

## 4. 로그 찾는 명령
```powershell
# 윈도우: ERROR만 + 앞뒤 3줄
Select-String -Path .\app.log -Pattern "ERROR" -Context 3,3
# 실시간
Get-Content .\app.log -Tail 50 -Wait
```
```bash
# 리눅스
grep -n -A 10 "ERROR" app.log
tail -f app.log
```

## 5. 로그 볼 때 팁
- **시간대 확인**: IIS 로그는 기본 UTC (+9시간), 애플리케이션 로그는 서버 설정 시간
- **첫 번째 에러**를 찾는다. 연쇄적으로 수백 개 터진 에러는 대부분 첫 번째 결과일 뿐.
- 로그가 **너무 크면** 날짜별 파일부터 좁히기. 로그 로테이션 설정 확인.
- 로그에 **비밀번호·개인정보**가 찍히지 않게 (마스킹).

## 한 줄 정리
> 장애 시각 앞뒤에서 **첫 번째 ERROR → 우리 코드 첫 줄 → 마지막 Caused by**.
