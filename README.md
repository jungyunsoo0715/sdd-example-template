# SDD Example Template

Claude Code로 스펙 주도 개발(Spec-Driven Development)을 할 때 쓰는 문서 구조 예시입니다.
"전체는 얕게, 기능은 하나씩 깊게" 명세하고 구현하는 흐름을 기준으로 합니다.

## 디렉터리 구조

```
my-project/
├── .claude/settings.json   ← 팀이 공유하는 Claude Code 설정 (.env 읽기 차단)
├── .github/                ← PR 템플릿
│   └── pull_request_template.md
├── .gitattributes          ← 줄바꿈을 LF로 통일
├── .gitignore              ← 개인 설정, .env, 에디터 파일 제외
├── CLAUDE.md               ← 작업 규칙 + 문서 위치 안내 + architecture.md import
├── README.md               ← 이 템플릿 설명 (새 프로젝트에서는 프로젝트 소개로 다시 씀)
├── backend/CLAUDE.md       ← 백엔드 명령, 코딩·테스트 규칙
├── frontend/CLAUDE.md      ← 프론트엔드 명령, 코딩·테스트 규칙
└── docs/
    ├── prd.md              ← 얕은 스펙: 무엇을, 왜 만드는가
    ├── architecture.md     ← 전체 구조 + 기술 스택 + ERD
    ├── adr-backlog.md      ← 아직 정하지 않은 결정 목록 (임시)
    ├── adr/                ← 결정 하나당 파일 하나
    │   ├── _template.md    ← 복사해서 쓰는 템플릿
    │   ├── 0001-use-postgresql.md    (예시)
    │   └── 0002-use-jwt-for-auth.md  (예시)
    └── features/           ← 깊은 스펙: 기능별 요구사항 + 설계
        ├── _template.md    ← 복사해서 쓰는 템플릿
        ├── auth.md         (예시)
        └── ...
```

- (예시)로 표시한 파일은 이 레포에 없습니다. 실제 프로젝트에서 만들게 되는 파일의 예입니다.
- `../../Desktop/sdd-example-template/backend`, `frontend/`는 모노레포 예시입니다. 단일 앱이라면 루트 `CLAUDE.md` 하나로 충분합니다.

## 사용 방법

1. 이 레포를 복사해 새 프로젝트를 만듭니다. GitHub 레포 설정에서 Template repository를 켜 두면 "Use this template" 버튼으로 바로 만들 수 있습니다.
2. `README.md`는 이 템플릿의 설명이므로, 새 프로젝트에서는 프로젝트 소개로 다시 씁니다. 이 템플릿 레포의 링크를 남겨 두면 작성 순서와 운영 규칙을 계속 참고할 수 있습니다.
3. `CLAUDE.md` 세 개의 `[...]` 자리표시를 실제 값으로 바꿉니다. 명령은 실제로 실행해 보고 적습니다.
4. 자주 실행하는 테스트·린트 명령을 `../../Desktop/sdd-example-template/.claude/settings.json`의 `permissions.allow`에 추가하면 Claude가 실행할 때마다 묻지 않습니다. (예: `"Bash(npm run lint)"`)
5. Claude Code는 레포 루트에서 실행합니다. 공유 설정인 `../../Desktop/sdd-example-template/.claude/settings.json`은 Claude Code를 실행한 폴더에서 읽히기 때문입니다. `backend/`, `frontend/`의 `CLAUDE.md`는 그 폴더의 파일을 다룰 때 자동으로 읽힙니다.
6. `../../Desktop/sdd-example-template/docs/prd.md`부터 작성합니다. 이후 순서는 아래 "작성 순서"를 따릅니다.
7. `_template.md` 파일은 지우지 않고, 복사해서 새 문서를 만듭니다. `prd.md`, `architecture.md`, `adr-backlog.md`는 프로젝트마다 하나라서 복사하지 않고 그 자리에서 채웁니다.

## Claude Code와 작업하는 방식

