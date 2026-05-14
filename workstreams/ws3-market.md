# WS3 — Market Sizing (시장 규모)

## 미션

글로벌 peptide therapeutics 시장에서 cyclic peptide 세그먼트의 규모를 다각도로 분석하고, 창업 관점의 TAM/SAM/SOM을 산정합니다.

## Sub-questions

### 1. 글로벌 Peptide Therapeutics 시장 (Top-down 기준선)
- 현재 시장 규모 (USD, 2023 또는 최신 기준)
- CAGR 전망 (5년: 2024-2029, 10년: 2024-2034)
- 출처별 수치 비교 후 reconciled range 제시:
  - EvaluatePharma
  - Clarivate Analytics
  - Grand View Research
  - Frost & Sullivan
  - MarketsandMarkets
  - 학술 리뷰 논문 (PubMed, Nature Reviews Drug Discovery)

### 2. Cyclic Peptide 세그먼트 추정
- 전체 peptide therapeutics 시장 대비 cyclic peptide 비중 (%)
  - 자연유래 cyclic peptide (cyclosporine, vancomycin, daptomycin 등) 포함 vs 제외 시 차이
  - 합성 macrocycle 신약 세그먼트만 별도 추정
- 2030년/2035년 cyclic peptide 시장 규모 시나리오 (베이스/낙관/비관)

### 3. 세그먼트 분해

**분류별:**
| 세그먼트 | 2023 시장 규모 | 2030 전망 | CAGR | 비고 |
|---------|--------------|-----------|------|------|
| 천연 cyclic 항생제 | | | | vancomycin, daptomycin |
| 면역억제제 | | | | cyclosporine 계열 |
| 합성 macrocycle 신약 | | | | 임상 파이프라인 기반 |
| Oral cyclic peptide | | | | GLP-1 포함 여부 명시 |

**적응증별:**
- Oncology (종양학)
- Infectious Disease (감염질환 — 항생제 포함)
- Metabolic Disease (대사질환 — GLP-1 인접 포함 여부 구분)
- CNS (중추신경계)
- Immunology / Autoimmune
- Cardiovascular
- Rare Disease / Orphan

**지역별:**
- United States
- European Union
- Japan
- China
- South Korea
- Rest of World

### 4. 가치사슬별 시장 분해
- Drug discovery (플랫폼 라이선싱)
- API manufacturing (CDMO 시장)
- Formulation & delivery
- Commercial therapeutics 매출

### 5. TAM / SAM / SOM (창업 관점)

**가정 명시 후 산정:**
- TAM: 글로벌 cyclic peptide 신약 시장 (전체)
- SAM: 한국 스타트업이 실제 접근 가능한 세그먼트
  - 예: AI-driven macrocycle design 플랫폼, 특정 적응증
- SOM: 창업 후 5년 내 점유 가능한 현실적 매출 목표

### 6. 드라이버 및 억제 요인
- 성장 드라이버:
  - GLP-1 수요 폭증과 peptide 분야 자금 유입 효과
  - "undruggable" target 시장 확대
  - AI/ML 기반 설계 효율화
  - Oral delivery 기술 돌파구
- 억제 요인:
  - 합성 난이도 및 CDMO capacity crunch
  - 규제 불확실성 (complex peptide guideline)
  - 대형 경쟁사 우위

## 검색 쿼리 가이드

```
"peptide therapeutics market" size CAGR 2024 2025 report
"cyclic peptide" "market size" billion 2024 2030
"macrocyclic peptide" market forecast EvaluatePharma Clarivate
"peptide drug" market segment oncology metabolic 2024
"cyclosporine market" size 2024 "vancomycin market" revenue
"daptomycin" "polymyxin" market revenue 2024
"oral peptide" market size GLP-1 impact forecast
"peptide CDMO" market size capacity 2024 2025
"macrocycle drug" pipeline value 2024 clinical stage
Korea peptide therapeutics market size domestic
"GLP-1" peptide manufacturing capacity shortage CDMO
site:evaluate.com peptide therapeutics 2024
```

## 출력 요구사항

- 출처별 시장 규모 수치 **비교 표** (출처 | 시장 정의 | 2023 규모 | 2030 전망 | CAGR | 신뢰도)
- Cyclic peptide 세그먼트 **추정 방법론** 명시 (bottom-up + top-down cross-check)
- TAM/SAM/SOM **워터폴 다이어그램** (마크다운 표로 대체)
- 3가지 시장 성장 시나리오
- References (EvaluatePharma, Clarivate 등 유료 DB 접근 불가 시 공개된 press release, 학술 논문 활용 명시)
