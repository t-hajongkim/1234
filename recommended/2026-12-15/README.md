# 2026-12-15 논문 추천

> 모든 추천은 의사의 검토가 필요합니다. 자동 선별 결과이며 임상 판단을 대체하지 않습니다.

- **연구 기준일**: 2026-12-15 (Asia/Seoul 기준 어제)
- **실제 검색 기간**: 2026-11-16 ~ 2026-12-15 (기준일 1일, 7일 창에서는 관련 논문이 3편 미만이어서 30일까지 확대)
- **검색어**: `chest radiography` (보조 검색: `chest X-ray`, `chest`, `radiology report`)

## 코호트 요약 (집계값만)

`llm.hospital` 272건의 흉부 X선 영상 + 판독문/임상정보 텍스트. 5개 기관, PA 184건·AP 88건, 연령 약 9–87세, 성별 혼합. 53%가 "No Finding", 나머지는 침윤·무기폐·결절·삼출 등이며 약 18%가 다중 소견 라벨. 판독문 상태(preliminary/final/amended/addendum)가 혼재하고 모든 건에 임상정보 텍스트가 있음. 환자 단위 값은 기록하지 않음.

## 선정 논문

### 1. CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation
- 링크: http://arxiv.org/abs/2612.05878v1 (MICCAI, arXiv)
- **관련성**: 검색 증강 방식의 흉부 X선 판독문 생성에서 사실 일관성·반복 템플릿 문제를 다룸.
- **우리 데이터 근거**: 영상과 짝지어진 판독문이 전 건 존재하고, 다중 소견 라벨이 있어 질환 정합성 평가가 가능.
- **한계**: IU-Xray 학습, MIMIC-CXR 평가로 임상의 판독자 연구나 환자 코호트 결과가 없음. 272건은 검색 메모리로는 작음.

### 2. What Remains After Retraction? Evidence Withdrawal in Medical VLMs
- 링크: http://arxiv.org/abs/2612.11284v1 (NeurIPS, arXiv)
- **관련성**: 의뢰서의 잘못된 임상정보를 철회한 뒤에도 VLM이 그 영향을 받는지 흉부 X선으로 평가.
- **우리 데이터 근거**: 임상정보 텍스트와 판독문 수정(amended/addendum) 이력이 있어 정보 철회 상황과 유사한 시나리오를 점검할 수 있음.
- **한계**: VinDr-CXR 388건 기반 벤치마크이며 실제 임상 환경 검증이 아님. 본 데이터의 정정 사례가 같은 구조인지는 확인되지 않음.

### 3. RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data
- 링크: http://arxiv.org/abs/2612.14150v2 (NeurIPS, arXiv)
- **관련성**: 시각 RAG로 흉부 X선 VQA·보고서 생성의 환각률을 45.1%→15.6%로 감소(초록 보고).
- **우리 데이터 근거**: 정면 흉부 X선과 판독문 쌍, 다양한 소견 라벨로 소견 단위 정밀도 평가 가능.
- **한계**: 공개 데이터셋 평가만 있고 임상의 평가가 없음. 드문 소견(기흉, 탈장 등)은 본 코호트에서 표본이 매우 적음.

## 선별 메모

임상 코호트·외부 검증·판독자 연구 논문(예: Nature Communications 뇌종양 판독자 연구, European Radiology 골절 연구)은 영상 종류/질환이 달라 제외. 흉부 X선에 직접 해당하는 논문은 모두 방법론 중심이라 임상 근거 수준이 낮음에 유의.
