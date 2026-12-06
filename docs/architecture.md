# [프로젝트 이름] — Architecture

<!--
이 문서는 "전체를 어떻게 구성하는가"를 다룬다.
무엇을, 왜 만드는지는 prd.md에, 결정한 이유는 adr/에, 기능별 세부 설계는 features/에 쓴다.
matklad의 ARCHITECTURE.md 형식을 뼈대로, C4 모델의 컨테이너 다이어그램과 arc42의 배포 섹션을 더했다.
처음부터 모든 섹션을 채우지 않는다. 첫 기능에 필요한 만큼만 쓰고, 기능이 늘 때마다 키운다.
루트 CLAUDE.md가 import(`@docs/architecture.md`)로 불러오므로 매 세션 Claude의 컨텍스트에 들어간다. 그래서 짧게 유지한다.
이 문서에서 `@`로 시작하는 경로는 반드시 백틱으로 감싼다. 백틱 밖에 쓰면 그 파일까지 import된다.
-->

## 1. 개요

<!-- 시스템이 무엇이고 어떤 방식으로 동작하는지 2~3문장. 처음 보는 사람이 여기만 읽고도 전체 그림을 잡을 수 있어야 한다. -->

[시스템 이름]은 [대상 사용자]가 [핵심 행동]을 할 수 있는 [제품 형태]다.
[프론트엔드]가 [백엔드 API]를 호출하고, 데이터는 [DB]에, 파일은 [저장소]에 보관한다.

## 2. 컨테이너 구성과 기술 스택

<!--
따로 실행하거나 배포하는 단위(웹 앱, API 서버, DB, 캐시, 저장소)로 나눈다.
상자마다 기술을 적는다. 기술을 고른 이유는 쓰지 않고 ADR 링크로 대신한다.
-->

```mermaid
flowchart LR
    user([사용자]) --> web[웹 프론트엔드]
    web -->|HTTPS / JSON| api[백엔드 API]
    api --> db[(데이터베이스)]
    api --> cache[(캐시)]
    api --> files[(파일 저장소)]
```

| 컨테이너 | 역할 | 기술 | 결정 근거 |
|---|---|---|---|
| 웹 프론트엔드 | [화면 렌더링, API 호출] | [프레임워크, 언어] | [adr/NNNN-...](../../../Desktop/sdd-example-template/docs/adr) |
| 백엔드 API | [비즈니스 로직, 인증] | [프레임워크, 언어] | [adr/NNNN-...](../../../Desktop/sdd-example-template/docs/adr) |
| 데이터베이스 | [영구 저장] | [DB 종류, 버전] | [adr/NNNN-...](../../../Desktop/sdd-example-template/docs/adr) |

## 3. 코드 지도 (Codemap)

<!--
"이 기능을 고치려면 어디를 봐야 하는가"에 답한다.
폴더나 모듈 단위로 역할을 한 줄씩 쓴다. 파일 하나하나까지 내려가지 않는다.
자주 바뀌는 이름보다 잘 안 바뀌는 경계(모듈, 레이어)와 의존 규칙을 적는다.
-->

```text
my-project/
├── backend/
│   └── src/.../
│       ├── [모듈 A]/     ← [역할]
│       ├── [모듈 B]/     ← [역할]
│       └── common/       ← [공통 설정, 예외 처리 등]
├── frontend/
│   └── src/
│       ├── pages/        ← [화면 단위]
│       └── components/   ← [재사용 UI]
└── docs/
```

| 경로 | 역할 | 의존 규칙 |
|---|---|---|
| `[경로]` | [이 모듈이 맡는 일] | [예: 다른 모듈의 repository를 직접 호출하지 않는다] |
| `[경로]` | [이 모듈이 맡는 일] | [의존 규칙] |

## 4. 데이터 모델 (ERD)

<!--
지금 구현했거나 바로 구현할 기능의 엔티티만 넣는다.
컬럼은 키와 핵심 필드만 적는다. 전체 컬럼 정의는 마이그레이션 파일이 기준이다.
커지면 docs/erd.md로 분리한다.
-->

