# 전병욱 | Applied AI · Data · AX/FDE

응용통계 기반으로 **데이터를 정리하고, 문제를 다시 정의하고, AI/ML을 실제 의사결정과 운영 흐름에 연결하는 일**에 관심이 있습니다.

높은 모델 점수 자체보다 **타깃 정의, 데이터 품질, 검증 구조, 오류 분석, 운영 적용 가능성**을 중요하게 봅니다.

## Featured Projects

### 1. Screw Detective — Industrial Screw Detection
라벨이 부족한 산업 이미지에서 학습 가능한 데이터를 직접 만든 CV 프로젝트입니다.

- 8개 클래스, bounding box 없는 조건에서 synthetic-data / pseudo-label pipeline 설계
- SAM 전처리, DINOv2 embedding·clustering, Copy-Paste synthetic data, auto bounding box, YOLO 실험
- Team final RF-DETR Public LB NCS: **0.7890**

[Repository →](https://github.com/bangwook1/screw-detective)

### 2. MAS9 — Churn & Retention Audit
실제 기업 데이터에서 높은 점수를 그대로 믿지 않고 **문제 정의와 검증 구조를 다시 설계한** 산학 프로젝트입니다.

- 27개 원천 테이블, 23,145명 회원 데이터 통합
- 폐업 도장 영향을 분리해 legacy churn rate **28.3% → 23.2%**
- Random split AUC 약 0.99를 이상 신호로 보고 leakage 탐지 및 Club Group Split 제안
- 최종 target audit에서 `status`와 `label_id` 불일치 확인

[Repository →](https://github.com/bangwook1/mas9-churn-retention)

### 3. Complaint Detection & Operations Dashboard
대학 익명 커뮤니티의 부정 표현에서 **실제 행정 대응이 필요한 민원**을 구분하고 운영 흐름으로 연결한 NLP 프로젝트입니다.

- 최종 분석 118,496건
- 485건 Human Review 기반 라벨 기준 점검
- Zero-shot → KoELECTRA → Active Learning
- 7개 민원 범주, 담당 부서, 긴급도 기반 운영 대시보드 설계
- Final presentation F1: **0.642**

[Repository →](https://github.com/bangwook1/complaint-detection-dashboard)

### 4. CORE AX — Corporate AI Activity & Financial Performance
기업의 AI '언급'과 실제 활동 근거를 구분하고 재무성과와 연결한 연구형 프로젝트입니다.

- 1,337 firms / 10,416 firm-years
- 49,655 representative candidate paragraphs
- Activity classifier F1: **0.8387**
- Substance: 1,892 firm-years
- Panel regression + BH-FDR multiple-testing correction
- 결과는 **observational association, not causal effect**로 해석

[Repository →](https://github.com/bangwook1/core-ax-financial-performance)

## What I Focus On

- **Applied AI / AX / FDE**: 기술을 실제 업무 문제와 운영 흐름에 연결
- **Data Analysis**: 문제 정의 → 데이터 정합성 → 분석 → 검증 → 의사결정
- **Machine Learning**: 성능 수치보다 target, leakage, split, error analysis를 중시
- **NLP / CV**: 비정형 데이터에서 라벨 부족, 분류 기준, 운영 적용 문제 해결

## Tech

`Python` `Pandas` `scikit-learn` `XGBoost` `PyTorch` `Transformers` `YOLO` `DINOv2` `SAM` `SQL`

## Background

- Chung-Ang University, Applied Statistics
- SQLD
- Data / AI / ML projects across tabular, text, image, and business operations

---

각 저장소는 채용 포트폴리오용 공개본입니다. 기업·회원·커뮤니티 원문 등 민감 데이터와 공동 소유권이 불명확한 코드는 제외했습니다.