문서는 Claude Code가 템플릿을 바탕으로 초안을 먼저 만들고, 개발자가 검토하고 수정합니다. 범위, 우선순위, 기술 선택, 인수 조건 같은 결정은 개발자가 내리고, Claude Code는 초안 작성과 검토를 돕습니다. 이 원칙은 루트 `CLAUDE.md`의 작업 방식에도 들어 있어서, Claude Code가 결정을 혼자 확정하지 않습니다.

## 문서별 역할

| 문서 | 답하는 질문 | 내용 |
|---|---|---|
| `prd.md` | 무엇을, 왜 만드는가 | 목표, 비목표, 성공 기준, 핵심 사용자 여정, 요구사항과 우선순위, 제약, 열린 질문 |
| `architecture.md` | 전체를 어떻게 구성하는가 | 개요, 컨테이너 구성과 기술 스택, 코드 지도, ERD, 공통 관심사, 배포 |
| `adr-backlog.md` | 아직 무엇을 정해야 하는가 | 되돌리기 어려운 결정 후보, 옮길 곳, 시점, 상태. 모든 항목을 옮기면 지우는 임시 문서 |
| `adr/` | 왜 그렇게 결정했는가 | 배경 → 판단 기준 → 선택지 비교 → 결정 → 결과 → 다시 검토할 조건 |
| `features/*.md` | 이 기능은 정확히 어떻게 동작하는가 | 유저 스토리, 인수 조건, 설계(API·데이터·화면·흐름·규칙), 엣지 케이스, 범위 밖, 작업 계획 |
| `CLAUDE.md` | Claude가 작업할 때 무엇을 지켜야 하는가 | 루트: 문서 위치와 읽는 시점, 작업 방식, 명령, Git 규칙, 하지 않는 것, architecture.md import / backend·frontend: 기술 스택, 명령, 코딩·테스트 규칙 |

ERD는 `architecture.md` 안에 두고, 커지면 `docs/erd.md`로 분리합니다.

### 그 밖의 파일

| 파일 | 역할 |
|---|---|
| `../../Desktop/sdd-example-template/.claude/settings.json` | 팀이 공유하는 Claude Code 권한 설정. Claude Code를 실행한 폴더 아래 모든 위치의 `.env`, `.env.*`를 Claude가 읽거나 고치지 못하게 막고, `.env.example`만 허용합니다. Claude의 파일 도구에 적용되는 규칙이라 Bash 명령까지 막으려면 sandbox나 hook을 함께 씁니다. |
| `../../Desktop/sdd-example-template/.github/pull_request_template.md` | PR 본문 형식. 기능 문서, 작업 계획 항목, 충족한 인수 조건, 확인 체크리스트 |
| `.gitattributes` | 모든 텍스트 파일의 줄바꿈을 LF로 통일. Windows 전용 스크립트(`.bat`, `.cmd`)만 CRLF 유지 |
| `../../Desktop/sdd-example-template/.gitignore` | `CLAUDE.local.md`, `.claude/settings.local.json`(개인 설정), `.env` 파일, 에디터·OS 파일(`.idea/`, `.vscode/` 등) 제외 |

### 한 주제가 문서별로 나뉘는 예시 (인증)

| 내용 | 위치 |
|---|---|
| "이메일로 가입한다. 비밀번호 찾기는 P0다" | `prd.md` (기능이 있는지와 우선순위만) |
| "JWT와 세션 중 무엇을, 왜 골랐는가" | `adr/0002-use-jwt-for-auth.md` |
| "인증이 전체 구조에서 어디에 있는가" | `architecture.md` (한두 줄 + `features/auth.md` 링크) |
| 가입 규칙, 토큰 발급·갱신 흐름, 엔드포인트, 테이블, 예외 상황 | `features/auth.md` |

## 운영 규칙

