# 04-server-architecture

웹 서비스 한 개가 **어떤 서버들이 어떻게 줄 서서** 돌아가는지.

> **큰 그림 비유:** 웹 서비스는 **식당**이다.
> 로드밸런서 = 손님을 빈 지점으로 보내는 **배정 담당**, 웹서버 = **홀 직원**, WAS = **주방**, DB = **창고**.

```mermaid
flowchart LR
  U[사용자] --> LB[로드밸런서<br/>L4·NLB·L7]
  LB --> W1[웹서버 1<br/>IIS / Nginx]
  LB --> W2[웹서버 2<br/>IIS / Nginx]
  W1 --> A1[WAS 1<br/>Spring Boot]
  W2 --> A2[WAS 2<br/>Spring Boot]
  A1 --> DB[(DB)]
  A2 --> DB
```

| # | 파일 | 한 줄 요약 |
|---|---|---|
| 1 | [01-web-was.md](01-web-was.md) | 웹서버(홀)와 WAS(주방)의 차이 |
| 2 | [02-load-balancer.md](02-load-balancer.md) | 요청을 여러 서버로 나누는 배정 담당, NLB |
| 3 | [03-iis.md](03-iis.md) | 윈도우 웹서버 IIS: 사이트, 앱 풀, w3wp |
| 4 | [04-service-registration.md](04-service-registration.md) | 프로그램을 "서비스"로 등록해 자동 실행 |

## 장애 때 이 폴더가 쓰이는 순간
- 어느 층에서 막혔는지 **위에서부터 순서대로** 짚어 내려간다:
  **로드밸런서 → 웹서버 → WAS → DB**
