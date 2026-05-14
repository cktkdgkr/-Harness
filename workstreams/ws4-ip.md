# WS4 — IP / Patent Landscape (지식재산 현황)

## 미션

Cyclic peptide 분야의 특허 지형을 분석하고, white space 및 freedom-to-operate 초기 검토 가이드를 제공합니다.

## Sub-questions

### 1. 핵심 플랫폼 특허 분석

각 플랫폼에 대해 (특허번호, 출원인, 출원일, 만료일, 청구항 요약, 지리적 커버리지) 수집:

- **PeptiDream PDPS 특허군**
  - Flexizyme 기반 비천연 아미노산 도입 특허 (Suga lab 원천특허 포함)
  - mRNA display 원천특허 (Roberts & Szostak, 1997 계열)
  - 비천연 macrocycle 라이브러리 특허
  
- **Bicycle Therapeutics 특허군**
  - Bicyclic peptide phage display 기술 특허
  - 2-cysteine scaffold 특허
  - BT1718, BT5528, BT8009 관련 화합물 특허

- **Stapled Peptide 특허군**
  - Aileron Therapeutics / Lanning & Verdine 원천 (Harvard)
  - RCM (Ring-Closing Metathesis) stapling
  - ALRN-6924 (MDM2/MDMX inhibitor) 화합물 특허

- **FogPharma Helicon 특허**
  - 세포 투과성 α-helix macrocycle 구조 특허

- **Oral Cyclic Peptide 특허**
  - Protagonist Therapeutics: GI-restricted cyclic peptide
  - Cyclosporine 계열 oral 개선 특허

- **Computational Design 특허**
  - Baker lab / University of Washington 특허 출원 현황
  - RFdiffusion 관련 IP

### 2. 출원 트렌드 분석 (2019-2024)

- 연도별 cyclic peptide 특허 출원 건수 추이
- 주요 출원인 순위 (기업/대학)
- 기술 카테고리별 출원 분포:
  - 화합물 특허 vs 방법 특허 vs 용도 특허
  - 플랫폼/스크리닝 기술 vs 특정 약물 후보
- 지역별 출원 현황 (US, EP, WO, JP, KR, CN)

**검색 DB:**
- Google Patents (무료)
- Espacenet (EPO, 무료)
- USPTO Patent Full-Text Database
- KIPRIS (한국특허정보원)
- J-PlatPat (일본특허청)

### 3. 만료 임박 특허 (향후 5년 내)

| 특허번호 | 출원인 | 기술 내용 | 만료 예정일 | 만료 후 기회 |
|---------|--------|-----------|-----------|------------|

- 특히 cyclosporine, vancomycin 계열 제형 특허
- 원천 플랫폼 특허 만료에 따른 제네릭/바이오시밀러 기회

### 4. White Space 분석

다음 매트릭스를 채우세요:

**특허 포화도 히트맵** (기술영역 × 표적 유형):
- 행: [head-to-tail | side-chain | disulfide | stapled | bicyclic | helicon | DEL-based | AI-designed]
- 열: [PPI inhibitor | GPCR | kinase | epigenetic | transcription factor | intracellular target]
- 셀 값: [포화/중간/희소/공백]

**White space 기회 영역 (상위 3-5개):**
1. 표적: [X] × 구조: [Y] — 특허 공백 이유 및 기술적 도전
2. ...

### 5. Freedom-to-Operate (FTO) 초기 가이드

한국 스타트업이 다음 전략을 채택할 경우의 FTO 초기 검토:
- AI 기반 de novo macrocycle 설계 → PeptiDream PDPS와 충돌 가능성?
- DEL 기반 cyclic peptide 스크리닝 → X-Chem / HitGen 특허 충돌?
- Stapled peptide 계열 신약 → Harvard/Aileron 특허 범위?
- 한국 자연물 유래 cyclotide 유도체 → 신규 IP 가능성?

**주의:** FTO는 예비 검토 수준으로, 정식 법률 의견이 아님을 명시.

## 검색 쿼리 가이드

```
site:patents.google.com "cyclic peptide" "macrocyclic" PeptiDream
site:patents.google.com "bicyclic peptide" Bicycle Therapeutics phage display
site:patents.google.com "stapled peptide" "ring-closing metathesis" Aileron
site:patents.google.com "helicon peptide" FogPharma alpha helix cell permeable
USPTO "cyclic peptide" patent application 2023 2024 assignee
Espacenet "macrocyclic peptide" CPC class A61K38 2023 2024
"patent expiry" cyclosporine vancomycin cyclic peptide generic
"white space" patent analysis cyclic peptide macrocycle
"freedom to operate" cyclic peptide startup
KIPRIS 환형펩타이드 macrocycle 특허 한국출원
```

## 출력 요구사항

- 핵심 특허 **리스트 표** (번호 | 출원인 | 기술 | 만료일 | 상태)
- White space **매트릭스 표**
- 연도별 출원 트렌드 표
- FTO 초기 검토 요약
- References