```mermaid
erDiagram
    USER ||--o{ ENTITY_A : "작성"
    ENTITY_A ||--o{ ENTITY_B : "포함"
    USER {
        bigint id PK
        string email UK
        datetime created_at
    }
    ENTITY_A {
        bigint id PK
        bigint user_id FK
    }
    ENTITY_B {
        bigint id PK
        bigint entity_a_id FK
    }
```

| 엔티티 | 설명 | 관련 기능 문서 |
|---|---|---|
| [엔티티 이름] | [무엇을 저장하는지] | [features/xxx.md](../../../Desktop/sdd-example-template/docs/features) |

## 5. 공통 관심사 (Cross-cutting Concerns)

<!--
여러 기능에 똑같이 적용되는 규칙을 모은다. 새 기능을 만들 때 반드시 따른다.
한 줄 요약 + 구현 위치만 쓴다. 이유를 남길 만한 결정이면 ADR로 링크하고, 아니면 근거 칸은 비운다.
규칙은 여기에만 쓴다. 루트 CLAUDE.md가 이 문서를 불러오므로 CLAUDE.md에 같은 규칙을 다시 쓰지 않는다.
테스트 방식처럼 영역마다 다른 규칙은 여기가 아니라 backend/, frontend/의 CLAUDE.md에 쓴다.
-->

| 관심사 | 규칙 | 구현 위치 | 근거 |
|---|---|---|---|
| 인증·인가 | [예: 토큰 방식, 권한 검사는 서버에서] | `[경로]` | [adr/...](../../../Desktop/sdd-example-template/docs/adr) |
| 에러 처리 | [예: 공통 에러 응답 형식] | `[경로]` | [adr/...](../../../Desktop/sdd-example-template/docs/adr) |
| 로깅 | [예: 요청 ID, 로그 레벨 기준] | `[경로]` | [adr/...](../../../Desktop/sdd-example-template/docs/adr) |
| 트랜잭션 | [예: 서비스 계층에서 경계 설정] | `[경로]` | [adr/...](../../../Desktop/sdd-example-template/docs/adr) |
| 페이지네이션 | [예: 커서 기반] | `[경로]` | [adr/...](../../../Desktop/sdd-example-template/docs/adr) |

## 6. 배포 구조

<!-- 각 컨테이너가 어디서 실행되는지와 코드가 운영까지 가는 경로. 환경 변수와 비밀값은 이름만 적고 값은 쓰지 않는다. -->

| 환경 | 실행 위치 | 배포 방법 | 비고 |
|---|---|---|---|
| 로컬 | [예: Docker Compose] | [실행 명령] | [시드 데이터 등] |
| 운영 | [예: 클라우드 서버, 관리형 DB] | [예: main 머지 시 CI/CD 자동 배포] | [도메인, HTTPS] |

- CI: [PR마다 실행하는 검사: 빌드, 테스트, 린트]
- 모니터링: [헬스 체크 주소, 로그 수집, 에러 추적, 지표 확인 위치]
- 백업: [DB 백업 주기, 보관 위치, 복원 방법, 마지막으로 복원해 본 날짜]

## 7. 관련 문서

- [prd.md](../../../Desktop/sdd-example-template/docs/prd.md) — 무엇을, 왜 만드는가
- [adr/](../../../Desktop/sdd-example-template/docs/adr) — 설계 결정과 그 이유
- [features/](../../../Desktop/sdd-example-template/docs/features) — 기능별 요구사항과 상세 설계
- [API 명세 위치] — 예: OpenAPI 파일 또는 자동 생성 문서 주소

<!--
필요해지면 추가:
- 외부 연동이 늘면 시스템 컨텍스트 다이어그램 (C4 Level 1)
- 여러 컨테이너를 거치는 복잡한 흐름이 생기면 시퀀스 다이어그램
리스크와 기술 부채는 이 문서가 아니라 GitHub 이슈로 관리한다.
-->
