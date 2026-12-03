# 01. 웹서버 vs WAS

> **한 줄 비유:** 웹서버는 **홀 직원**(이미 만들어진 음식·물 바로 내줌), WAS는 **주방**(주문 보고 요리를 새로 만듦).

## 1. 차이
| | 웹서버 (Web Server) | WAS (Web Application Server) |
|---|---|---|
| 하는 일 | **정적** 파일 응답: HTML, JS, CSS, 이미지 | **동적** 처리: 로그인, DB 조회, 계산 후 결과 생성 |
| 예 | **IIS**, **Nginx**, Apache | **Tomcat**, Spring Boot(내장 Tomcat), JBoss/WildFly, WebLogic |
| 강점 | 빠르다, 동시 접속 많이 버팀 | 비즈니스 로직 실행 |
| 내 코드 | Vue 빌드 결과(`dist/`)가 올라감 | Spring Boot `.jar`/`.war`가 실행됨 |

## 2. 같이 쓰는 이유
```mermaid
flowchart LR
  B[브라우저] --> WS[웹서버]
  WS -- "정적 파일 (Vue 화면)" --> B
  WS -- "/api 요청만 전달" --> WAS[WAS: Spring Boot]
  WAS --> DB[(DB)]
```
- 정적 파일은 웹서버가 빠르게 처리 → WAS는 API에만 집중
- HTTPS 인증서, 압축, 보안 설정을 웹서버에서 한 번에 처리
- WAS를 여러 대 두고 웹서버가 나눠 보낼 수 있음
- WAS의 진짜 포트(8080 등)를 밖에 드러내지 않음

## 3. Spring Boot + Vue 프로젝트에서는
- **Vue**: `npm run build` → `dist/` 폴더 → 웹서버(IIS/Nginx)에 올림
- **Spring Boot**: 내장 Tomcat이 들어 있어서 `java -jar app.jar` 하나로 WAS가 뜬다
- 웹서버가 `/api/**` 요청을 `localhost:8080`(Spring Boot)으로 넘겨주는 **리버스 프록시** 역할 (→ `02-security-access/04`)

## 4. 서버 운영할 때 왜 중요한가
| 증상 | 의심 층 |
|---|---|
| 화면 자체가 안 뜸 (흰 화면, 404) | 웹서버, 정적 파일 배포 경로 |
| 화면은 뜨는데 데이터가 안 나옴 | WAS, API, DB |
| 502 / 503 / 504 | 웹서버는 살아 있음 → **뒤쪽 WAS** 문제 |
| 특정 기능만 느림 | WAS 로직, DB 쿼리 |

## 한 줄 정리
> **화면이 안 뜨면 웹서버, 데이터가 안 오면 WAS.**
