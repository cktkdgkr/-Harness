# Cyclic Peptide Research Harness

Cyclic peptide macromolecule 모달리티에 대한 다중 에이전트 리서치 하네스입니다.
연구소장 보고용 기술/사업성 검토 보고서 + 스타트업 창업 사업계획 기반자료를 동시 생성합니다.

## 빠른 시작

```bash
# Claude Code 실행 (이 저장소 루트에서)
claude

# 슬래시 커맨드
/cyclic-peptide-research

# 또는 자연어
"cyclic peptide 리서치 시작"
"run the cyclic peptide harness"
"macrocycle 시장조사"
```

## 아키텍처

트리거 → Phase 0 (계획 출력) → Phase 1 (8개 WS 병렬 디스패치)
→ Phase 2 (Critic 검증, 최대 3회 반복) → Phase 3 (Synthesizer → output/)

## 산출물

| 파일 | 내용 | 분량 |
|------|------|------|
| output/01_executive_summary.md | 경영진 요약 | 1p |
| output/02_technical_review.md | 기술 검토 보고서 | 10-20p |
| output/03_business_review.md | 사업성 보고서 | 10-20p |
| output/04_startup_recommendation.md | 창업 권고안 | 5-10p |
| output/05_appendix.md | 부록 | 무제한 |

## 디렉토리 구조

```
.
├── CLAUDE.md                          # 마스터 하네스 지침
├── .claude/
│   ├── settings.json                  # 권한/환경변수
│   └── commands/
│       └── cyclic-peptide-research.md # 슬래시 커맨드
├── prompts/
│   ├── dispatcher.md
│   ├── critic.md
│   └── synthesizer.md
├── workstreams/
│   ├── ws1-taxonomy.md ~ ws8-korea.md
│   └── _results/   (서브에이전트 결과)
└── output/         (최종 산출물)
```

## 요구사항

- Claude Code (claude-opus-4-7 이상 권장)
- WebSearch / WebFetch 권한 (settings.json 설정 완료)
- 소요 시간: 약 30-60분 (병렬 실행 기준)
