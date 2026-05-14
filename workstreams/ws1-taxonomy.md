# WS1 — Scientific Taxonomy (분류 체계)

## 미션

Cyclic peptide macromolecule의 전체 분류 체계를 구축하고, 각 카테고리의 구조적 특징·합성법·약물성·표적 가능성을 정리합니다.

## Sub-questions

1. **화학적 분류 체계**
   - Head-to-tail cyclization vs Side-chain-to-side-chain vs Head-to-side-chain vs Disulfide-bridged 각각의 구조적 정의와 대표 화합물은?
   - Homodetic (peptide bond only) vs Heterodetic (non-peptide bond 포함)의 차이와 약물성 영향은?

2. **모달리티별 세분류 — 각각에 대해 다음을 조사:**
   - **Natural cyclic peptides**: cyclosporine A, vancomycin, daptomycin, polymyxin B/E의 구조·MOA·시장 지위
   - **Cyclotides**: kalata B1 등 식물 기원 거대고리, drug scaffold 가능성
   - **Lasso peptides**: RiPP (Ribosomally synthesized and Post-translationally modified Peptides) 계열, 구조적 안정성 메커니즘
   - **Lanthipeptides**: nisin 등, 항균 스펙트럼 및 내성 이슈
   - **Bicyclic / Tricyclic peptides**: Bicycle Therapeutics BT 시리즈, 합성 방법론
   - **Stapled peptides**: α-helix stapling (RCM, hydrocarbon staple), Aileron의 ALRN-6924 임상 데이터
   - **mRNA display 기반 비천연 macrocycle**: PeptiDream PDPS (Peptide Discovery Platform System), 비천연 아미노산 도입, 라이브러리 규모
   - **DNA-encoded library (DEL) 기반**: X-Chem, HitGen 등 DEL 플랫폼과 macrocycle 적용
   - **Helicon peptides**: FogPharma의 α-helix macrocycle, 세포 투과성 메커니즘
   - **Computationally designed macrocycles**: David Baker lab (University of Washington), RFdiffusion/ProteinMPNN 적용 사례, 2024-2025 최신 논문

3. **약물성 비교 분석**
   - 각 분류별 Molecular Weight, cLogP, PSA, H-bond donor/acceptor 범위
   - "Beyond Rule of 5 (bRo5)" 공간에서의 포지셔닝
   - Oral bioavailability: cyclosporine A의 chameleonic behavior, 비천연 macrocycle의 oral BA 개선 전략
   - Membrane permeability (Caco-2, PAMPA 데이터)
   - Metabolic stability (microsomal half-life)
   - 혈중 단백 결합률 및 분포 용적

4. **표적 가능 단백질 분석**
   - Intracellular protein-protein interactions (PPI) — "undruggable" targets
   - 구체적 표적: p53-MDM2, BCL-2 family, RAS, β-catenin/TCF, Keap1-Nrf2
   - 각 표적에 대해 현재 임상 단계 cyclic peptide 사례

5. **합성/생산 방식**
   - SPPS (Solid-Phase Peptide Synthesis) vs LPPS (Liquid-Phase)
   - Macrocyclization 방법론: RCM, lactamization, disulfide, CuAAC click, thioether
   - Biosynthetic approaches: RiPP pathway engineering
   - Computational design-to-synthesis 파이프라인

## 검색 쿼리 가이드

```
"cyclic peptide classification" review 2023 2024
"macrocyclic peptide drug" "oral bioavailability" mechanism
"mRNA display" "cyclic peptide" PeptiDream PDPS library size
"stapled peptide" "alpha helix" clinical trial 2024
"helicon peptide" FogPharma mechanism cell permeability
"RiPP" lasso peptide lanthipeptide drug development
"computationally designed" macrocycle Baker lab 2024 2025
"bicyclic peptide" Bicycle Therapeutics mechanism
"DNA encoded library" macrocycle cyclic peptide hit discovery
"beyond rule of 5" macrocycle oral bioavailability Caco-2
```

## 출력 요구사항

- 분류 체계 **개요 표** (분류명 | 구조 특징 | 대표 화합물 | 합성법 | 약물성 특이사항)
- 약물성 파라미터 **비교 표** (분류 | MW 범위 | cLogP | PSA | Oral BA | 막 투과성)
- 표적 가능성 **히트맵 표** (분류 × 표적 유형)
- 각 섹션 References
