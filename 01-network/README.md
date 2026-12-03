# 01-network

서버끼리, 사용자와 서버가 **어떻게 서로를 찾아가고 말을 주고받는지**.

> **큰 그림 비유:** 네트워크는 **택배 시스템**이다.
> IP = 건물 주소, 포트 = 호수(몇 호), DNS = 상호명으로 주소 찾아주는 114, NAT = 회사 대표번호, HTTP = 택배 상자에 쓰는 정해진 양식.

```mermaid
flowchart LR
  U[내 브라우저] -- "① github.com 주소 알려줘" --> D[DNS]
  D -- "② 140.82.x.x 야" --> U
  U -- "③ 140.82.x.x 의 443번 포트로 HTTPS 요청" --> S[GitHub 서버]
  S -- "④ 응답 (HTML)" --> U
```

| # | 파일 | 한 줄 요약 |
|---|---|---|
| 1 | [01-ip-port.md](01-ip-port.md) | IP는 건물 주소, 포트는 호수 |
| 2 | [02-dns.md](02-dns.md) | 이름 → IP로 바꿔주는 전화번호부 |
| 3 | [03-nat-private-ip.md](03-nat-private-ip.md) | 사설 IP와 공인 IP, 회사 대표번호 |
| 4 | [04-http-https.md](04-http-https.md) | 웹이 말하는 방식, 그리고 자물쇠 |

## 장애 때 이 폴더가 쓰이는 순간
- "사이트가 안 열려요" → DNS 문제인지, IP까지 못 가는지, 포트가 막혔는지 가려내기
- 확인 명령: `ping`, `nslookup` / `Resolve-DnsName`, `Test-NetConnection -Port` (→ `07-shell-commands`)
