# WS5 — Regulatory & Clinical (규제 및 임상)

## 미션

FDA/EMA/PMDA 등 주요 규제기관의 cyclic peptide 승인 현황, 진행 중인 임상시험, 규제 가이드라인을 종합합니다.

## Sub-questions

### 1. 승인 의약품 전체 목록

다음 기관에서 승인된 모든 cyclic peptide 의약품을 나열하세요:
- **FDA** (NDA / BLA / ANDA)
- **EMA** (MA — Marketing Authorisation)
- **PMDA** (일본)
- **식약처** (한국)

각 품목에 대해:
| 약물명 | 구조 분류 | 적응증 | 표적 | 투여경로 | 승인기관 | 승인연도 | 개발사/판매사 |
|-------|---------|--------|------|---------|---------|---------|-------------|

필수 포함 사례:
- Cyclosporine A (Sandimmune, Neoral)
- Vancomycin (glycopeptide — 분류 논의)
- Daptomycin (Cubicin)
- Polymyxin B / E (colistin)
- Oritavancin (Orbactiv)
- Dalbavancin (Dalvance)
- Telavancin (Vibativ)
- Romidepsin (Istodax)
- Plitidepsin (Aplidin) — EU
- Caspofungin, Micafungin, Anidulafungin (cyclic lipopeptide)
- Bremelanotide (Vyleesi)
- Linaclotide (Linzess) — bicyclic
- Plecanatide (Trulance)
- Eptifibatide (Integrilin)
- Octreotide / Lanreotide (somatostatin analogue)
- Pasireotide (Signifor)
- Ziconotide (Prialt)
- Voclosporin (Lupkynis)
- その他 누락 품목 능동 발굴

### 2. 진행 중인 주요 임상시험

다음 데이터베이스 검색:
- ClinicalTrials.gov: "cyclic peptide" OR "macrocyclic peptide" OR "bicyclic peptide"
- EU Clinical Trials Register (EU CTR)
- JAPIC (Japan)
- ClinicalTrials.gov: Protagonist, PeptiDream, Bicycle Therapeutics, FogPharma 등 회사명 검색

수집 항목:
| NCT번호 | 약물명 | 회사 | 표적 | 적응증 | 단계 | 등록 환자 수 | 예상 완료일 | 핵심 엔드포인트 |
|--------|-------|------|------|--------|------|------------|------------|--------------|

Phase 3 및 최근 1년 내 결과 발표된 Phase 2 우선 수록.

### 3. 규제 가이드라인

**펩타이드/합성 macrocycle 관련 주요 가이드라인:**
- ICH Q6B (Specifications: Biotechnological/Biological Products) — 적용 범위
- ICH Q11 (Development and Manufacture of Drug Substances — Chemical & Biotechnological)
  - Synthetic peptide는 화학의약품 vs 생물의약품 어느 쪽?
- FDA Guidance: "ANDAs for Certain Highly Purified Synthetic Peptide Drug Products"
- FDA Draft Guidance: Complex Drug Substances (cyclic peptide 해당 여부)
- ICH M7 (Genotoxic Impurities) — SPPS 합성 시 불순물 프로파일
- EMA Guideline on development and manufacture of loco-regional delivery products
- 경구 펩타이드 Bioequivalence 이슈:
  - FDA의 oral peptide bioequivalence guidance (2023-2024 업데이트)
  - 상대적 생체이용률 입증 방법론

**한국 (식약처):**
- 합성의약품 cyclic peptide의 품목허가 경로
- 펩타이드 의약품 관련 고시 및 가이드라인
- 임상시험 IND 신청 절차

### 4. 특별 지정 (Designation) 사례

| 약물명 | 회사 | 지정 유형 | 기관 | 지정일 | 적응증 |
|-------|------|---------|------|--------|--------|

포함 항목:
- Orphan Drug Designation (ODD)
- Fast Track Designation (FTD)
- Breakthrough Therapy Designation (BTD)
- Accelerated Approval
- Priority Review

### 5. 임상 실패 사례 분석

지난 5년간 Phase 2/3에서 실패한 cyclic peptide 사례:
- 실패 이유 (efficacy / safety / PK / 기타)
- 교훈 및 규제적 시사점

## 검색 쿼리 가이드

```
site:clinicaltrials.gov "cyclic peptide" OR "macrocyclic peptide" phase 2 3
site:clinicaltrials.gov "bicyclic peptide" Bicycle Therapeutics recruiting
"FDA approved" "cyclic peptide" list complete 2024
"EMA approved" cyclic peptide marketing authorisation history
"voclosporin" FDA approval 2021 lupus nephritis cyclosporin analogue
"romidepsin" "plitidepsin" cyclic peptide approval
"linaclotide" "plecanatide" bicyclic peptide GC-C agonist approved
FDA guidance "synthetic peptide" ANDA complex drug substance 2023 2024
ICH Q11 synthetic peptide manufacturing guideline
"oral peptide" bioequivalence FDA EMA guidance challenge
"breakthrough therapy designation" peptide macrocycle 2023 2024
"orphan drug" cyclic peptide designation 2022 2023 2024
"Protagonist" PTG-300 PTG-320 regulatory FDA submission
"Bicycle Therapeutics" BT1718 BT5528 clinical trial results
食品医薬品安全처 합성 펩타이드 의약품 허가 가이드라인
```

## 출력 요구사항

- **승인 의약품 전체 표** (최소 20건 이상)
- **진행 중 임상시험 표** (Phase 2 이상 우선)
- 규제 가이드라인 요약 (FDA/EMA/식약처)
- 특별 지정 사례 표
- 규제 리스크 요약
- References
