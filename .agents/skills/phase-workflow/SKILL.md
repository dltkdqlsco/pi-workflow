---
name: phase-workflow
description: >-
  프로젝트 구현 페이즈의 전체 워크플로우를 관리합니다. 일반 페이즈는 6단계(skill)를
  순차적으로 실행하고, 마지막 페이즈는 전체 코드 검토·리팩토링·재검증 절차를 따릅니다.
  각 단계 실행 전 반드시 해당 skill 의 SKILL.md 를 읽습니다.
  사용자가 페이즈 전체 실행, 워크플로우 진행, 마지막 페이즈 완료 요청 시 사용합니다.
---

# phase-workflow

## 목적

이 스킬은 프로젝트 구현 페이즈의 전체 워크플로우를 체계적으로 관리합니다.
일반 페이즈는 6단계의 skill 을 순차적으로 실행하고, 마지막 페이즈는 전체 코드
검토·리팩토링·재검증의 별도 절차를 따릅니다. 각 단계 진입 전 반드시 해당 skill
의 SKILL.md 를 읽어서 지침을 확인합니다.

## 작업 흐름

### 1. 현재 페이즈 식별

1. 현재 실행 중인 페이즈를 식별합니다.
2. `./docs/phases/` 디렉토리에서 현재 페이즈 문서 (`phase-N.md`) 를 확인합니다.
3. 마지막 페이즈인지 아닌지를 판단합니다.

### 2. 일반 페이즈 실행 (마지막 페이즈가 아닌 경우)

다음 6단계를 순차적으로 실행합니다. 각 단계 시작 전 반드시 해당 skill 의 SKILL.md 를 읽으세요:

| 순서 | 스킬 | 설명 |
| ------ | ------ | ------ |
| 1 | `phase-executor` | 구현 페이즈 실행 |
| 2 | `apply-ui-styling` | UI 스타일링 적용 |
| 3 | `auto-test-fixer` | 테스트 실패 복구 |
| 4 | `critical-bug-review` | 버그 탐지 및 보고 |
| 5 | `phase-verifier` | 페이즈 완료 기준 검증 |
| 6 | `harness-compounder` | 실행 결과 분석 및 기록 |

각 단계의 스킬 파일 경로:

```
./.agents/skills/phase-executor/SKILL.md
./.agents/skills/apply-ui-styling/SKILL.md
./.agents/skills/auto-test-fixer/SKILL.md
./.agents/skills/critical-bug-review/SKILL.md
./.agents/skills/phase-verifier/SKILL.md
./.agents/skills/harness-compounder/SKILL.md
```

실행 순서:

1. `read(path: "./.agents/skills/phase-executor/SKILL.md")` — 스킬 지침 읽기
2. phase-executor 의 지침에 따라 구현 실행
3. `read(path: "./.agents/skills/apply-ui-styling/SKILL.md")` — 스킬 지침 읽기
4. apply-ui-styling 의 지침에 따라 UI 스타일링 적용 (웹 클라이언트인 경우)
5. `read(path: "./.agents/skills/auto-test-fixer/SKILL.md")` — 스킬 지침 읽기
6. auto-test-fixer 의 지침에 따라 테스트 실패 복구
7. `read(path: "./.agents/skills/critical-bug-review/SKILL.md")` — 스킬 지침 읽기
8. critical-bug-review 의 지침에 따라 버그 탐지 및 보고
9. `read(path: "./.agents/skills/phase-verifier/SKILL.md")` — 스킬 지침 읽기
10. phase-verifier 의 지침에 따라 페이즈 완료 기준 검증
11. `read(path: "./.agents/skills/harness-compounder/SKILL.md")` — 스킬 지침 읽기
12. harness-compounder 의 지침에 따라 실행 결과 분석 및 기록

### 3. 마지막 페이즈 실행 (마지막 페이즈인 경우)

마지막 페이즈는 6단계 스킬 실행을 무시하고 다음 3절차를 순차적으로 진행합니다:

#### 3-1. 전체 코드 검토 — 잔존 버그 확인

1. 프로젝트의 전체 코드를 검토합니다.
2. 웹 클라이언트가 있는 경우 Playwright MCP 를 사용하여 브라우저 기반 검증도 수행합니다.
   - `mcp({ tool: "playwright_browser_navigate", args: { url: "..." } })` 로 페이지 접근
   - `mcp({ tool: "playwright_get_snapshot", args: {} })` 로 상태 확인
3. 잠재적인 버그, 로직 오류, 보안 취약점을 탐지합니다.
4. 탐지 결과는 `[BLOCKING]` 또는 `[NIT]` 형식으로 분류합니다.

#### 3-2. 전체 코드 리팩토링

1. 3-1 단계에서 발견된 문제를 모두 수정합니다.
2. 코드 구조를 개선하고 중복을 제거합니다.
3. 가독성과 유지보수성을 높입니다.
4. 수정 범위는 필요 최소한으로 유지합니다.

#### 3-3. 전체 코드 재검토 — 잔존 버그 확인

1. 리팩토링 후 전체 코드를 다시 검토합니다.
2. 웹 클라이언트의 경우 Playwright MCP 로 재검증합니다.
3. 잔존 버그가 없으면 마지막 페이즈 완료로 간주합니다.
4. 잔존 버그가 있으면 3-2 단계로 돌아가 수정을 반복합니다.

### 4. 결과 보고

1. 실행한 단계와 결과를 요약하여 보고합니다.
2. 발견된 문제와 수정 사항을 명시합니다.
3. 마지막 페이즈인 경우 전체 완료 여부를 명시합니다.

## 제약 사항

- 각 단계 실행 전 반드시 해당 skill 의 SKILL.md 를 읽어야 한다.
- 일반 페이즈는 6단계를 순서대로 실행해야 한다.
- 마지막 페이즈는 6단계 스킬 실행을 무시하고 3절차를 따른다.
- 마지막 페이즈의 웹 클라이언트 검토 시 Playwright MCP 를 사용해야 한다.
- 버그는 `[BLOCKING]` 또는 `[NIT]` 형식으로 분류한다.
- 코드 리팩토링 시 수정 범위는 필요 최소한으로 유지해야 한다.
- 재검토에서 잔존 버그가 발견되면 수정을 반복해야 한다.

## 참고

- `./.agents/skills/phase-executor/SKILL.md` — 구현 페이즈 실행
- `./.agents/skills/apply-ui-styling/SKILL.md` — UI 스타일링 적용
- `./.agents/skills/auto-test-fixer/SKILL.md` — 테스트 실패 복구
- `./.agents/skills/critical-bug-review/SKILL.md` — 버그 탐지 및 보고
- `./.agents/skills/phase-verifier/SKILL.md` — 페이즈 완료 기준 검증
- `./.agents/skills/harness-compounder/SKILL.md` — 실행 결과 분석 및 기록
- `./docs/phases/phase-N.md` — 각 페이즈의 구현 상세 문서 및 완료 기준
