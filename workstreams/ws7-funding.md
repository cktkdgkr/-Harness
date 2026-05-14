# WS7 — Funding & Deals (자금조달 및 딜)

## 미션

Cyclic peptide 분야의 VC 투자, IPO, M&A, 라이선싱 딜 패턴을 분석하여 투자 환경과 밸류에이션 벤치마크를 파악합니다.

## Sub-questions

### 1. VC 라운드 (최근 5년: 2020-2025)

Crunchbase, PitchBook(공개 데이터), 언론 보도에서 수집:

| 회사 | 국가 | 라운드 | 금액 (USD) | 날짜 | 리드 투자자 | Post-money 밸류에이션 |
|-----|------|--------|-----------|------|-----------|---------------------|

**필수 포함 (알려진 대형 라운드):**
- FogPharma 라운드 이력
- Circle Pharma 라운드
- Unnatural Products 라운드
- Entrada Therapeutics IPO 전 라운드
- PeptiDream 초기 라운드 (공개 데이터)
- 한국 관련 스타트업 라운드 (펩트론, 카이노스메드 등)

**추가 발굴:**
- ClinicalTrials.gov에서 Phase 1 진입 cyclic peptide 기업 → Crunchbase 역검색
- "macrocyclic peptide startup" 2021 2022 2023 2024 funding 검색

### 2. IPO 사례

| 회사 | 상장 거래소 | IPO 날짜 | 공모 규모 | 공모가 | 현재가 (조사 시점) | 시가총액 |
|-----|-----------|---------|---------|------|-----------------|---------|

포함:
- Bicycle Therapeutics (BCYC) IPO 2019
- Protagonist Therapeutics (PTGX) IPO 이력
- Entrada Therapeutics (ENTX) IPO 2021
- 기타 peptide 관련 SPAC 또는 IPO

### 3. M&A 사례

| 인수자 | 피인수자 | 발표일 | 딜 규모 | 방식 | 핵심 드라이버 |
|-------|--------|-------|--------|------|-------------|

**필수 포함:**
- UCB → Ra Pharmaceuticals (2021, $2.7B) — complement C5 cyclic peptide
- Zealand Pharma → Encycle Therapeutics (cyclic peptide 기술 인수)
- Novartis의 peptide 관련 인수
- 기타 빅파마 cyclic peptide 인수 (2020-2025 검색)

### 4. 빅파마 라이선싱 딜 패턴

각 빅파마의 cyclic peptide 모달리티 라이선싱 선호도 분석:

| 빅파마 | 파트너 | 딜 유형 | 업프론트 | 마일스톤 합계 | 체결일 | 대상 기술/표적 |
|------|-------|--------|--------|------------|-------|-------------|

**필수 커버:**
- **AstraZeneca**: PeptiDream 파트너십 현황 (2019+)
- **Sanofi**: PeptiDream 파트너십
- **Novartis**: cyclic peptide 전략
- **Roche / Genentech**: macrocycle 관심 영역
- **Lilly**: 펩타이드 모달리티 딜 (GLP-1 넘어 cyclic peptide로)
- **Merck (MSD)**: cyclic peptide PPI inhibitor 관심
- **Bristol Myers Squibb (BMS)**: PeptiDream 파트너십
- **Pfizer**: PeptiDream / oral peptide 딜
- **Takeda**: 일본 국내 cyclic peptide 딜
- **Boehringer Ingelheim**: macrocycle 전략

딜 패턴 분석:
- 선호하는 임상 단계 (preclinical vs Phase 1 vs Phase 2)
- 선호 표적 유형
- 최근 3년 트렌드 변화

### 5. 한국 정부/민간 펀딩

**정부 지원 프로그램:**
- **KDDF (Korea Drug Development Fund)**: 지원 규모, 선정 기준, cyclic peptide 인접 지원 사례
- **KHIDI (Korea Health Industry Development Institute)**: R&D 과제 및 지원금
- **K-바이오 백신 펀드**: 바이오 부문 투자 규모 및 적용 가능성
- **국가신약개발사업단 (NIDP)**: 과제 규모 및 기술 분야
- **TIPS (Tech Incubator Program for Startup)**: 바이오텍 지원 현황
- **IBK기업은행 / KDB산업은행** 바이오 전문 투자 프로그램

**민간 VC:**
- 한국에서 cyclic peptide / macrocycle 분야 투자 경험이 있는 VC 목록
- 대표 투자 사례 및 규모

### 6. 밸류에이션 벤치마크

창업팀이 활용할 수 있는 밸류에이션 기준점:
- Platform technology company (preclinical): 밸류에이션 범위
- First-in-class 후보물질 Phase 1 진입 시: 밸류에이션 배수
- 주요 딜에서 implied 밸류에이션 역산
- PeptiDream, Bicycle Therapeutics의 P/E, EV/Revenue 멀티플 (현재 시점)

## 검색 쿼리 가이드

```
"cyclic peptide" OR "macrocyclic peptide" funding raised million 2021 2022 2023 2024
"FogPharma" funding round series investors
"Circle Pharma" funding series venture capital
"Entrada Therapeutics" IPO funding history
"Ra Pharmaceuticals" UCB acquisition 2.7 billion cyclic peptide
"Zealand Pharma" Encycle acquisition cyclic peptide
"PeptiDream" AstraZeneca Sanofi BMS deal partnership upfront milestone
"Bicycle Therapeutics" deal license bigpharma 2023 2024 upfront
"Protagonist Therapeutics" license deal GSK Janssen
"macrocycle" "licensing deal" pharma 2023 2024 milestone upfront
KDDF 한국신약개발지원센터 지원 현황 2024 바이오텍
KHIDI 신약개발 지원 사업 2024
"K-바이오" 펀드 투자 규모 바이오텍 벤처캐피탈
site:crunchbase.com "cyclic peptide" startup funding
```

## 출력 요구사항

- VC 라운드 **전체 표** (연도순 정렬)
- 빅파마 라이선싱 딜 **비교 표**
- M&A 사례 **요약 표** (딜 규모 내림차순)
- 한국 정부 지원 프로그램 **요약 표**
- 밸류에이션 벤치마크 **구간 표**
- References
