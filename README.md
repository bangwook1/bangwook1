# 전병욱 | Applied AI / AX / Data Analytics

응용통계를 기반으로 **데이터 품질과 타깃을 검증하고, AI/ML을 실제 의사결정과 운영 흐름에 연결하는 문제**를 다룹니다.

모델 성능 자체보다 **문제 정의, validation, error analysis, 데이터 정합성, 실제 적용 가능성**을 중요하게 봅니다.

`Problem Definition → Data Quality → Modeling → Validation → Operational Use`

## Selected Projects

### 1. Complaint Detection & Operations Dashboard
**NLP / Human-in-the-loop / Operations**

대학 익명 커뮤니티의 부정 표현에서 실제 행정 대응이 필요한 민원을 구분하고 운영 흐름으로 연결했습니다.

- **My focus:** 문제 정의, Zero-shot 후보 추출, Active Learning, KoELECTRA 평가, 운영 대시보드 및 Human-in-the-loop 프로세스
- **Scale:** 최종 분석 118,496건, Human Review 485건
- **Result:** 발표자료 기준 F1 **0.642**, 7개 민원 범주와 담당 부서/긴급도 기반 운영 구조 설계

[View repository →](https://github.com/bangwook1/complaint-detection-dashboard)

### 2. Screw Detective
**Computer Vision / Synthetic Data / Pseudo-labeling**

Bounding box가 없는 산업 이미지에서 8종 나사를 탐지하기 위해 학습 신호 자체를 설계했습니다.

- **My focus:** SAM 전처리, DINOv2 embedding/clustering, Copy-Paste synthetic pipeline, auto bounding box, YOLO 실험과 오류 분석
- **Challenge:** label scarcity, class imbalance, synthetic-to-field domain shift
- **Result:** Team final RF-DETR Public LB NCS **0.7890**

[View repository →](https://github.com/bangwook1/screw-detective)

### 3. MAS9 Churn & Retention Audit
**Tabular ML / Target Definition / Leakage Detection**

실제 기업 데이터에서 높은 예측 점수를 그대로 믿지 않고, 무엇을 이탈로 볼 것인지와 검증 구조부터 다시 점검했습니다.

- **My focus:** 데이터 품질 점검, target 재정의, leakage 탐지, Club Group Split 제안, 모델 검증
- **Scale:** 27개 원천 테이블, 회원 23,145명
- **Finding:** legacy churn rate **28.3% → 23.2%**, random-split AUC 약 0.99의 leakage 가능성 확인

[View repository →](https://github.com/bangwook1/mas9-churn-retention)

### 4. CORE AX
**NLP / Large-scale Data / Statistical Validation**

DART 사업보고서에서 AI 단순 언급과 실제 활동 근거를 구분하고 기업-연도 재무패널과 연결했습니다.

- **My focus:** OpenDART 수집/파싱, 라벨 기준 설계, KLUE-RoBERTa 분류, 성숙도 측정, 패널 회귀와 다중검정 보정
- **Scale:** 1,337 firms, 10,416 firm-years, 49,655 representative paragraphs
- **Result:** Activity classifier F1 **0.8387**, 약 1,240개 고유 사양 검토, BH-FDR q<0.05 **0개**

[View repository →](https://github.com/bangwook1/core-ax-financial-performance)

## How I Work

- **Problem first:** 모델 선택보다 타깃과 업무 목적을 먼저 정의합니다.
- **Trust the evidence:** 높은 점수도 split, leakage, label quality를 확인한 뒤 해석합니다.
- **Connect to operations:** 분석이나 모델 결과가 실제 판단과 업무 흐름에서 어떻게 쓰일지까지 설계합니다.
- **State limitations:** 팀 기여와 개인 기여, 공개 가능한 근거와 한계를 구분합니다.

## Tech

`Python` `Pandas` `scikit-learn` `XGBoost` `PyTorch` `Transformers` `YOLO` `DINOv2` `SAM` `SQL`

## Selected Awards

- **2026** 중앙대학교 제7회 경영경제대학 학술제 우수상
- **2026** MAS9 산학협력프로젝트 최우수상
- **2025** 중앙대학교 데이터 분석 공모전 최우수상
- **2025** 제5회 DArt-B 학술제 최우수상
- **2025** 중앙대학교 × 서강대학교 해커톤 대상

## Credentials

**Data**  
`SQLD`

**Business Process / ERP**  
`전산회계 1급` `전산세무 2급` `ERP정보관리사 회계 1급` `ERP정보관리사 물류 2급`

**Additional IT**  
`MOS Master` `정보처리기능사`

## Background

- Chung-Ang University, Applied Statistics
- Experience across tabular data, NLP, computer vision, statistical modeling, and operational dashboards

---

각 저장소는 채용 포트폴리오용 공개본입니다. 기업/회원/커뮤니티 원문 등 민감 데이터와 공동 소유권이 불명확한 코드는 제외했습니다.
