# 02. DNS (Domain Name System)

> **한 줄 비유:** DNS는 **114 전화번호 안내**. "github.com 번호 좀요" 하면 IP 주소를 알려준다.

## 1. 왜 필요한가
- 사람은 `github.com`을 기억하고, 컴퓨터는 `140.82.x.x` 같은 IP로만 찾아간다.
- 그 사이에서 **이름 → IP** 로 바꿔주는 게 DNS.

## 2. 찾아가는 순서
1. 내 PC 캐시 → 예전에 물어본 적 있으면 바로 사용
2. `hosts` 파일 → 직접 적어둔 이름이 있으면 그걸 사용
3. 회사·통신사 **DNS 서버**에 질문
4. 그래도 모르면 루트 → `.com` 담당 → `github.com` 담당 서버 순서로 물어봐서 찾아옴

```mermaid
flowchart LR
  A[내 PC 캐시] --> B[hosts 파일] --> C[회사/통신사 DNS] --> E[권한 있는 DNS 서버]
```

## 3. 자주 보는 레코드
| 레코드 | 뜻 | 예 |
|---|---|---|
| **A** | 이름 → IPv4 | `api.example.com → 10.0.0.5` |
| **AAAA** | 이름 → IPv6 | |
| **CNAME** | 이름 → 다른 이름 (별명) | `www.example.com → example.com` |
| **MX** | 메일 서버 | |
| **TXT** | 인증용 텍스트 (도메인 소유 확인 등) | |

- **TTL**: "이 답을 몇 초 동안 기억해도 돼" 라는 유효기간. 이게 길면 IP를 바꿔도 한동안 옛 주소로 간다.

## 4. hosts 파일
- 윈도우: `C:\Windows\System32\drivers\etc\hosts`
- 리눅스: `/etc/hosts`
- `10.0.0.5  test.mysite.local` 처럼 적으면 DNS보다 **먼저** 적용된다.
- 개발·테스트 서버 붙을 때 많이 씀. 반대로 **여기 옛날 값이 남아 있으면** 엉뚱한 서버로 가는 원인이 된다.

## 5. 서버 운영할 때 왜 중요한가
| 증상 | 의심 |
|---|---|
| IP로 접속하면 되는데 도메인으로는 안 됨 | DNS 문제 |
| 서버 이전 후에도 옛 서버로 감 | DNS 캐시, TTL, hosts 파일 |
| 나만 안 되고 다른 사람은 됨 | 내 PC의 DNS 캐시나 hosts 파일 |

### 확인 명령
```powershell
nslookup github.com          # cmd/PowerShell 둘 다
Resolve-DnsName github.com   # PowerShell
ipconfig /flushdns           # 내 PC DNS 캐시 비우기
```

## 한 줄 정리
> 도메인으로 안 되면 **`nslookup`으로 IP가 제대로 나오는지**부터 본다.
> IP가 이상하면 DNS·hosts, IP가 맞으면 네트워크·방화벽 쪽으로 넘어간다.
