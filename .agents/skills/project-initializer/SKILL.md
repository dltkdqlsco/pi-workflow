---
name: project-initializer
description: >-
  새로운 프로젝트의 문서 구조를 초기화합니다. 프로젝트 루트에 CLAUDE.md 또는
  AGENTS.md 개요 문서를 생성하고, docs/ 디렉터리에 RULES.md, PRD.md,
  DETAIL_SPEC.md, phases/ 디렉터리에 phase-1.md ~ phase-5.md 구현 단계
  문서를 생성합니다. 프로젝트 목적, 개발 환경, 규칙 등 정보가 부족할 경우
  개발자에게 질문하여 정보를 수집한 후 문서를 작성합니다. Pi Coding Agent 또는
  OpenAI Codex 대상이며, Claude Code인 경우 CLAUDE.md를 생성합니다.
---

# 프로젝트 초기화

## 목적

이 스킬은 새로운 프로젝트의 문서 구조를 표준화하여 초기화합니다. 프로젝트의
개요, 규칙, 요구사항, 상세 명세서, 구현 단계를 체계적인 문서로 생성하며,
정보 부족 시 개발자와의 질의응답을 통해 완성도를 높입니다.

## 작업 흐름

### 1. 에이전트 확인 및 개요 문서 결정

1. 현재 사용 중인 코딩 에이전트를 확인합니다:
   - Claude Code → `CLAUDE.md` 생성
   - OpenAI Codex 또는 Pi Coding Agent → `AGENTS.md` 생성
   - 에이전트 미확인 → 사용자에게 질문하여 확인

2. 프로젝트 루트에 개요 문서를 생성합니다:
   - 분량: 200줄 이하
   - 프로젝트의 간단한 개요 설명 (1-2문장)
   - **하위 문서 목록을 표 형식으로 명시** — 각 문서의 경로와 목적을 LLM이 한눈에 파악할 수 있도록 작성
   - 하위 문서 목록 형식:

     | 문서 경로 | 목적 |
     | ---------- | ------ |
     | `docs/RULES.md` | AI가 반드시 참고해야 할 프로젝트 전역 규칙 |
     | `docs/PRD.md` | 개발 지식이 없는 클라이언트의 요청서 (일상 용어) |
     | `docs/DETAIL_SPEC.md` | PRD 기반 상세 구현 명세서 (개발자용) |
     | `docs/phases/phase-1.md` | 구현 단계 1 — [목적] |
     | `docs/phases/phase-2.md` | 구현 단계 2 — [목적] |
     | `docs/phases/phase-3.md` | 구현 단계 3 — [목적] |
     | `docs/phases/phase-4.md` | 구현 단계 4 — [목적] |
     | `docs/phases/phase-5.md` | 구현 단계 5 — [목적] |

   - 하위 문서 간 의존 관계 명시 (예: DETAIL_SPEC.md → PRD.md 기반)

### 2. 정보 수집

다음 정보가 부족할 경우 `ask_user_question`으로 개발자에게 질문합니다:

- 프로젝트의 목적
- 개발 환경 (언어, 프레임워크, 도구)
- 반드시 지켜야 할 규칙
- 기타 특별 사항

질문은 한 번에 그룹화하여 진행합니다.

### 3. Git 초기화 확인

1. 프로젝트 루트에 `.git` 디렉터리 존재 여부 확인
2. 미존재 시 `git init` 실행
3. 문서 생성 완료 후 `git add .` 및 `git commit` 실행

### 4. docs/RULES.md 생성

프로젝트 전체에서 가장 중요한 규정 문서입니다. 단순 링크가 아닌 실제 내용을 포함합니다:

- 모든 코드는 `codes/` 디렉터리 내부에 작성 (루트 코드 금지)
- 프로젝트 전체에 중국어 한자 금지 (한글 한자어 허용)
- 한국어 우선, 사용자 한국인 가정
- 웹 검색 규칙: Playwright MCP 우선, Bing/DuckDuckGo 사용, 핵심 키워드만 사용
- `.gitignore`, `.env`, `.env.example` 구성 (`.env` 제외, `.env.example` 제공, 모두 `codes/` 내 배치)
- 민감 정보 환경변수 처리
- 포트 사용 후 페이즈 종료 시 종료
- 각 페이즈 완료 체크리스트 배치
- 페이즈 완료 시 깃 커밋 + `resume.md` 생성
- 작업 기록 즉시 `current-phase-log.md` 작성
- 로그 시간: 서울 기준 연/월/일/시/분/초, `date` 명령으로 확인
- 웹 클라이언트 테스트: Playwright MCP 필수, 스크린샷 `docs/screenshots/` 에 저장
- Playwright MCP 불가 시 작업 중단 및 보고
- 함수/메서드 문서: JavaDoc, JSDoc, docstring 철저히 작성
- 모호 시 임의 판단 금지, 작업 중지 후 질문
- Python 개발: `uv` 우선 확인, 없으면 설치 요청 (pip 금지), `uv init --python 3.12` / `uv add` / `uv run` 사용
- 프로젝트 성격에 맞는 추가 규칙 작성

### 5. docs/PRD.md 생성

- 개발 지식이 없는 클라이언트의 요청서 형식
- 개발 전문지식 불필요, 일상 업무 용어 사용
- 프로젝트의 목표, 기능, 사용자 경험을 명확히 서술

### 6. docs/DETAIL_SPEC.md 생성

- `PRD.md` 기반의 상세 구현 명세서
- 개발자가 `PRD.md` 를 받아 작성한 문서 형식
- 기술 스택, 아키텍처, 데이터 구조, API 설계 등 구체적 내용 포함

### 7. docs/phases/ 디렉터리 및 페이즈 문서 생성

1. `docs/phases/` 디렉터리 생성
2. `phase-1.md` ~ `phase-5.md` 문서 생성 (5개 이상)
3. 각 페이즈 문서 구조:
   - 페이즈 목적과 범위
   - 구현 내용 상세
   - 테스트 방법 (웹 클라이언트면 Playwright MCP, 아니면 언어/기술별 표준)
   - 완료 체크리스트 (체크박스 형식)
4. 마지막 페이즈 특별 절차:
   - 전체 코드 검토 후 수정
   - 리팩토링
   - 재검토 (잔존 버그 확인)

### 8. Git 커밋

1. 모든 문서 생성 완료 후 `git add .` 실행
2. `git commit -m "docs: 프로젝트 초기화 문서 생성"` 실행

## 제약 사항

- 모든 문서에 중국어 한자 사용 금지 (한글 한자어 허용)
- 문서화만 수행하며 실제 개발 진행하지 않음
- 정보 부족 시 임의 판단 금지, 개발자에게 질문
- Python 개발 관련: `uv` 미설치 시 pip 임의 사용 금지, 개발자에게 요청
- Playwright MCP 동작 불가 시 즉시 작업 중단 및 보고
- 함수/메서드 문서 주석 철저히 작성
- 모호한 경우 임의 판단 금지, 작업 중지 후 질문
- 로그 시간은 반드시 `date` 명령으로 확인 (서울 기준, UTC 아님)
- `.gitignore` 에 `.env` 제외, `.env.example` 별도 제공
- 민감 정보 코드 하드코딩 금지

## 참고

- [mdskills.ai — SKILL.md Best Practices](https://www.mdskills.ai/docs/skill-best-practices)
- [mdskills.ai — Create a Skill](https://www.mdskills.ai/docs/create-a-skill)
