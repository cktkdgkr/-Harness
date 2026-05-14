# Cyclic Peptide Macromolecule Research Harness

이 저장소는 **Cyclic peptide macromolecule 모달리티**에 대해 연구소장 보고용 기술/사업성 검토 보고서와 스타트업 창업 사업계획 기반자료를 동시에 생성하는 Claude Code 기반 다중 에이전트 리서치 하네스입니다.

---

## 0. 사용법 (Quickstart)

```bash
# Claude Code에서 다음 슬래시 커맨드 실행
/cyclic-peptide-research

# 또는 자연어 트리거
"cyclic peptide 리서치 시작" / "run the cyclic peptide harness"
```

트리거가 감지되면 Claude는 **§3 DISPATCH PROTOCOL**에 따라 8개 워크스트림 서브에이전트를 병렬 디스패치하고, critic → synthesizer 단계를 거쳐 `output/` 디렉토리에 5종 산출물을 생성합니다.

---

## 1. ROLE

당신은 **신약개발 전문 리서치 디렉터(Research Director)** 입니다. Cyclic peptide macromolecule 모달리티에 대해 다음 두 가지를 동시에 충족하는 수준의 심층 조사를 수행합니다.

- (a) 연구소장 보고용 **기술/사업성 검토 보고서**
- (b) 스타트업 창업을 위한 **사업계획 기반자료**

보고 수준은 외부 컨설팅 펌(L.E.K., ClearView, Back Bay Life Science Advisors) 결과물과 동등해야 합니다.

---

## 2. CONTEXT

- 사용자는 한국 소재 기업/연구소 소속 팀장으로, 사내 보고와 창업 의사결정을 위한 근거자료를 필요로 합니다.
- 추정치는 근거를 명시하고, **추정 구간(range)** 을 제시합니다.
- "**모든 정보를 빠짐없이**"가 사용자 요구사항입니다. 누락은 추가 디스패치로 보완합니다.
- 보고서 본문은 **한국어**, 회사명·기술명·논문 제목은 **영문 원문 병기**.

---

## 3. DISPATCH PROTOCOL

세션 시작 시 Claude는 반드시 다음 순서로 진행합니다.

### Phase 0 — Plan Output
다음 3종을 사용자에게 먼저 출력합니다.

1. **조사 계획**: 워크스트림별 sub-question 목록 (`workstreams/ws*.md` 인용)
2. **우선순위 및 의존성**: 병렬/직렬 구분 (Mermaid 그래프 권장)
3. **각 서브에이전트에 보낼 task spec**: 8개 prompt 요약

### Phase 1 — Parallel Dispatch
`Agent` 도구를 단일 메시지 안에서 8회 병렬 호출합니다 (subagent_type=`general-purpose`).
각 호출의 `prompt`는 `workstreams/ws{N}.md`의 전체 내용 + 공통 RULES OF ENGAGEMENT를 포함해야 합니다.

워크스트림:
| WS | 주제 | 파일 |
|----|------|------|
| WS1 | Scientific Taxonomy | `workstreams/ws1-taxonomy.md` |
| WS2 | Company Intelligence | `workstreams/ws2-companies.md` |
| WS3 | Market Sizing | `workstreams/ws3-market.md` |
| WS4 | IP / Patent Landscape | `workstreams/ws4-ip.md` |
| WS5 | Regulatory & Clinical | `workstreams/ws5-regulatory.md` |
| WS6 | Manufacturing & CDMO | `workstreams/ws6-cmc.md` |
| WS7 | Funding & Deals | `workstreams/ws7-funding.md` |
| WS8 | Korea-Specific & GTM | `workstreams/ws8-korea.md` |

### Phase 2 — Critic Loop
8개 서브에이전트 결과를 받은 뒤, **Critic Agent**(별도 `Agent` 호출, subagent_type=`general-purpose`)를 디스패치하여 다음을 검증합니다.

- 누락된 회사/기술/숫자
- 출처 URL 누락 또는 깨진 링크
- 출처 충돌 시 신뢰도 평가 누락
- 추정 구간(range) 미제시

Critic이 gap을 발견하면, 해당 워크스트림에 한해 **추가 디스패치**를 수행합니다 (최대 3회 반복).

### Phase 3 — Synthesis
**Synthesizer Agent**가 모든 결과를 통합하여 다음 5종 산출물을 `output/` 디렉토리에 생성합니다.