1. **`features/*.md`는 미리 다 쓰지 않는다.** 그 기능을 개발하기 직전에 하나씩 쓴다.
2. **기술 결정을 내리면 바로 ADR을 쓴다.** 나중에 몰아서 쓰면 결정한 이유를 잊는다.
3. **GitHub 이슈는 features 문서를 링크만 한다.** 내용은 문서에, 진행 상황은 이슈와 PR에 남긴다.
4. **CLAUDE.md에는 문서 내용을 복사하지 않는다.** 매 작업에 필요한 `architecture.md`만 `@docs/architecture.md`로 불러오고, 작업마다 다른 문서(prd, adr, adr-backlog, features)는 위치와 읽는 시점만 적는다. 말로만 가리킨 문서는 Claude가 열지 않을 수 있기 때문이다. CLAUDE.md는 200줄 아래로, 불러오는 `architecture.md`도 짧게 유지한다. 개인 설정은 `CLAUDE.local.md`에 둔다. (`../../Desktop/sdd-example-template/.gitignore`에 이미 들어 있다.)
5. **`prd.md`는 얕게 유지한다.** 판단 기준은 "이게 없으면 ERD를 그릴 수 없는가?"다. 그릴 수 있다면 features 문서로 넘긴다.
6. **`adr-backlog.md`는 임시 문서다.** "나중에 바꾸면 쌓인 데이터나 공개한 API까지 고쳐야 하는 결정"만 넣는다. 결정한 항목은 ADR이나 `architecture.md`로 옮기고 "완료"로 바꾸며, 모두 옮기면 파일과 루트 `CLAUDE.md` 문서 표의 해당 줄을 지운다.

## 작성 순서

앞 문서가 뒤 문서의 입력이 됩니다.

- PRD가 있어야 무엇을 결정해야 하는지 뽑을 수 있다 → adr-backlog → ADR
- 스택이 정해져야 구조와 ERD를 그릴 수 있다 → architecture.md
- 문서들이 있어야 그것을 가리키는 안내문을 쓸 수 있다 → CLAUDE.md

단, **모든 문서를 다 쓰고 나서 코드를 시작하지 않습니다.** PRD만 먼저 확정하고, 나머지는 첫 기능에 필요한 만큼만 쓴 뒤 기능을 만들면서 함께 키웁니다. ADR과 architecture.md는 따로 쓰지 않고 같이 씁니다. 구조를 설계하다 생긴 결정을 그때그때 ADR로 남기는 방식입니다.

| 단계 | 할 일 |
|---|---|
| 1 | `prd.md` 작성 및 검토 |
| 2 | `adr-backlog.md`로 정할 결정을 먼저 뽑고, ADR + `architecture.md`를 함께 쓰며 항목을 옮긴다. 범위는 첫 기능에 필요한 만큼 |
| 3 | `CLAUDE.md` + 첫 기능의 `features/*.md` → 구현 시작 |
| 4~ | 기능마다 features 문서 작성 → 구현, ADR 추가, ERD 확장을 반복 |
| 첫 배포 전 | `adr-backlog.md`의 남은 항목(운영 등)을 마무리하고, 파일과 루트 `CLAUDE.md`의 해당 줄을 지운다 |

## 이 구조를 쓰는 이유

- 문서마다 역할이 하나라서 "이건 어디에 쓰지?"를 고민할 일이 적습니다.
- 전부 레포 안에 있어서 Claude Code가 바로 읽을 수 있습니다. 항상 필요한 `architecture.md`는 `CLAUDE.md`가 불러오고, 기능 문서는 "인증 작업 전에는 `docs/features/auth.md`를 읽는다" 정도로 안내만 합니다.
- 실무 흐름(PRD → 설계 → ADR → 이슈 → PR)과 같습니다.

## 참고한 템플릿

각 템플릿은 아래 형식을 바탕으로, Claude Code 작업에 맞게 줄이거나 항목을 더해 새로 작성했습니다.

