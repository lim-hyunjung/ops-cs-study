# 02-security-access

서버에 **누가, 어디로, 어떻게 들어올 수 있는지** 정하는 장치들.

> **큰 그림 비유:** 서버는 **보안이 철저한 건물**이다.
> 방화벽 = 출입 게이트, VPN = 사원증 전용 비밀 통로, SSH/RDP = 건물 안 사무실 열쇠, 프록시 = 안내 데스크.

```mermaid
flowchart LR
  H[집 PC] -- "VPN 터널(암호화)" --> V[VPN 장비]
  V --> F{방화벽}
  F -- "허용된 포트만" --> RP[리버스 프록시 / 로드밸런서]
  RP --> S1[서버 1]
  RP --> S2[서버 2]
  A[관리자] -- "RDP 3389 / SSH 22" --> S1
```

| # | 파일 | 한 줄 요약 |
|---|---|---|
| 1 | [01-firewall.md](01-firewall.md) | 허용된 IP·포트만 통과시키는 게이트 |
| 2 | [02-vpn.md](02-vpn.md) | 밖에서 회사 내부망에 들어가는 암호화 터널 |
| 3 | [03-ssh-rdp.md](03-ssh-rdp.md) | 서버에 원격으로 접속하는 방법 |
| 4 | [04-proxy-reverse-proxy.md](04-proxy-reverse-proxy.md) | 대신 요청해 주는 중간 서버 |

## 장애 때 이 폴더가 쓰이는 순간
- "서버는 살아 있는데 연결이 안 돼요" → 방화벽 규칙, VPN 연결 상태부터 확인
- `Test-NetConnection 서버IP -Port 포트` 결과가 `False` 면 이 폴더 내용을 의심
