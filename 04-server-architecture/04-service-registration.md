# 04. 서비스 등록 (자동 실행)

> **한 줄 비유:** 출근 도장 없이도 **건물 문 열리면 자동으로 일 시작하는 정규직** 만들기.
> 그냥 `java -jar` 로 띄운 건 **아르바이트** — 창 닫거나 로그아웃하면 같이 퇴근해 버린다.

## 1. 왜 서비스로 등록하나
- 서버 **재부팅 후 자동 시작**
- 로그인한 사용자 창을 닫아도 **계속 실행**
- 죽으면 **자동 재시작** 설정 가능
- 시작·중지·상태 확인을 표준 방법으로 관리

## 2. 윈도우: 서비스
- 확인: `services.msc` (서비스 관리자), `Get-Service`
- Spring Boot 같은 `java -jar` 프로그램은 그대로는 윈도우 서비스가 못 되기 때문에 보통 **래퍼 도구**를 쓴다:
  - **WinSW**, **NSSM** 같은 도구로 `java -jar app.jar`를 서비스로 감싸서 등록
- 서비스 속성에서 볼 것:
  | 항목 | 의미 |
  |---|---|
  | 시작 유형 | 자동 / 수동 / 사용 안 함 |
  | 로그온 계정 | 어떤 권한으로 실행되는지 |
  | 복구 | 실패 시 다시 시작 여부 |

## 3. 리눅스: systemd
```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Spring Boot App
After=network.target

[Service]
User=appuser
ExecStart=/usr/bin/java -Xmx1g -jar /opt/myapp/app.jar
Restart=on-failure
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload     # 설정 파일 다시 읽기
sudo systemctl enable myapp      # 부팅 시 자동 시작
sudo systemctl start myapp
systemctl status myapp
journalctl -u myapp -f           # 로그
```

## 4. 서버 운영할 때 왜 중요한가
- 재부팅(윈도우 업데이트 등) 후 서비스가 안 올라와 있음 → **시작 유형이 "수동"** 인지 확인
- 서비스는 "실행 중"인데 접속 안 됨 → 프로세스만 살아 있고 앱은 에러 상태일 수 있음 → 로그 확인
- 배포 시 순서: **서비스 중지 → 파일 교체 → 서비스 시작 → 상태·로그 확인**

## 한 줄 정리
> 운영에서 돌아가는 프로그램은 **서비스로 등록된 정규직**이어야 한다.
> 재부팅 후 안 뜨면 **시작 유형**부터.