| 문서 | 참고한 형식 | 가져온 것 | 이 레포에서 바꾼 것 |
|---|---|---|---|
| `prd.md` | Google 스타일 PRD | 목표·비목표, 핵심 사용자 여정(CUJ), P0~P2 우선순위, 측정 가능한 성공 기준 | 요구사항 ID(R1, R2...)와 CUJ 연결, 섹션별 작성 안내 주석 |
| `architecture.md` | [matklad의 ARCHITECTURE.md](https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html) | 짧게 유지하는 원칙, 코드 지도(Codemap), 공통 관심사 | 뼈대로 사용 |
| `architecture.md` | [C4 모델](https://c4model.com/) | 컨테이너 다이어그램(Level 2) | Level 1, 3, 4는 넣지 않음. 필요할 때만 추가 |
| `architecture.md` | [arc42](https://arc42.org/overview) | 배포 구조(Deployment View) | 12개 섹션 중 배포만 사용. 리스크는 GitHub 이슈로 관리 |
| `adr/_template.md` | [Michael Nygard의 ADR](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) | 결정 하나당 짧은 파일 하나, 상태·배경·결정·결과, 결정을 고치지 않고 새 ADR로 대체하는 규칙 | 뼈대로 사용 |
| `adr/_template.md` | [MADR](https://adr.github.io/madr/) | 판단 기준(decision drivers), 검토한 선택지와 비교 | 선택지별 장단점 목록 대신 기준 × 선택지 비교표, "다시 검토할 조건" 섹션 추가 |
| `adr-backlog.md` | Amazon의 one-way door(Type 1) 결정 | 되돌리기 어려운 결정을 따로 구분해 신중하게 정한다는 기준 | 기준을 "쌓인 데이터나 공개한 API까지 고쳐야 하는가"로 구체화하고, 옮길 곳과 상태를 둔 임시 목록으로 만듦 |
| `features/_template.md` | 유저 스토리 (Connextra 형식) | "~로서, ~하고 싶다, ~를 위해" 형식 | 스토리마다 ID(US-1)를 붙여 인수 조건과 연결 |
| `features/_template.md` | [Gherkin의 Given / When / Then](https://cucumber.io/docs/gherkin/reference/) | 인수 조건을 상황·행동·결과로 쓰는 방식 | Gherkin 문법 대신 표로 작성, ID(AC-1)를 테스트와 작업 계획에 연결 |
| `features/_template.md` | [claude-code-spec-workflow](https://github.com/Pimzino/claude-code-spec-workflow) | 요구사항 → 설계 → 작업 순서 | 세 단계를 파일 하나에 담고, 범위 밖과 열린 질문 섹션 추가 |
| `CLAUDE.md` (루트, backend, frontend) | [Claude Code 공식 문서: How Claude remembers your project](https://code.claude.com/docs/en/memory) | 200줄 아래로 유지, 확인 가능한 문장으로 쓰기, 항상 필요한 문서는 말로 가리키지 않고 `@` import, 하위 폴더 CLAUDE.md는 그 폴더 작업 시 로드, HTML 주석은 컨텍스트에서 제외, 개인 설정은 CLAUDE.local.md | 문서 표(위치 + 읽는 시점)와 스펙 주도 작업 방식 규칙 추가 |
| `../../Desktop/sdd-example-template/.claude/settings.json` | [Claude Code 공식 문서: Configure permissions](https://code.claude.com/docs/en/permissions) | `Read` 거부 규칙, gitignore 패턴 문법, `!` 예외 규칙 | `.env` 차단 규칙만 기본으로 넣음. 명령 허용은 프로젝트마다 추가 |
| `../../Desktop/sdd-example-template/.github/pull_request_template.md` | [GitHub 문서: PR 템플릿 만들기](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository) | 저장 위치와 형식 | 확인 항목을 스펙 주도 흐름(인수 조건, 기능 문서, ADR, 범위 밖)에 맞춤 |

> Google 스타일 PRD는 공식으로 공개된 원본 템플릿이 없습니다. 구글식 PRD의 특징으로 널리 알려진 요소들을 모아 구성했습니다.
