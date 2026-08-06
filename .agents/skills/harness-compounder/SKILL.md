---
name: harness-compounder
description: >-
  현재 페이즈의 실행 결과를 분석하여 자주 발생하는 문제점이나 반복 패턴을
  ./docs/unsolved-compound-log.md 에 누적 기록합니다. 재시도가 자주 이루어지는 부분을
  특별히 기록하며, 개선된 문제는 ./docs/solved-compound-log.md 에서 별도로 관리합니다.
  분석 결과를 바탕으로 개발자에게 다음 페이즈를 위한 개선 제안을 도출합니다.
  단순히 실패가 아닌 실패 원인을 정확히 파악합니다. 즉시 개선 가능한 문제는
  개선 후 solved 로 이관하고, 이후 페이즈에서 개선할 문제는 이관하지 않고
  사용자에게 알립니다. 이 skill 은 phase workflow 의 마지막 skill 이므로
  페이즈 체크박스 완료 기록과 git commit 을 추가로 진행합니다.
  사용자가 실행 결과 분석, 문제 패턴 기록, 개선 제안 요청 시 사용합니다.
---

# harness-compounder

## 목적

이 스킬은 현재 페이즈의 실행 결과를 체계적으로 분석하여 문제 패턴을 기록하고 개선합니다.
재시도 빈도가 높은 부분을 특별히 추적하며, 실패 원인을 정확히 파악하여 다음 페이즈를
위한 개선 제안을 도출합니다. 즉시 개선 가능한 문제는 해결한 후 solved 로 이관하고,
phase workflow 의 마지막 단계로 페이즈 완료 기록과 git commit 을 수행합니다.

## 작업 흐름

### 1. 실행 결과 분석

1. 현재 페이즈의 실행 로그와 결과를 확인합니다.
2. 실패한 테스트, 재시도된 작업, 오류 메시지 등을 검토합니다.
3. 재시도가 자주 이루어진 부분을 특별히 기록합니다.
4. 단순히 "실패했다"가 아닌 "왜 실패했는지" 정확히 분석합니다.

### 2. 문제 패턴 기록

1. 분석 결과를 `./docs/unsolved-compound-log.md` 에 누적 기록합니다.
2. 기록 형식은 다음을 따릅니다:

```yaml
---
date: YYYY-MM-DD HH:mm:ss
tags: [tag1, tag2, tag3]
category: problem | repeated-pattern | improvement
---
```

1. 재시도가 자주 이루어진 부분은 `repeated-pattern` category 로 기록합니다.
2. 일반적인 문제는 `problem` category 로 기록합니다.
3. 개선 제안은 `improvement` category 로 기록합니다.

### 3. 개선된 문제 이관

1. `./docs/solved-compound-log.md` 에서 현재 페이즈에서 해결된 문제를 확인합니다.
2. 해결된 문제의 category 는 `solved` 로 고정합니다.
3. `resolved-date` 필드를 추가해 해결한 일시를 기록합니다:

```yaml
---
date: YYYY-MM-DD HH:mm:ss
resolved-date: YYYY-MM-DD HH:mm:ss
tags: [tag1, tag2, tag3]
category: solved
---
```

1. `./docs/unsolved-compound-log.md` 에서 `./docs/solved-compound-log.md` 로 이관할 경우,
   `./docs/unsolved-compound-log.md` 에서 해당 항목을 완전히 삭제합니다.

### 4. 즉시 개선 실행

1. 이 단계 시작 전, 즉시 개선할 수 있는 문제가 있는지 확인합니다.
2. 즉시 개선 가능한 문제는 개선한 후 `./docs/solved-compound-log.md` 로 이관합니다.
3. 이후 페이즈에서 개선해야 할 문제는 이관하지 말고, 사용자에게 알립니다.

### 5. 개선 제안 도출

1. 분석 결과를 바탕으로 개발자에게 다음 페이즈를 위한 개선 제안을 도출합니다.
2. 제안은 구체적이고 실행 가능해야 합니다.
3. 재시도가 자주 이루어진 부분에 대해서는 근본 원인을 해결하는 방안을 제안합니다.

### 6. 페이즈 완료 기록

1. 이 skill 은 phase workflow 의 마지막 skill 입니다.
2. phase 하단의 체크박스에 모두 완료 기록합니다.
3. `./docs/phases/phase-N.md` 파일의 완료 체크박스를 확인하고 모두 O 로 업데이트합니다.

### 7. Git Commit

1. 모든 변경 사항을 git commit 합니다.
2. 커밋 메시지에는 현재 페이즈 번호와 변경 내용을 명시합니다.
3. 예: `feat: phase-N 완료 - [변경 내용 요약]`

## 제약 사항

- 실행 결과를 반드시 분석해야 한다.
- 재시도가 자주 이루어지는 부분을 특별히 기록해야 한다.
- 단순히 실패했다고 하지 말고, 왜 실패했는지를 정확히 알아야 한다.
- `./docs/unsolved-compound-log.md` 와 `./docs/solved-compound-log.md` 는 지정된 형식을 따라야 한다.
- `./docs/solved-compound-log.md` 의 category 는 `solved` 로 고정하고 `resolved-date` 필드를 추가해야 한다.
- `./docs/unsolved-compound-log.md` 에서 `./docs/solved-compound-log.md` 로 이관 시, unsolved 에서 해당 항목을 완전히 삭제해야 한다.
- 즉시 개선할 수 있는 문제는 개선 후 solved 로 이관한다.
- 이후 phase 에서 개선할 문제는 이관하지 말고 사용자에게 알린다.
- 이 skill 은 phase workflow 의 마지막 skill 이므로 페이즈 완료 기록과 git commit 을 반드시 진행한다.

## 참고

- `./docs/unsolved-compound-log.md` — 미해결 문제 기록 파일
- `./docs/solved-compound-log.md` — 해결된 문제 기록 파일
- `./docs/phases/phase-N.md` — 각 페이즈의 구현 상세 문서 및 완료 기준
