# MoEASY Backend

**모임 탐색부터 일정 조율, 회비 정산까지 지원하는 통합 모임 플랫폼 MoEASY의 백엔드 레포지토리입니다.**

모임원은 관심사와 활동 지역에 맞는 모임을 찾고, 함께할 수 있는 시간에 투표합니다. 운영진은 투표 결과로 일정을 확정하고 출석을 기록합니다. 모임이 끝나면 정산 대상자를 선택해 비용을 나누고, 모임원 누구나 모임 계좌의 입출금 내역과 정산 현황을 확인할 수 있습니다.

[프론트엔드](https://github.com/DMU-MoEASY/MoEASY-FE) · [API 문서](docs/api/) · [로컬 실행](#로컬-실행) · [개발 규칙](docs/project_code_convention/)

## 주요 기능

| 영역 | 제공 기능 |
| --- | --- |
| 회원 및 인증 | 카카오·구글 소셜 로그인, 닉네임 중복 확인, 지역 조회, 활동 지역과 관심사 등록 |
| 모임 탐색 | 검색어·카테고리·지역 필터, 개인별 추천 사유, 모임 카드와 광고 배너를 함께 제공하는 커서 기반 피드 |
| 모임 운영 | 모임 생성·조회·수정·폐쇄, 커버 이미지 업로드, 가입 신청·취소·승인·거절, 활성 회원 목록 조회 |
| 일정 조율 | 일정 등록·변경·취소·삭제, 가용시간 투표, 시간대별 참여 가능 인원 집계, 추천 시간 확정, 실시간 변경 알림 |
| 참석 및 출석 | 사전 참석 신청·철회, 운영진의 출석 기록과 집계·정정, 활동 실적에 따른 모임 티어 산정 |
| 회비 및 정산 | 모임별·일정별 정산, 균등 분할과 회원별 금액 지정, 청구액 미리보기, 부분 납부·완납·기록 취소 및 잔액 조회 |
| 모임 계좌 | 운영진의 계좌 연결·해제와 거래내역 동기화, 모든 활성 모임원의 입출금 내역 조회 |

## 주요 설계

### 참여 기록을 다음 모임 추천에 반영합니다

일정이 끝난 시점의 모임원 명단과 사전 참석 신청 여부를 보존합니다. 이후 가입이나 탈퇴가 발생해도 당시 명단을 기준으로 참여율을 계산할 수 있습니다. 매일 최근 56일의 활동 횟수와 참여율을 바탕으로 모임 티어를 갱신합니다.

추천 피드는 회원의 관심사와 활동 지역, 모임 티어와 최근 활동을 함께 고려합니다. 이미 가입했거나 가입 승인을 기다리는 모임, 정원이 찬 모임은 후보에서 제외하고 각 모임을 추천한 이유를 함께 제공합니다.

### 일정 전체에 참여할 수 있는 인원을 계산합니다

예를 들어 1시간짜리 일정에서 앞 30분에 6명, 뒤 30분에 6명이 가능해도 두 시간대에 모두 가능한 사람이 4명이면 추천 인원은 **4명**입니다. 30분 단위로 받은 응답에서 일정 전체에 참여할 수 있는 사람을 구해 인원이 많은 시간부터 추천합니다.

투표 내용이 저장되면 Redis Pub/Sub과 WebSocket으로 변경 사실을 알립니다. 클라이언트는 알림을 받은 뒤 REST API로 최신 집계 결과를 조회합니다. 알림에는 개인별 선택 내역을 포함하지 않습니다.

### 정산 미리보기와 실제 청구에 같은 분할 규칙을 적용합니다

10,000원을 세 명이 균등하게 부담하면 모임 회원 ID가 작은 순서로 **3,334원, 3,333원, 3,333원**을 배정합니다. 대상을 선택한 순서가 달라져도 결과가 같고, 청구액의 합은 총액과 일치합니다. 회원별 금액을 직접 지정할 때도 합계를 검증합니다.

운영진은 동기화한 계좌 거래내역을 확인한 뒤 해당 회원의 납부를 직접 기록합니다. 같은 청구 건에 납부 요청이 동시에 들어오면 순서대로 처리하고, 이전 버전의 청구 내역을 보고 보낸 요청은 거절합니다. 납부 기록을 취소하면 원본과 취소 사유를 보존하고 유효한 기록만 합산해 잔액을 갱신합니다.

## 시스템 구성
<img width="2000" height="1760" alt="MoEASY 서버 아키텍처 v2" src="https://github.com/user-attachments/assets/8ecee693-7b99-4dd9-a784-58e2bcc46db2" />


| 구분 | 기술 |
| --- | --- |
| 언어 및 프레임워크 | Java 21, Spring Boot 4.1.1, Spring MVC, Spring Security |
| 데이터 및 실시간 통신 | Spring Data JPA, MySQL 8.4, Flyway, Redis 7.4, WebSocket |
| 인증 및 API 문서 | OAuth 2.0, JWT, Springdoc OpenAPI, Swagger UI |
| 빌드 및 테스트 | Gradle Wrapper, JUnit, Mockito, MockMvc, Go Task |
| 배포 | Docker Compose, GitHub Actions, GitHub Container Registry, Raspberry Pi (ARM64) |

## 로컬 실행

JDK 21, Docker Compose가 포함된 Docker 환경, Go Task(`task`), `pre-commit`이 필요합니다. Gradle은 저장소에 포함된 Wrapper를 사용합니다.

### 1. 저장소 준비

```bash
git clone https://github.com/DMU-MoEASY/MoEASY-BE.git
cd MoEASY-BE
task setup
```

`task setup`은 커밋 전 검사에 사용할 Git 훅을 설치합니다. 처음 한 번만 실행합니다.

### 2. 환경변수 설정

저장소 루트에 `.env` 파일을 만들고 아래 항목을 채웁니다. 실제 키와 비밀번호는 Git에 커밋하지 않습니다.

```dotenv
JWT_SECRET=

KAKAO_REST_API_KEY=
KAKAO_CLIENT_SECRET=
KAKAO_REDIRECT_URI=

GOOGLE_WEB_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=

AWS_REGION=ap-northeast-2
AWS_S3_BUCKET=
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

- `JWT_SECRET`에는 UTF-8 기준 32바이트 이상의 임의 값을 사용합니다.
- 소셜 로그인 리다이렉트 주소는 각 제공자에 등록한 주소와 프론트엔드에서 인가 코드를 요청할 때 사용한 주소에 맞춥니다.
- S3 이미지 업로드와 조회에는 비공개 버킷과 해당 버킷에 접근할 수 있는 AWS 자격 증명이 필요합니다. 로컬에서는 AWS CLI 프로필을 사용할 수 있습니다.
- 계좌를 연동하려면 별도로 생성한 32바이트 난수를 Base64로 인코딩해 `BANK_API_ENCRYPTION_KEY`에 설정합니다. 이 키는 계좌번호와 은행 API 인증정보를 암호화하는 데 사용합니다. [계좌 연동 설정](docs/api/bank.md)

### 3. 서버 실행

```bash
task docker-up
# MySQL과 Redis가 준비되면 실행합니다.
task run
```

기본 `local` 프로필에서는 Flyway가 스키마와 로컬 시연 데이터를 적용하고 Hibernate가 엔티티와 스키마의 일치 여부를 검사합니다.

| 항목 | 기본 주소 |
| --- | --- |
| 서버 상태 | [localhost:8080/actuator/health](http://localhost:8080/actuator/health) |
| Swagger UI | [localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) |
| OpenAPI JSON | [localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs) |
| MySQL / Redis | `localhost:3306/moeasy` / `localhost:6379` |

### 4. API 호출 확인

#### 추천 피드 시연

로컬 서버를 실행한 뒤 다른 터미널에서 서버와 동일한 `JWT_SECRET`을 환경변수로 설정합니다. 아래 Python 3 스크립트는 셸 환경변수를 읽어 로컬 시연 회원의 추천 피드를 조회합니다.

```bash
python3 scripts/local/group-feed-demo.py --output /tmp/moeasy-feed-page1.json
python3 scripts/local/group-feed-demo.py --after /tmp/moeasy-feed-page1.json
```

#### Swagger UI에서 인증이 필요한 API 테스트

1. 로그인으로 발급받은 액세스 JWT 원문을 **Authorize**에 입력합니다. `Bearer` 접두사는 Swagger가 붙입니다. 같은 API 서버의 유효한 로그인 쿠키로도 인증할 수 있습니다.
2. `POST`, `PUT`, `PATCH`, `DELETE` 요청 전에는 같은 브라우저에서 `GET /api/v1/auth/csrf`를 호출합니다.
3. 발급된 `XSRF-TOKEN` 쿠키를 유지하고 응답의 `result.token` 값을 대상 API의 `X-XSRF-TOKEN` 헤더에 입력합니다. Bearer 인증과 정산 미리보기 요청에도 이 절차가 적용됩니다.

## 개발 및 검증

기능별 코드는 [domain](src/main/java/com/moeasy/moeasybe/domain/)에, 공통 응답·예외 처리와 보안 설정은 [global](src/main/java/com/moeasy/moeasybe/global/)에 둡니다. S3 접근 코드는 [storage](src/main/java/com/moeasy/moeasybe/storage/)에서 관리합니다.

| 명령어 | 용도 |
| --- | --- |
| `task compile` | 애플리케이션 코드 컴파일 |
| `task test` | 테스트 실행. MySQL과 Redis 필요 |
| `task check` | 전체 파일의 pre-commit 검사와 Gradle 빌드·테스트 |
| `task db-info` | 로컬 Flyway 마이그레이션 상태 확인 |
| `task db-new -- add_description` | 타임스탬프가 붙은 새 마이그레이션 생성 |
| `task docker-down` | 데이터를 보존하고 로컬 MySQL·Redis 컨테이너 종료 |

기능 브랜치에 푸시하면 GitHub Actions가 워크플로 문법과 마이그레이션 파일명, 빌드 및 테스트를 검사합니다. `develop`에 변경 사항이 반영되면 검증을 거쳐 ARM64 이미지를 GitHub Container Registry에 게시하고 Raspberry Pi 개발 서버에 배포합니다.

## 문서

| 주제 | 관련 문서 |
| --- | --- |
| 인증 | [JWT·CSRF 및 Swagger 사용법](docs/api/auth.md) |
| 모임 | [모임 관리·가입·추천 피드](docs/api/group.md) |
| 일정 | [일정·참석 신청·출석](docs/api/schedule.md) · [가용시간 투표와 실시간 알림](docs/api/availability.md) · [모임 티어 운영](docs/group-tier-operations.md) |
| 회계 | [정산·납부 관리](docs/api/settlement.md) · [계좌 및 거래내역](docs/api/bank.md) |
| 개발 및 배포 | [저장소 가이드](AGENTS.md) · [코드 컨벤션](docs/project_code_convention/) · [배포 환경](docs/deployment-environment.md) |

## 백엔드 팀

각 기여자의 GitHub ID에서 해당 팀원이 작성한 병합 PR을 확인할 수 있습니다.

| 기여자 | 주요 담당 영역 |
| --- | --- |
| [@ddo0122](https://github.com/DMU-MoEASY/MoEASY-BE/pulls?q=is%3Apr+is%3Amerged+author%3Addo0122) | 프로젝트 초기 구성, DB 초기 스키마, S3 연동, 모임 관리·추천, 일정·가용시간 투표, 출석·티어 |
| [@JeongGyul](https://github.com/DMU-MoEASY/MoEASY-BE/pulls?q=is%3Apr+is%3Amerged+author%3AJeongGyul) | 개발 서버 배포, 공통 응답·예외 처리, 인증·온보딩, 모임 회원 목록, 정산·납부 관리, 계좌 연동 |
