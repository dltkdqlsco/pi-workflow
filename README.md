# AI 에이전트 스킬 모음

이 프로젝트는 AI 에이전트(Pi Coding Agent)가 사용할 수 있는 재사용 가능한 스킬(SKILL.md)들을 관리합니다.
모든 스킬은 `./.agents/skills/` 디렉토리에 위치하며, 각 스킬은 독립된 디렉토리와 `SKILL.md` 파일로 구성됩니다.

---

## 📁 생성된 파일 목록

| # | 스킬명 | 파일 경로 | 설명 |
| --- | -------- | ---------- | ------ |
| 1 | `project-initializer` | `.agents/skills/project-initializer/SKILL.md` | 새 프로젝트의 문서 구조 초기화 |
| 2 | `initializer-validator` | `.agents/skills/initializer-validator/SKILL.md` | 프로젝트 초기화 문서 완성도 검증 |
| 3 | `skill-creator` | `.agents/skills/skill-creator/SKILL.md` | 새 AI 에이전트 스킬 생성 |
| 4 | `skill-validator` | `.agents/skills/skill-validator/SKILL.md` | 생성된 스킬 검증 |
| 5 | `phase-executor` | `.agents/skills/phase-executor/SKILL.md` | 구현 페이즈 실행 |
| 6 | `apply-ui-styling` | `.agents/skills/apply-ui-styling/SKILL.md` | UI 스타일링 적용 |
| 7 | `auto-test-fixer` | `.agents/skills/auto-test-fixer/SKILL.md` | 테스트 실패 복구 |
| 8 | `critical-bug-review` | `.agents/skills/critical-bug-review/SKILL.md` | 버그 탐지 및 보고 |
| 9 | `phase-verifier` | `.agents/skills/phase-verifier/SKILL.md` | 페이즈 완료 기준 검증 |
| 10 | `harness-compounder` | `.agents/skills/harness-compounder/SKILL.md` | 실행 결과 분석 및 기록 |
| 11 | `phase-workflow` | `.agents/skills/phase-workflow/SKILL.md` | 전체 페이즈 워크플로우 관리 |

---

## 📖 각 스킬 설명

### 프로젝트 초기화 관련

#### `project-initializer`

새로운 프로젝트의 문서 구조를 초기화합니다. 프로젝트 루트에 `CLAUDE.md` 또는 `AGENTS.md` 개요 문서를 생성하고, `docs/` 디렉터리에 `RULES.md`, `PRD.md`, `DETAIL_SPEC.md` 및 `phases/` 디렉터리에 `phase-1.md` ~ `phase-5.md` 구현 단계 문서를 생성합니다.

**트리거:** 새 프로젝트 문서 구조 생성 요청

#### `initializer-validator`

프로젝트 초기화 문서 세트의 완성도를 검증합니다. 루트의 `CLAUDE.md` 또는 `AGENTS.md`를 기준으로 하위 문서 간 연결 관계를 확인하고, `docs/RULES.md`의 강조 표현 충분성, 문서 간 일관성, 페이즈 구조 완결성 등을 종합적으로 검토합니다.

**트리거:** 프로젝트 초기화 문서 검증 요청

### 스킬 생성/검증 관련

#### `skill-creator`

새로운 AI 에이전트 스킬(SKILL.md)을 생성합니다. YAML 메타데이터와 Markdown 본문으로 구성된 표준 SKILL.md 파일을 작성하며, 에이전트 유형(Claude Code, Pi Coding Agent, OpenAI Codex)에 따라 올바른 디렉터리에 배치합니다.

**트리거:** 새 스킬 생성 요청

#### `skill-validator`

기존 AI 에이전트 스킬(SKILL.md)을 검증합니다. YAML frontmatter 유효성, 스킬명 kebab-case 준수, 중국어 한자 미포함, 설명 3인칭 작성, 구조적 완성도 등을 점검합니다.

**트리거:** 스킬 검증 요청

### 구현 페이즈 관련

#### `phase-executor`

프로젝트 구현 페이즈를 실행합니다. 각 페이즈 시작 전 `./docs/unsolved-compound-log.md` 를 확인하여 미해결 사항을 검토한 후 개발을 진행합니다.

**트리거:** 구현 단계 실행, 페이즈 진행, 개발 작업 요청

#### `apply-ui-styling`

웹 클라이언트의 UI 스타일링을 적용하고 개선합니다. Tailwind CSS 를 기본 도구로 사용하며, 반응형 디자인을 보장합니다. Playwright MCP 로 백그라운드 캡처하면서 진행합니다.

**트리거:** UI 스타일링, 디자인 적용, 반응형 개선 요청

#### `auto-test-fixer`

테스트 실패 원인을 파악하고 코드를 수정하여 테스트를 자동 복구합니다. 웹 클라이언트는 Playwright MCP 를 사용하며, 각 언어와 기술에 맞는 테스트 프레임워크를 사용합니다.

**트리거:** 테스트 실패 복구, 테스트 코드 수정, 테스트 통과 요청

#### `critical-bug-review`