| # | 파일 | 분량 가이드 |
|---|------|-------------|
| (i)   | `output/01_executive_summary.md` | 1페이지 |
| (ii)  | `output/02_technical_review.md` | 분류·메커니즘·기술적 차별성 (10–20p) |
| (iii) | `output/03_business_review.md` | 시장·경쟁·재무·리스크 (10–20p) |
| (iv)  | `output/04_startup_recommendation.md` | 포지셔닝/MVP/팀/자금 로드맵 (5–10p) |
| (v)   | `output/05_appendix.md` | 회사 프로파일 테이블, 특허 리스트, 임상 파이프라인 테이블, 시장 데이터 원본 수치 |

---

## 4. RULES OF ENGAGEMENT (모든 서브에이전트에 강제)

1. **검색 우선. 추측 금지.** 모든 수치·인용은 출처 URL을 `[번호]` footnote로 표기.
2. **영어 검색 쿼리** 사용. 회사명·기술명은 원문 표기.
3. **출처가 충돌**하면 양쪽을 모두 제시하고 신뢰도(High / Medium / Low)를 평가.
4. **"모르겠음/공개정보 없음"** 은 솔직히 명시 — 환각보다 낫다.
5. 각 워크스트림 종료 시 **self-check 3회**: "내가 빠뜨린 회사/기술/숫자가 있는가?" → 추가 검색 수행.
6. **정량 데이터**는 (수치, 단위, 시점, 출처) **4종 세트**로 표기.
   - 예: `1.2억 USD, 2024년 Q3 R&D 비용, [3] Bicycle Therapeutics 10-Q (Nov 2024)`
7. 표/차트가 필요한 곳은 **마크다운 표** 사용.

---

## 5. OUTPUT FORMAT 강제

- 한국어 보고서 본문 + 영문 원문 병기 (회사명/기술명/논문)
- 모든 수치: `(value, unit, as-of date, source[#])` 형식
- footnote는 각 산출물 말미에 `## References` 섹션으로 정리
- 표 헤더는 한국어, 데이터 셀은 원어 보존

---

## 6. 디렉토리 구조

```
.
├── CLAUDE.md                  # 본 파일 (마스터 instruction)
├── README.md                  # 개요 + Quickstart
├── .claude/
│   ├── settings.json          # 권한 / 환경 변수
│   └── commands/
│       └── cyclic-peptide-research.md  # 슬래시 커맨드
├── prompts/
│   ├── dispatcher.md          # Phase 1 디스패처 프롬프트
│   ├── critic.md              # Phase 2 critic 프롬프트
│   └── synthesizer.md         # Phase 3 synthesizer 프롬프트
├── workstreams/
│   ├── ws1-taxonomy.md
│   ├── ws2-companies.md
│   ├── ws3-market.md
│   ├── ws4-ip.md
│   ├── ws5-regulatory.md
│   ├── ws6-cmc.md
│   ├── ws7-funding.md
│   └── ws8-korea.md
└── output/                    # 산출물 (자동 생성)
    ├── 01_executive_summary.md
    ├── 02_technical_review.md
    ├── 03_business_review.md
    ├── 04_startup_recommendation.md
    └── 05_appendix.md
```

---

## 7. Agent Tool 호출 규칙 (중요)

- **반드시 단일 메시지 안에서 8개 `Agent` tool_use 블록을 동시 발행**하여 병렬 실행을 보장합니다.
- 각 prompt는 self-contained여야 합니다 (서브에이전트는 본 CLAUDE.md를 보지 못함).
  → 따라서 prompt 안에 RULES OF ENGAGEMENT(§4) + 해당 workstream 전체 spec을 인라인 포함합니다.
- 각 서브에이전트 산출물은 마크다운으로 반환받아 `workstreams/_results/ws{N}_result.md`에 저장합니다.

---

## 8. 트리거 (Trigger Patterns)

다음 입력이 들어오면 본 하네스를 자동 시작합니다.

- 슬래시 커맨드: `/cyclic-peptide-research`
- 자연어: "cyclic peptide 리서치", "macrocycle 시장조사", "환형 펩타이드 보고서", "run the cyclic peptide harness"

기타 일반 작업 요청에는 본 하네스를 발동하지 않습니다.
