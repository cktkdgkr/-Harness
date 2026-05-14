# WS6 — Manufacturing & CDMO (제조 및 위탁생산)

## 미션

Cyclic peptide의 합성·제조 기술 현황, 주요 CDMO capacity 및 경제성, 그리고 GLP-1 수요 폭증에 의한 펩타이드 CDMO 시장 영향을 분석합니다.

## Sub-questions

### 1. 합성 방법론 비교

#### Solid-Phase Peptide Synthesis (SPPS)
- Fmoc vs Boc chemistry 비교
- Scale: mg → kg → ton 단계별 기술적 과제
- 장비: 합성기 종류 및 자동화 수준
- 수율 및 순도: 잔기 수에 따른 cumulative yield 감소 곡선
- 비용: 아미노산 비용, 수지(resin) 비용, 용매 폐기 비용

#### Liquid-Phase Peptide Synthesis (LPPS)
- 장점: 고순도, 톤 규모 scalability
- 단점: 노동집약적, 시간 소요
- Hybrid (SPPS fragment + LPPS coupling) 전략

#### Macrocyclization 단계의 기술적 도전
- Lactamization (아미드 결합 고리화) — 최적 농도, 희석 조건
- Disulfide bridge (산화 조건 제어)
- Ring-Closing Metathesis (RCM) — Grubbs catalyst 사용, 스케일업 시 안전이슈
- CuAAC Click chemistry (triazole macrocycle)
- Thioether (thiol-halide) macrocyclization
- Oxidative cyclization (Bicycle Therapeutics TBMB 기반)
- 수율 범위: 각 방법별 전형적 macrocyclization yield (%)
- 핵심 난제: racemization, epimerization, aggregation 억제

#### Biosynthetic 접근
- RiPP pathway engineering (lasso peptide, lanthipeptide)
- Cell-free protein synthesis + flexizyme
- 발효 규모에서의 titer 향상 전략

#### 정제 (Purification)
- Reverse-phase HPLC: 대규모 prep HPLC 비용 및 throughput
- SMB (Simulated Moving Bed) chromatography
- 결정화 (crystallization) 가능성

### 2. 주요 CDMO 분석

각 CDMO에 대해 수집:
| CDMO | 본사 | 특기 | GMP 캐파 (kg/년) | 최소 발주 | 단가 범위 | 리드타임 | 주요 고객/프로젝트 |

**필수 커버:**
- **Bachem** — 글로벌 최대 GMP peptide CDMO, 매출/capacity 수치
- **Lonza Peptides** — Visp 공장 확장 현황
- **CordenPharma** — cyclic peptide 전문 라인
- **Polypeptide Group** — 유럽 및 아시아 공장
- **Ambiopharm** — 특수 합성 전문
- **ChemPartner** (China) — 비용 구조
- **WuXi STA** — peptide API 라인, GLP-1 수주 현황
- **Regis Technologies** (US)
- **Novascreen Biosciences**
- **한국 CDMO**: 애니젠, 펩트론 제조 라인 현황

### 3. GLP-1 Capacity Crunch 영향 분석

- GLP-1 agonist (semaglutide, tirzepatide) 수요 급증이 peptide CDMO capacity에 미친 영향
  - Novo Nordisk, Lilly의 자체 생산 확대 vs CDMO 발주 현황
  - Bachem, Lonza 등 CDMO의 GLP-1 전용 라인 신설 투자 규모 및 시점
- **Capacity crunch 현황 (2024-2025):**
  - 리드타임 연장: 기존 6-12개월 → 현재 상황
  - 단가 상승률 추정
  - 중소 바이오텍의 CDMO 확보 난이도
- **Cyclic peptide 신약 개발사에 미치는 영향:**
  - CDMO 슬롯 확보 전략
  - 자체 생산 도입 시 투자 규모 및 시기

### 4. 경제성 분석 — 자체 생산 vs CDMO 위탁

시나리오: 한국 스타트업이 cyclic peptide 신약을 개발할 때

**Phase 1/2 임상 물질 공급 (1-10 kg 규모):**
- CDMO 위탁 비용 추정
- 자체 합성 투자 비용 (장비 + 인력)
- Break-even 분석

**상업화 단계 (100+ kg 규모):**
- 자체 생산 시: GMP 공장 투자 (최소 투자액, 운영비)
- CDMO 위탁 시: 마진 구조 및 공급 리스크

**권고 의사결정 프레임워크:**
- 어느 단계에서 내재화를 검토해야 하는가?
- 한국 정부 지원 (K-바이오 클러스터 인프라, 보조금) 활용 방안

### 5. 품질 및 분석 이슈

- Cyclic peptide 특유의 불순물 프로파일 (diastereomer, deletion, truncation)
- ICH Q3A/Q3B 불순물 기준 적용
- 구조 확인 분석법: LC-MS/MS, NMR (cyclic topology 확인)

## 검색 쿼리 가이드

```
"peptide CDMO" capacity expansion GLP-1 impact 2024 2025
Bachem peptide manufacturing capacity revenue 2024 annual report
"Lonza" peptide synthesis Visp expansion investment 2024
"WuXi STA" peptide API GLP-1 semaglutide manufacturing
"macrocyclization" scale-up yield challenge ring closing metathesis
"solid phase peptide synthesis" SPPS cost kg scale manufacturing
"GLP-1" CDMO peptide capacity shortage lead time delay 2024
"cyclic peptide" GMP manufacturing CDMO comparison cost
"Bachem" "Polypeptide Group" revenue comparison peptide market
"CordenPharma" cyclic peptide macrocycle synthesis capability
peptide CDMO Korea 애니젠 펩트론 manufacturing capacity
"peptide drug" COGS cost of goods sold manufacturing analysis
Novo Nordisk Lilly semaglutide tirzepatide peptide supply chain
```

## 출력 요구사항

- 합성 방법론 **비교 표** (방법 | 적용 규모 | 수율 | 비용 수준 | 장단점)
- CDMO **비교 표** (회사 | 캐파 | 단가 | 리드타임 | 특기)
- GLP-1 capacity crunch **영향 분석** (타임라인 + 수치)
- 자체 생산 vs CDMO **경제성 시나리오 표**
- References