소스코드와 로그 기반으로 버그를 탐지하고 보고합니다. `./docs/current-phase-log.md` 를 참고하여 로그를 분석하며, `[BLOCKING]` 또는 `[NIT]` 형식으로 결과를 보고합니다.

**트리거:** 버그 탐지, 로그 분석, 오류 수정 요청

#### `phase-verifier`

현재 페이즈의 핵심 기능이 완전히 구현되었는지 검증합니다. 페이즈별 완료 기준을 확인하며, 체크리스트 전체 O 면 PASS, 하나라도 X 면 FAIL 로 판정합니다.

**트리거:** 페이즈 검증, 완료 기준 확인, 구현 검증 요청

#### `harness-compounder`

현재 페이즈의 실행 결과를 분석하여 자주 발생하는 문제점이나 반복 패턴을 `./docs/unsolved-compound-log.md` 에 누적 기록합니다. 재시도가 자주 이루어지는 부분을 특별히 기록하며, 개선된 문제는 `./docs/solved-compound-log.md` 에서 별도로 관리합니다.

**트리거:** 실행 결과 분석, 문제 패턴 기록, 개선 제안 요청

### 워크플로우 관련

#### `phase-workflow`

프로젝트 구현 페이즈의 전체 워크플로우를 관리합니다. 일반 페이즈는 6단계(skill)를 순차적으로 실행하고, 마지막 페이즈는 전체 코드 검토·리팩토링·재검증 절차를 따릅니다.

**트리거:** 페이즈 전체 실행, 워크플로우 진행, 마지막 페이즈 완료 요청

---

## 🚀 수행 방법

### 1. 단일 스킬 실행

에이전트에게 스킬명을 언급하며 요청하면 해당 스킬이 활성화됩니다:

```
phase-executor 로 phase-1 을 실행해 줘
```

```
apply-ui-styling 으로 UI 스타일링을 적용해 줘
```

### 2. 전체 워크플로우 실행 (권장)

`phase-workflow` 스킬을 사용하면 전체 페이즈를 자동으로 처리합니다:

```
phase-workflow 로 phase-1 을 진행해 줘
```

일반 페이즈는 다음 6단계를 순차적으로 실행합니다:

| 순서 | 스킬 | 설명 |
| ------ | ------ | ------ |
| 1 | `phase-executor` | 구현 페이즈 실행 |
| 2 | `apply-ui-styling` | UI 스타일링 적용 |
| 3 | `auto-test-fixer` | 테스트 실패 복구 |
| 4 | `critical-bug-review` | 버그 탐지 및 보고 |
| 5 | `phase-verifier` | 페이즈 완료 기준 검증 |
| 6 | `harness-compounder` | 실행 결과 분석 및 기록 |

마지막 페이즈는 6단계를 무시하고 다음 3절차를 따릅니다:

| 순서 | 절차 | 설명 |
| ------ | ------ | ------ |
| 1 | 전체 코드 검토 | 잔존 버그 확인 (웹 클라이언트면 Playwright MCP 사용) |
| 2 | 전체 코드 리팩토링 | 구조 개선 및 중복 제거 |
| 3 | 전체 코드 재검토 | 리팩토링 후 잔존 버그 재확인 |

### 3. 스킬 생성 및 검증

새 스킬을 만들고 검증하려면:

```
skill-creator 로 "my-new-skill" 스킬을 만들어 줘
```

```
skill-validator 로 "my-new-skill" 스킬을 검증해 줘
```

---

## 📂 디렉토리 구조

```
.
├── README.md                          # 이 파일
├── .agents/
│   └── skills/
│       ├── project-initializer/
│       │   └── SKILL.md
│       ├── initializer-validator/
│       │   └── SKILL.md
│       ├── skill-creator/
│       │   └── SKILL.md
│       ├── skill-validator/
│       │   └── SKILL.md
│       ├── phase-executor/
│       │   └── SKILL.md
│       ├── apply-ui-styling/
│       │   └── SKILL.md
│       ├── auto-test-fixer/
│       │   └── SKILL.md
│       ├── critical-bug-review/
│       │   └── SKILL.md
│       ├── phase-verifier/
│       │   └── SKILL.md
│       ├── harness-compounder/
│       │   └── SKILL.md
│       └── phase-workflow/
│           └── SKILL.md
└── docs/                              # 프로젝트 문서 (생성 시)
    ├── RULES.md
    ├── PRD.md
    ├── DETAIL_SPEC.md
    └── phases/
        └── phase-N.md
```

---

## 📝 스킬 형식

모든 스킬은 다음 표준 형식을 따릅니다:

```yaml
---
name: <스킬명-kebab-case>
description: >-
  <3인칭 설명. 무엇을 하는지 + 언제 트리거하는지. 최대 1024자.>
---

# <스킬명>

## 목적
...

## 작업 흐름
...

## 제약 사항
...

## 참고
...
```

---

## 📄 라이선스

이 프로젝트의 스킬들은 Pi Coding Agent 에서 사용하기 위해 생성되었습니다.
