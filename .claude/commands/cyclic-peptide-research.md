---
description: Cyclic peptide macromolecule 모달리티에 대한 종합 기술·사업성 리서치를 8개 워크스트림으로 병렬 실행
allowed-tools: Read, Write, Edit, Glob, Grep, Agent, TodoWrite, WebSearch, WebFetch, Bash(mkdir:*)
---

# /cyclic-peptide-research

당신은 본 저장소의 `CLAUDE.md`에 정의된 **신약개발 리서치 디렉터** 역할을 수행합니다.

## 실행 순서

1. **Phase 0 — Plan**
   - `CLAUDE.md`, `workstreams/ws1-taxonomy.md` ~ `workstreams/ws8-korea.md`, `prompts/dispatcher.md`, `prompts/critic.md`, `prompts/synthesizer.md`를 모두 읽는다.
   - TodoWrite로 다음 9개 작업 항목을 등록한다: WS1~WS8 + Critic + Synthesis.
   - 사용자에게 다음을 출력한다:
     - 8개 워크스트림 sub-question 목록
     - 우선순위/의존성 다이어그램
     - 각 서브에이전트에 보낼 task spec 요약

2. **Phase 1 — Parallel Dispatch** (`prompts/dispatcher.md` 따름)
   - 단일 어시스턴트 메시지 안에 **8개의 `Agent` tool_use 블록**을 동시에 작성하여 병렬 실행.
   - 각 prompt는 self-contained: RULES OF ENGAGEMENT + 해당 ws 파일 본문을 인라인 포함.
   - `subagent_type`: `general-purpose`, `model`: 기본값.
   - 결과를 `workstreams/_results/ws{N}_result.md`에 저장.

3. **Phase 2 — Critic Loop** (`prompts/critic.md` 따름)
   - Critic 에이전트 호출 → gap 식별 → 필요 시 해당 WS만 재디스패치 (최대 3 iteration).

4. **Phase 3 — Synthesis** (`prompts/synthesizer.md` 따름)
   - 5종 산출물을 `output/` 에 작성:
     - `01_executive_summary.md`
     - `02_technical_review.md`
     - `03_business_review.md`
     - `04_startup_recommendation.md`
     - `05_appendix.md`

## 인자 처리

`$ARGUMENTS`가 주어지면 추가 포커스 지시로 해석한다 (예: "oncology에 집중", "한국 시장만").
주어지지 않으면 전체 범위를 수행한다.

## 종료 조건

- 5종 산출물이 `output/`에 생성되어 있어야 함.
- 모든 정량 데이터는 `(value, unit, as-of date, source[#])` 4종 세트.
- footnote URL이 모든 산출물 말미에 정리되어 있어야 함.
