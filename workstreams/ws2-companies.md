# WS2 — Company Intelligence (회사/플레이어 매핑)

## 미션

Cyclic peptide macromolecule 분야의 모든 주요 플레이어를 식별하고, 각 회사에 대해 투자/파트너십 의사결정에 필요한 정보를 수집합니다.

## 필수 커버 대상 (시작점 — 능동적으로 추가 발굴)

### A. 플랫폼 기술 기업
- **PeptiDream** (Japan, TSE: 4587) — PDPS platform
- **Bicycle Therapeutics** (UK, NASDAQ: BCYC) — bicyclic peptide
- **Aileron Therapeutics** — stapled peptides
- **FogPharma** — Helicon peptides
- **Circle Pharma** — macrocycle drugs
- **Protagonist Therapeutics** (NASDAQ: PTGX) — oral cyclic peptides
- **Unnatural Products** — non-natural macrocycle library
- **Spexis AG** (구 Polyphor) — macrocycle antibiotics

### B. 파이프라인 기업
- **Encycle Therapeutics** → Zealand Pharma 인수
- **Zealand Pharma** (NASDAQ: ZEAL) — peptide therapeutics
- **Ra Pharmaceuticals** → UCB 인수 ($2.7B, 2021)
- **Entrada Therapeutics** — cell-penetrating cyclic peptides
- **Cyclerion** — cyclic GMP pathway
- **Karuna Therapeutics** — muscarinic agonist (cyclic 계열 인접)
- **Peptidream** 파트너십 기업들: AstraZeneca, Sanofi, Pfizer, Novartis, BMS

### C. CDMO / CRO
- **Bachem** (SIX: BANB) — peptide synthesis CDMO
- **Lonza Peptides** — GMP peptide manufacturing
- **CordenPharma** — cyclic peptide specialization
- **Polypeptide Group** (STO: POLPE) — peptide API
- **Ambiopharm** — custom peptide synthesis
- **ChemPartner** — China-based CRO/CDMO
- **WuXi STA** — peptide API manufacturing

### D. 한국 플레이어
- **펩트론** (KOSDAQ: 087010) — 서방형 펩타이드 플랫폼
- **애니젠** — 펩타이드 합성/CDMO
- **바이오리더스** — 펩타이드 기반 플랫폼
- **카이노스메드** — 소분자/펩타이드 신약
- **한미약품** — 펩타이드 의약품 (LAPSCOVERY)
- **동아에스티** — 펩타이드 인접
- **제넥신** — 펩타이드 계열 바이오시밀러

## 각 회사별 수집 항목

1. **기본 정보**
   - 회사명 (영문/한글) / 본사 국가 및 도시 / 설립연도 / 상장 여부 (거래소: 티커)

2. **핵심 플랫폼 기술**
   - 플랫폼명 및 차별점 (1-3문장)
   - 기반 기술 (mRNA display, DEL, SPPS, computational 등)
   - 라이브러리 규모 (화합물 수, 다양성)

3. **파이프라인**
   | 약물명 | 표적 | 적응증 | 임상 단계 | 파트너 | 최신 업데이트 |

4. **재무 정보** (상장사 한정 — 최신 10-K / 20-F / 분기보고서)
   - 매출 (revenue, 연도)
   - R&D 비용 (연도)
   - Cash & equivalents
   - Cash runway (추정)
   - 시가총액 (조사 시점)

5. **주요 딜**
   - 파트너 / 계약 유형 / 계약금 (upfront) / 마일스톤 합계 / 로열티율 / 체결 시점

6. **최근 24개월 핵심 뉴스**
   - 임상 결과 (efficacy/safety 데이터)
   - CEO/CSO 주요 코멘트 및 전략 방향
   - 구조조정, M&A, 파산 여부

## 검색 쿼리 가이드

```
"PeptiDream" PDPS platform partnering deal 2023 2024
"Bicycle Therapeutics" pipeline clinical trial results 2024
"Aileron Therapeutics" ALRN stapled peptide FDA update
"FogPharma" helicon peptide funding pipeline
"Protagonist Therapeutics" oral cyclic peptide clinical
"Circle Pharma" macrocycle drug 2024
"Spexis" OR "Polyphor" macrocycle antibiotic pipeline
"Encycle" "Zealand Pharma" acquisition cyclic peptide
"Ra Pharmaceuticals" UCB acquisition complement C5 inhibitor
"Bachem" peptide CDMO capacity revenue 2024
"Lonza" peptide manufacturing expansion GLP-1 capacity
"WuXi STA" peptide API cyclic manufacturing
"펩트론" cyclic peptide pipeline 2024 Korean
"Entrada Therapeutics" ENTH cyclic peptide cell penetrating
site:sec.gov "cyclic peptide" 10-K 2024
site:ir.bicycletherapeutics.com annual report 2024
```

## 추가 발굴 전략

다음 데이터베이스에서 누락된 플레이어를 능동적으로 찾으세요:
- ClinicalTrials.gov에서 "cyclic peptide" intervention type 검색
- SEC EDGAR에서 "cyclic peptide" keyword 10-K 검색
- PitchBook/Crunchbase의 "macrocyclic peptide" 스타트업

## 출력 요구사항

- **회사 프로파일 요약 표** (회사 | 국가 | 설립 | 상장 | 플랫폼 기술 | 파이프라인 수 | 최근 딜 규모)
- 각 필수 커버 대상 회사별 **1-2페이지 상세 프로파일**
- 한국 플레이어 별도 섹션
- References
