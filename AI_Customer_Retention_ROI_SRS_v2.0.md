# Software Requirements Specification (SRS)
## AI 기반 고객 이탈 예측 및 리텐션 ROI 최적화 시스템

**Document Version:** v3.0  
**Status:** Final Sprint Baseline / Assignment-aligned — 산업체 멘토링 반영  
**Revision:** v3.0 (2026-11-23) — 산업체 멘토링(11/13 · 11/17) 반영: EDA(ANA-007 · 008), 평가 지표 · 고객군별 성능 · 선택 기준 표시(ML-009~011), 시간 분할 확정(SPLIT-004) · 반복 검증(SPLIT-005), Uplift 학습기 비교 이유(UP-008), 예산 근거(OPT-007), Rule Baseline 확정 표기(BASE-002), 혼합 전략 S6(STR-001 · 003 · 004), AI 비용 범위 확정(ROI-005 · 007 · 008), 선택 근거 · 고객 변화 화면(DB-015 · 016), 분석 에이전트(§28.1 AGT-001~006, DB-013 예외), 근거 문서(DOC-007~010), 인수 시험 · 미결정 · GATE 3 · 완료 정의 갱신 / 리뷰 반영(Plan #6): 과제 Test 고객 분리(SPLIT-001 · 004 · ML-004), 대표 ROI = 증분 마케팅 ROI(ROI-006 · STR-003), EDA 게시 범위(ANA-007 · DOC-010 · AT-ANA-03), S6 분기 실측 = GATE 3 조건(STR-004 · DB-016 · AT-STR-01), AT-AGT-01 보강 · v2.3 (2026-09-10) — 대시보드 스택을 Next.js 로 확정(DB-001/002), 결과 파일 전달 경로(DB-013), 커머스 실측 이벤트 수용(MEA-001~003) · v2.2 (2026-09-10) — 파트 격리 요구사항 ISO-001~005 신설(§33), 저장소 구조를 파트 기준으로 재편(§31) · v2.1 (2026-09-10) — 측정 계층 우선 구축 순서(§4.1 M, §5), 기간·규모 파라미터화(SIM-003), 시간 제어·Backend-only(SIM-012/013), FREEZE-001 KPI 추가  
**Based on:** `AI_ROI_과제내용.pdf`, `AI_Retention_ROI_PRD_v2.md`(v3.0)  
**Source Priority:** Assignment Original PDF > Latest PRD > Implementation Decisions  
**Target Runtime:** Python 3.10+, PyTorch 2.0+, Docker / Docker Compose, CPU  
**Submission Unit:** Public GitHub Repository  
**Required Bootstrap Command:** `docker-compose up`

---

# 0. 문서 목적

본 SRS는 과제 원문에서 요구하는 기능을 실제 구현 가능한 소프트웨어 요구사항으로 변환하고, 최신 PRD v2에서 확정한 프로젝트 설계를 기술 수준으로 구체화한다.

본 시스템은 단순 Churn Prediction Model이 아니라 다음 전체 흐름을 구현한다.

```text
Virtual Grocery Commerce Context
        ↓
Measurement Layer (Event Schema / KPI / Economic Rule / Event Sink)
        ↓
Customer Persona / Behavior Definition
        ↓
Environment Freeze
        ↓
Customer Behavior Simulator (Backend-only → Event Sink, Time Control)
        ↓
Raw Event Log
        ↓
Cohort / Journey / Feature Engineering
        ↓
Rule-based Baseline (Baseline Freeze)
        ↓
ML + DL Churn Prediction
        ↓
Uplift Modeling
        ↓
12M CLV
        ↓
6+ Customer Segmentation
        ↓
Priority / Retention Strategy
        ↓
Budget Optimization
        ↓
A/B Test
        ↓
Retention / Incremental Profit / ROI
        ↓
Monitoring / Dashboard
        ↓
Final Holdout Evaluation
```

---

# 1. 요구사항 분류 및 우선순위

- **[MUST]** 과제 원문 필수 요구사항
- **[PROJECT]** 최신 PRD에서 확정한 프로젝트 요구사항
- **[SHOULD]** 과제 권장 가이드 또는 구현 품질 권고
- **[OPTIONAL]** 보너스/확장 범위
- **[TBD]** 구현 전 Freeze가 필요한 값

충돌 시 우선순위:

```text
1. 과제 원문 PDF
2. 최신 PRD v2
3. 본 SRS 구현 제안
```

---

# 2. 시스템 목표

## 2.1 Business Goal

**[PROJECT]** 고정된 Customer Environment에서 Rule-based Marketing 대비 AI 기반 Retention Strategy가 다음 지표를 얼마나 개선하는지 검증한다.

- Retention Rate
- Churn Rate
- Repurchase Rate
- Incremental Profit
- ROI
- AI ROI

## 2.2 Assignment Success Goal

**[MUST]** 다음 End-to-End 기능을 구현한다.

1. 고객 행동 Simulator
2. Cohort / Customer Journey 분석
3. Feature Engineering
4. ML 기반 Churn Prediction
5. DL 기반 Churn Prediction
6. Uplift Modeling
7. CLV Prediction
8. Customer Segmentation / Priority
9. Retention Strategy / Budget Optimization
10. A/B Test
11. Integrated Dashboard
12. Model Monitoring
13. Documentation / Code Quality

---

# 3. 최종 제출 인터페이스

## 3.1 이탈 예측 파이프라인

```bash
python src/main.py --mode train
```

필수 결과:

- `models/`에 학습 모델 저장
- `results/`에 AUC-ROC 결과 저장
- `results/shap_summary.png` 생성
- ML/DL/Ensemble 비교 결과 저장

## 3.2 Uplift 기반 고객 세그먼테이션

```bash
python src/main.py --mode uplift
```

필수 결과:

- 고객별 Uplift Score
- Persuadables / Sure Things / Lost Causes / Sleeping Dogs
- CSV 저장
- Qini Curve 또는 Uplift Curve 저장

## 3.3 예산 최적화

```bash
python src/main.py --mode optimize --budget 50000000
```

필수 결과:

- 세그먼트별 예산 배분
- 예상 Saved Customer / Conversion
- 예상 Revenue
- 예상 ROI

## 3.4 통합 대시보드

```text
http://localhost:8501
```

필수 표시:

- 이탈 위험 현황
- Cohort Retention
- Uplift 4분면
- CLV
- 6+ Segment
- Budget Optimization
- A/B Test
- Priority Target List

---

# 4. 시스템 범위

## 4.1 In Scope

### A. Virtual Grocery Commerce Context [PROJECT]

- 반복구매형 온라인 장보기 서비스
- 신선식품 / 간편식 / 유제품 / 음료 / 생활용품
- 약 30~50개 UI Product
- Product / Price / Cost
- Cart / Purchase Funnel
- Coupon / Free Shipping / Win-back / Reminder
- Event Definition

Commerce는 Production 시스템이 아니라 Simulator와 실험을 해석 가능하게 하는 통제된 Context이다.

### M. Measurement Layer [PROJECT]

- Event Schema / 식별자 규칙 (DATA-003)
- KPI · 지표 정의 (§24 ROI, §25 Strategy Comparison)
- Economic Rule (CFG-004)
- Event Sink — 실제 서비스 UI와 Simulator가 **동일 스키마로 기록하는 단일 저장소**

구축 순서는 **A → M → B → C** 다 (PRD v2.1 §10). Measurement Layer가 Simulator보다 먼저 확정되어야 Simulator가 측정되는 행동만 구현하고 측정에 필요한 신호를 빠뜨리지 않는다. Simulator는 UI를 거치지 않고 Sink에 직접 기록한다.

### B. Customer Behavior Simulator & Tester

- 6+ Persona
- Hidden Traits
- 20,000+ Customer
- 12+ Months
- Treatment/Control Assignment
- Behavior Change
- Marketing Response
- Churn
- Event Log
- Seed Reproducibility

### C. AI Decision & ROI System

- Cohort / Journey
- Feature Store
- Churn ML/DL
- Uplift
- CLV
- 6+ Segmentation
- Priority Score
- Budget Optimization
- A/B Test
- ROI
- Dashboard
- Monitoring

## 4.2 Out of Scope

- 실제 결제/배송/재고/WMS/OMS
- 판매자 정산
- 실제 환불/교환
- Search/Recommendation 고도화
- Dynamic Pricing
- UI/UX A/B Test
- 실제 CRM 연동
- 실제 고객 데이터
- 실제 마켓컬리 브랜드/UI 복제

---

# 5. 논리 아키텍처

```text
┌──────────────────────────────────────┐
│ Virtual Grocery Commerce Context    │
│ Product / Funnel / Treatment / Cost │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ Measurement Layer                   │
│ Event Schema / KPI / Econ / Sink    │ ← 서비스 UI도 동일 스키마로 기록
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ Customer Definition                 │
│ Persona / Hidden Trait / Cycle      │
└──────────────────┬───────────────────┘
                   ↓
           ENVIRONMENT FREEZE
                   ↓
┌──────────────────────────────────────┐
│ Customer Simulator (Backend-only)   │
│ advance(N days) / Snapshot / T-C    │
│ 20K+ × 12M+ = 제출 런 하한          │
└──────────────────┬───────────────────┘
                   ↓ Raw Events → Sink
┌──────────────────────────────────────┐
│ Analytics & Feature Pipeline        │
│ Cohort / Journey / RFM / Sequence   │
└──────────────┬───────────────────────┘
               ↓
      ┌────────────────────┐
      │ Churn ML + DL      │
      │ Ensemble / SHAP    │
      └──────────┬─────────┘
                 ↓
      ┌────────────────────┐
      │ Uplift → CLV       │
      │ Segment → Priority │
      └──────────┬─────────┘
                 ↓
      ┌────────────────────┐
      │ Budget Optimization│
      └──────────┬─────────┘
                 ↓
      ┌────────────────────┐
      │ A/B Test / ROI     │
      └──────────┬─────────┘
                 ↓
      ┌────────────────────┐
      │ Dashboard/Monitoring│
      └────────────────────┘
```

---

# 6. 실행 및 배포 요구사항

## SYS-001 Docker Compose [MUST]

```bash
docker-compose up
```

하나로 전체 제출 대상 시스템이 실행되어야 한다.

**Acceptance Criteria**

- Fresh clone에서 build 성공
- Dashboard 실행 (`http://localhost:3001`, DB-002)
- Config 로드 성공
- 필요한 volume/directories 자동 생성
- 필수 결과가 없는 초기 상태에서는 생성/실행 안내 제공
- 비밀번호/Secret 하드코딩 금지

## SYS-002 CPU Compatibility [MUST]

Simulator, ML, DL, Uplift, CLV, Optimization, Dashboard 모두 CPU에서 동작해야 한다.

## SYS-003 Runtime [MUST]

```text
Python >= 3.10
PyTorch >= 2.0
```

## SYS-004 Main CLI [MUST]

```bash
python src/main.py --mode train
python src/main.py --mode uplift
python src/main.py --mode optimize --budget <KRW>
```

권장 확장:

```bash
python src/main.py --mode evaluate
python src/main.py --mode monitor
python src/main.py --mode full
```

---

# 7. Configuration Specification

## CFG-001 `config/simulator_config.yaml`

최소 관리 항목:

```yaml
simulation:
  mode: main
  profile: reference          # smoke / short / reference / long / rolling
  num_customers: 20000
  simulation_days: 365        # profile에서 유도, 직접 지정 시 override
  tick: daily
  random_seed: 42

personas:
  vip_loyal: {}
  loyal: {}
  price_sensitive: {}
  explorer: {}
  churn_progressing: {}
  new_customer: {}

churn:
  no_purchase_days: TBD
  no_login_days: TBD
  rule_operator: OR

experiment:
  assignment_method: random
  treatment_min_size: 10000
  control_min_size: 10000
```

## CFG-002 `config/model_config.yaml`

```yaml
split:
  method: temporal
  train_ratio: TBD
  validation_ratio: TBD
  test_ratio: TBD

ml:
  models: [TBD, TBD]
  cv_folds: 5
  imbalance_method: TBD
  tuning_method: TBD

dl:
  architecture: TBD
  sequence_length: TBD
  embedding_dim: TBD
  early_stopping_patience: TBD
```

## CFG-003 `config/experiment_config.yaml`

```yaml
uplift:
  treatment_id: TBD
  methods: [TBD, TBD]

ab_test:
  alpha: 0.05
  target_power: 0.8
  primary_metric: churn_rate

holdout:
  enabled: true
  development_seed: TBD
  final_holdout_seed: TBD
```

## CFG-004 `config/economic_config.yaml`

- Shipping Fee
- Product Cost Ratio
- Treatment Cost
- Message Cost
- Campaign Cost
- Base Budget
- AI Development / Operating / Monitoring Cost
- Cost Amortization Period

모두 Config로 관리한다.

---

# 8. Virtual Grocery Commerce Requirements

## COM-001 Category [PROJECT]

최소 5개:

```text
fresh_food
meal_solution
dairy
beverage
household
```

## COM-002 Product Catalog [PROJECT]

UI 기준 약 30~50개.

```text
product_id
product_name
category
selling_price
unit_cost
gross_margin
active_status
```

## COM-003 Commerce Funnel [PROJECT]

```text
Visit → Product View → Add To Cart → Checkout → Purchase → Return Visit → Repurchase
```

## COM-004 Lifecycle Funnel

```text
Signup → First Purchase → Repurchase → Loyal → At Risk → Churn
```

## COM-005 Treatment Space [PROJECT]

```text
T0 No Treatment
T1 Free Shipping
T2 Fixed Amount Coupon
T3 Strong Win-back Coupon
T4 Repurchase Reminder
```

과제 필수 Uplift MVP는 우선 Binary Treatment로 구성한다.

```text
Control = T0
Treatment = 선택된 단일 Treatment
```

---

# 9. Customer Simulator Requirements

## SIM-001 Persona [MUST]

`config/simulator_config.yaml`에 최소 다음 6개 Persona를 정의한다.

1. VIP 충성고객
2. 일반충성고객
3. 가격민감형
4. 탐색형
5. 이탈진행형
6. 신규가입자

각 Persona는 행동 파라미터와 Population Ratio를 가진다.

## SIM-002 Hidden Trait [PROJECT]

```text
base_visit_frequency
base_purchase_probability
average_order_value
purchase_cycle
price_sensitivity
coupon_sensitivity
shipping_fee_sensitivity
brand_loyalty
repurchase_propensity
base_churn_propensity
marketing_responsiveness
marketing_fatigue
search_propensity
cart_abandonment_propensity
cs_contact_propensity
review_propensity
```

Hidden Trait Table은 Feature Store와 분리한다.

## SIM-003 Scale [MUST]

Main:

```text
customers >= 20,000
simulation period >= 12 months
```

Small:

```text
customers = 5,000
simulation period = 6 months
```

**[PROJECT]** 위 값은 제출 런의 하한이다. 기간·고객 수는 실행 프로파일(`simulation.profile`)로 관리하며 임의 기간(1개월~수 년)을 지원해야 한다. 구간 관계 제약(warmup ≥ 최장 Feature Window, label window 고정, CLV horizon만큼 런 진행)은 PRD §24 [PROJECT-DECISION]을 따른다.

## SIM-004 Treatment / Control [MUST]

```text
Treatment >= 10,000
Control >= 10,000
```

- group label 저장
- random seed 저장
- size validation 필수

## SIM-005 Generated Churn Rate [MUST]

```text
15% <= churn_rate <= 25%
```

AI 결과를 본 뒤 이 수치를 맞추기 위한 사후 Simulator 튜닝은 금지한다.

## SIM-006 Event Type [MUST]

최소 8개 이상. 표준 Event Set:

```text
session_start
page_view
search
product_view
add_to_cart
remove_from_cart
checkout_start
purchase
coupon_exposed
coupon_clicked
coupon_use
campaign_exposed
push_sent
review
cs_contact
return_visit
```

Derived State:

```text
inactive
at_risk
churn
```

`churn` State/Event는 Training Feature로 사용하지 않는다.

## SIM-007 Time-based Behavior Change [MUST]

필수 표현:

- Visit Frequency 감소
- Purchase Cycle 증가
- Session Duration 감소

프로젝트 추가:

- Cart Abandonment 변화
- Search-to-Purchase Conversion 변화
- Coupon Response 변화
- Repurchase Probability 변화

## SIM-008 Marketing Response [MUST]

고객별/Persona별로 최소 다음 반응을 표현한다.

```text
Positive
Neutral
Negative
```

Uplift 관점에서 Persuadable / Sure Thing / Lost Cause / Sleeping Dog가 생성 가능해야 한다.

## SIM-009 Churn Configurability [MUST]

Churn 정의는 Config 변경 가능해야 한다.

과제 예시:

```text
30일 미구매 OR 60일 미접속
```

프로젝트 초기 가설:

```text
At Risk = 28일 미구매
Churn = 42일 이상 미구매
```

단, Freeze 전 최종 결정한다.

## SIM-010 Treatment Assignment [MUST]

Random Assignment 또는 Propensity Score Matching을 지원한다.

프로젝트 기본값은 Random Assignment.

Balance Check 최소 항목:

- Persona Distribution
- Historical Purchase Count
- AOV
- Recency
- Baseline Churn Risk

## SIM-011 Reproducibility

동일 `simulator_version + customer_seed + random_seed + config_version`이면 결과를 재현할 수 있어야 한다.

## SIM-012 Time Control [PROJECT]

Simulator는 상태를 가진 엔진으로 다음 인터페이스를 제공한다.

```text
init(seed, num_customers, profile)
advance(n_days)
snapshot() / restore(snapshot_id)
apply_treatment(assignments)
```

- `advance(a)` 후 `advance(b)`의 결과는 `advance(a+b)`와 이벤트 단위로 동일해야 한다 (분할 불변성).
- 의사결정 계층은 `apply_treatment → advance(label_window_days) → 평가`를 반복할 수 있어야 한다.
- `snapshot/restore`로 동일 시점에서 전략별로 분기해 비교할 수 있어야 한다 (STR-002 동일 환경).

## SIM-013 Backend-only Execution [PROJECT]

- Simulator는 서비스 UI를 거치지 않고 Measurement Layer의 Event Sink에 직접 기록한다.
- 기록 스키마는 실제 서비스 UI가 기록하는 것과 동일하다 (DATA-003).
- 성능 목표: 20,000명 × 30일 생성 ≤ 수 분 (CPU 단일 노드).
- 측정되지 않는 행동은 구현하지 않되, 예측 신호와 무관한 잡음 행동은 유지한다 (PRD §10 주의).


---

# 10. Data Model

## DATA-001 Customer Master

```text
customer_id
signup_date
persona
initial_state
customer_seed
treatment_group
service_version
customer_version
simulator_version
```

## DATA-002 Hidden Trait Table

```text
customer_id
base_visit_frequency
base_purchase_probability
purchase_cycle
price_sensitivity
coupon_sensitivity
shipping_fee_sensitivity
brand_loyalty
marketing_responsiveness
marketing_fatigue
...
```

**Integrity Rule**

- Feature Store Join 금지
- ML/DL Input 금지
- Dashboard Targeting 근거로 직접 사용 금지

## DATA-003 Event Log

```text
event_id
customer_id
timestamp
event_type
session_id
product_id
category
quantity
unit_price
order_id
order_amount
coupon_id
campaign_id
treatment_id
treatment_group
experiment_id
session_duration
page_type
service_version
customer_version
simulator_version
random_seed
```

## DATA-004 Marketing Action

```text
campaign_id
treatment_id
treatment_type
minimum_order_amount
discount_amount
discount_rate
shipping_discount
message_cost
campaign_cost
valid_from
valid_to
```

## DATA-005 Churn Prediction

```text
customer_id
prediction_timestamp
model_version
feature_version
churn_probability
predicted_label
threshold
```

## DATA-006 Uplift Prediction

```text
customer_id
uplift_model_version
baseline_outcome_probability
treatment_outcome_probability
uplift_score
uplift_segment
```

## DATA-007 CLV Prediction

```text
customer_id
clv_model_version
predicted_clv_12m
clv_percentile
high_value_flag
```

## DATA-008 AI Segment

```text
customer_id
segment
churn_probability
uplift_score
predicted_clv_12m
priority_score
recommended_action
expected_action_cost
expected_incremental_value
```

---

# 10.1 Measurement Ingestion (MEA)

**[PROJECT]** 측정 계층은 시뮬레이터 생성분과 **`Ecommerce_Service`의 실측 동작**을 같은 스키마로 받는다 (PRD v2.3 §10).

## MEA-001 Single Contract [MUST]

두 소스가 동일한 DATA-003 스키마로 동일한 Sink에 기록한다. 저장소 간 런타임 의존은 없으며 공유하는 것은 스키마뿐이다. 커머스가 기록해야 할 이벤트와 필드는 `AI_ROI/docs/event_schema.md`를 정본으로 한다.

## MEA-002 Source Distinction [MUST]

수집한 이벤트의 출처를 구분할 수 있어야 한다.

```text
simulator_version, random_seed 가 있으면  → 시뮬레이터 생성분
둘 다 null 이면                          → 커머스 실측분
```

실험 결과 산출에는 **시뮬레이터 생성분만** 사용한다. 실측분을 섞으면 처치·통제 배정이 성립하지 않는다. 실측분은 스키마 검증과 현실성 대조에 사용한다.

## MEA-003 Partial Source Tolerance [MUST][PROJECT]

커머스가 아직 제공하지 않는 필드가 있어도 수집이 실패하지 않아야 한다. 2026-09-10 기준 미제공: `category`, 원가 기반 값, 이벤트 기록 자체 (`Ecommerce_Service` #24~#30).

- 누락 필드를 **0이나 기본값으로 조용히 채우지 않는다.** null로 두고 결손을 기록한다.
- 결손 필드에 의존하는 지표는 **계산 불가로 표시**한다. 추정값을 만들어내지 않는다.
- 수집 리포트에 소스별 필드 충족률을 남긴다.

근거: 원가가 없으면 기여이익이 계산되지 않는데(PRD §62), 이를 0으로 채우면 이익이 매출과 같아져 **잘못된 결론이 조용히 만들어진다.**

---

# 11. Dataset Pipeline Requirements

## PIPE-001 Reproducible Build [SHOULD]

```bash
python src/data/make_dataset.py
```

```text
Customer Generator
→ Behavior Simulator
→ Raw Event Save
→ Preprocessing
→ Feature Generation
→ Processed Dataset
```

`make_dataset.py`는 SIM-012 엔진을 `init → advance(required_run_days)`로 호출하는 래퍼다. 오케스트레이션(기간별 반복)은 엔진을 직접 호출한다.

## PIPE-002 Storage

```text
data/raw/
data/processed/
```

Parquet 권장, CSV 허용.

## PIPE-003 Leakage-safe Window [PROJECT]

```text
Observation Window
→ Feature Cutoff
→ Prediction Horizon / Label Window
```

Feature Cutoff 이후 Event는 Feature로 사용할 수 없다.

---

# 12. Cohort & Customer Journey

## ANA-001 Cohort Retention [MUST]

가입월 기준 다음 Retention을 산출한다.

```text
M1 / M3 / M6 / M12
```

## ANA-002 Cohort Churn [MUST]

Cohort별 Churn Rate 차이를 분석하고 시각화한다.

## ANA-003 Result Persistence [MUST]

Retention Curve Visualization을 `results/`에 저장한다.

## ANA-004 Last 30-day Churn Sequence [MUST]

이탈 고객의 마지막 30일 Event Sequence에서 공통 패턴 상위 5개를 추출한다.

## ANA-005 Pre-Churn Event Frequency [MUST]

이탈 직전 장바구니 포기, CS 문의 등 주요 Event 빈도를 분석한다.

## ANA-006 Journey Funnel [MUST]

```text
Signup → First Purchase → Repurchase → Loyal → Churn
```

각 단계의:

- Conversion Rate
- Drop-off Rate
- 평균 체류 기간
- 주요 이탈 시점

을 계산한다.

## ANA-007 Data Exploration (EDA) [PROJECT · v3.0]

PRD §35.1. 관측 데이터로 다음을 산출한다.

```text
전체 이탈 고객 비율 · 기간별 추이
구매 간격 분포
처치군별 재구매율
```

결과: `results/eda/*.csv` · `results/eda/*.png` — **시스템 팀 관측 EDA(ANA-007 · 008)만** 둔다. 숨은 Persona 라벨 · `data/hidden/` · `data/ground_truth/` 를 쓰지 않는다(ISO-003). 시뮬 팀 내부 EDA 는 여기 두지 않는다(DOC-010).

## ANA-008 Churn by Observable Tier [PROJECT · v3.0]

관측 가능한 고객 등급별 이탈률을 낸다 — 가치 등급(구매 금액 구간) · 구매 횟수 · 가입 시기(신규 / 기존) · 주 구매 상품군. 등급 구간은 결과를 보기 전에 정한 고정 규칙(분위수 등)으로 나눈다.

---

# 13. Feature Engineering

## FE-001 30+ Feature [MUST]

`docs/feature_dictionary.md`에 30개 이상 Feature를 정의한다.

각 Feature Definition은 최소 다음을 포함한다.

```text
feature_name
category
definition
calculation
window
data_source
missing_policy
outlier_policy
business_meaning
leakage_risk
```

## FE-002 RFM [MUST]

```text
recency
frequency
monetary
```

## FE-003 Behavior Change >= 5 [MUST]

예:

```text
visit_count_change_2w
purchase_frequency_change
purchase_interval_change
session_duration_change
cart_conversion_change
coupon_response_change
```

## FE-004 Purchase Cycle Anomaly [MUST]

```text
purchase_cycle_anomaly
= days_since_last_purchase / average_purchase_interval
```

Zero Division 처리 필수.

## FE-005 Session Quality >= 3 [MUST]

```text
avg_session_duration
page_views_per_session
search_to_purchase_conversion
```

## FE-006 Sequence Feature >= 2 [MUST]

```text
recent_event_sequence_embedding
behavior_pattern_cluster_id
```

## FE-007 Temporal Feature [MUST]

```text
weekday_purchase_ratio
weekend_purchase_ratio
morning_activity_ratio
evening_activity_ratio
```

## FE-008 Journey Feature [MUST]

```text
current_journey_stage
days_in_current_stage
days_signup_to_first_purchase
repurchase_count
```

## FE-009 Missing Value [MUST]

모든 Feature에 명시적 Missing Policy를 적용한다.

## FE-010 Outlier [MUST]

모든 수치 Feature에 Outlier 처리 또는 검증 정책을 적용한다.

---

# 14. Feature Store

## FS-001 Store Type [MUST]

다음 중 하나:

- Redis
- File-based Feature Store

MVP는 File-based를 우선 권장한다.

## FS-002 Metadata

최소:

```text
customer_id
feature_version
feature_cutoff_time
generated_at
```

---

# 15. ML Churn Prediction

## ML-001 Tree Model >= 2 [MUST]

다음 중 최소 2개:

```text
XGBoost
LightGBM
CatBoost
```

## ML-002 Imbalance Handling [MUST]

최소 하나:

```text
SMOTE
class_weight
Focal Loss
```

## ML-003 5-Fold Cross Validation [MUST]

5-Fold CV를 수행한다.

## ML-004 Test AUC [MUST]

```text
AUC-ROC >= 0.78
```

**[v3.0]** SPLIT-004 의 Test — 최종 모델 학습 고객을 뺀 t2 고객 — 에서 GATE 3 동결 뒤 1회 판정한다. 고객이 겹치는 t2 평가(기존 고객의 미래 시점 평가, DR-179)는 따로 싣되 이 판정에 쓰지 않는다.

## ML-005 Hyperparameter Tuning [MUST]

Grid Search 또는 Optuna.

## ML-006 Threshold Analysis [MUST]

0.5 자동 고정 금지.

최소 비교:

```text
threshold
precision
recall
f1
target_count
expected_campaign_cost
```

## ML-007 SHAP [MUST]

- Global Importance
- Local Interpretation
- Top 10 Feature Importance

필수 파일:

```text
results/shap_summary.png
```

## ML-008 Model Versioning

예:

```text
models/churn_xgboost_v1.pkl
models/churn_lightgbm_v1.pkl
```

학습 Metadata:

```text
model_version
dataset_version
feature_version
parameters
cv_score
test_score
created_at
```

## ML-009 Evaluation Set [MUST · v3.0]

PRD §38.1. 후보 모델마다 다음을 낸다.

```text
roc_auc · pr_auc
confusion_matrix (운영 임계값)
precision · recall · f1
lift_at_k · capture_rate_at_k   (k = 10%, 20%, 30%)
brier · ece · 확률 분포(구간별 고객 수)
```

## ML-010 Segment-wise Performance [PROJECT · v3.0]

PRD §38.2. ANA-008 등급과 AI 세그먼트(SEG-002)마다 ML-009 지표를 낸다. 성능이 낮은 고객군은 결과에 표시하고 숨기지 않는다. 모델 적용 범위를 고객군으로 제한할지는 Validation 으로만 정한다.

## ML-011 Selection Rule & Display [MUST · v3.0]

- 튜닝 · 모델 선택은 SPLIT-004 의 Validation(시간 순서 검증)으로 한다. Test · Final Holdout 은 쓰지 않는다.
- 1차 기준 · 보조 확인 규칙을 GATE 3 전에 결정 기록(DR)으로 고정한다. 기본값: 1차 = 시간 순서 검증 ROC-AUC, 보조 = 상위 20% 리프트 · 보정.
- 결과 파일에 `selection_basis` · `selection_metric` · 후보별 선택 점수를 남긴다.
- **CLI 요약 · 대시보드 · `docs/model_report.md` 는 선택에 쓴 점수를 다른 점수(무작위 교차검증 등)와 구분해 같은 자리에 보여준다.**

Acceptance Criteria:

- 선택 점수가 가장 높은 후보와 `best_proposed` 가 일치한다.
- CLI 요약만 읽어도 "어떤 점수로 무엇을 골랐는지"가 보인다.

---

# 16. Deep Learning Churn

## DL-001 Architecture [MUST]

PyTorch로 직접 구현:

```text
LSTM 또는 Transformer
```

## DL-002 Input [MUST]

Customer Event Sequence를 입력으로 받는다.

## DL-003 Sequence Preprocessing [MUST]

- Event Tokenization/ID Mapping
- Padding
- Embedding
- Sequence Truncation

## DL-004 Early Stopping [MUST]

Validation Metric 기반 Early Stopping 적용.

## DL-005 Same Test Set [MUST]

ML/DL은 동일 Test Customer Set으로 평가한다.

## DL-006 Ensemble [MUST]

ML + DL 결합 성능 향상 여부를 실험한다.

가능한 방식:

- Weighted Probability Average
- Stacking

## DL-007 Artifacts [MUST]

```text
models/churn_dl_v*.pt
results/dl_training_log.*
docs/model_report.md
```

`model_report.md`에 ML 대비 비교 및 최종 모델 선택 근거를 기록한다.

---

# 17. Dataset Split Integrity

## SPLIT-001 Customer Separation

동일 고객이 Train/Test에 동시에 포함되지 않아야 한다.

**[v3.0]** 유지한다. 시간 분할(SPLIT-004)에서도 과제 Test 는 최종 모델의 학습 표본(t1 · t_prior)에 든 고객을 뺀다. Validation(시간 순서 검증)은 (고객, 기준일) 단위로 학습 · 평가 표본이 겹치지 않으면 된다(#218).

## SPLIT-002 Future Leakage Prevention

Prediction Cutoff 이후 Event 사용 금지.

## SPLIT-003 Common Test Population

ML/DL/Ensemble 비교는 같은 Test Population에서 수행한다.

## SPLIT-004 Temporal Split [PROJECT · v3.0 확정]

PRD §43.1. 고정 비율이 아니라 기준일과 라벨 창으로 나눈다.

| 구분 | 데이터 | 쓰임 |
|---|---|---|
| Train | t1 Feature · 탐색 실험 무처치군 42일 라벨 | 학습 |
| Validation | t_prior 학습 → t1 평가(시간 순서 검증) | 튜닝 · 선택(ML-011) |
| Test | t2 Feature · 무처치 분기 42일 라벨 — **최종 모델 학습 고객 제외**(SPLIT-001) | GATE 3 동결 뒤 1회 평가 · ML-004 |
| Final Holdout | 별도 seed (HOLD-001) | GATE 4 |

- 고객이 겹치는 t2 평가는 "기존 고객의 미래 시점 평가"(DR-179)로 따로 싣고 ML-004 판정에 쓰지 않는다.
- 고객 분리 Test 의 고객 수 · 등급 분포(ANA-008)를 함께 적는다 — t1 탐색 실험 대상이 아니던 고객이 중심이라 구성이 다르다. 표본이 작아 AUC 를 낼 수 없으면 판정 불가와 사유를 적는다.
- 무작위 5-Fold CV(ML-003)는 함께 싣되 선택 근거로 쓰지 않는다.

## SPLIT-005 Rolling-origin Backtest [SHOULD · v3.0]

사전 기간 안에서 기준일을 여러 번 옮겨 학습 → 평가를 반복하고, 기준일별 ML-009 지표의 평균 · 흔들림을 낸다. 채택한 시계열 검증 전략과 이유를 결정 기록으로 남긴다.

---

# 18. Uplift Modeling

## UP-001 T/C Data [MUST]

Simulator의 Treatment/Control 데이터를 사용한다.

## UP-002 Model >= 2 [MUST]

다음 중 최소 2개:

```text
T-Learner
S-Learner
X-Learner
Causal Forest
```

## UP-003 CATE [MUST]

고객별 Uplift Score(CATE)를 산출한다.

## UP-004 Four Quadrants [MUST]

```text
Persuadables: Uplift > positive threshold + Baseline Churn High
Sure Things: Uplift ≈ 0 + Baseline Churn Low
Lost Causes: Uplift ≈ 0 + Baseline Churn High
Sleeping Dogs: Uplift < 0
```

Threshold는 Config로 관리한다.

## UP-005 Evaluation [MUST]

Qini Curve 또는 Uplift Curve.

권장 추가:

- AUUC
- Uplift by Decile

## UP-006 Persuadables Analysis [MUST]

관찰 가능한 Feature 기준으로 Persuadables 특성을 분석한다.

## UP-007 Output [MUST]

```text
docs/uplift_analysis.md
results/uplift_scores.csv
results/uplift_segments.csv
```

## UP-008 Learner Rationale [PROJECT · v3.0]

PRD §46.1. `docs/uplift_analysis.md` 에 학습기별 비교 이유(S-learner 기준선 · T-learner · X-learner 와 군 크기 차이)와 Validation Qini 선택 결과를 적는다. 선택 점수 표시는 ML-011 과 같은 규칙을 따른다.

---

# 19. CLV

## CLV-001 Method [MUST]

다음 중 하나:

```text
BG/NBD + Gamma-Gamma
또는 Machine Learning-based CLV
```

## CLV-002 Horizon [MUST]

향후 12개월.

## CLV-003 High-value [MUST]

상위 20% Customer를 High-value로 분류한다.

## CLV-004 Validation [MUST]

Actual vs Predicted 비교.

평가 지표는 구현 방식에 맞게 선택하고 문서화한다.

## CLV-005 Output [MUST]

```text
results/clv_predictions.csv
```

필수 Column:

```text
customer_id
predicted_clv_12m
clv_percentile
high_value_flag
```

---

# 20. 6+ Customer Segmentation

## SEG-001 Input [MUST]

```text
churn_probability
uplift_score
predicted_clv_12m
```

## SEG-002 Minimum 6 Segments [MUST]

기본:

1. High-value Persuadables
2. High-value Sure Things
3. High-value Lost Causes
4. Low-value Persuadables
5. Low-value Lost Causes
6. New Customers

Sleeping Dogs를 별도 Segment로 유지하는 것을 권장한다.

## SEG-003 Segment Statistics [MUST]

각 Segment별:

```text
customer_count
ratio
average_clv
average_churn_probability
average_uplift
```

## SEG-004 Priority Score [MUST]

과제 기본:

```text
Priority Score = Uplift Score × CLV
```

프로젝트 확장:

```text
Expected Incremental Value
= Expected Uplift × Expected Customer Value - Expected Treatment Cost
```

## SEG-005 Output [MUST]

```text
results/segments_6plus.csv
```

필수 Column:

```text
customer_id
segment
churn_probability
uplift_score
predicted_clv_12m
priority_score
```

---

# 21. Retention Strategy

## RET-001 Required Document [MUST]

```text
docs/retention_strategy.md
```

## RET-002 Strategy Definition [MUST]

각 Segment별 최소:

```text
objective
action
coupon_or_benefit
message_strategy
estimated_unit_cost
expected_effect
targeting_rule
no_action_rule
```

## RET-003 Default Strategy Mapping

| Segment | Strategy |
|---|---|
| HV Persuadable | 적극 Retention Treatment |
| HV Sure Thing | 할인 최소화 |
| HV Lost Cause | 비용 통제 + 심층 분석 |
| LV Persuadable | 저비용 Coupon/Reminder |
| LV Lost Cause | No Action |
| New Customer | Onboarding |
| Sleeping Dog | Marketing Suppression |

---

# 22. Budget Optimization

## OPT-001 Objective [MUST]

```text
Maximize Σ(Uplift_i × CLV_i × Action_i)
```

## OPT-002 Constraint [MUST]

```text
Σ(Cost_i × Action_i) <= Budget
```

## OPT-003 Algorithm [MUST]

Baseline으로 Greedy 또는 Linear Programming 중 하나.

## OPT-004 CLI [MUST]

```bash
python src/main.py --mode optimize --budget 50000000
```

## OPT-005 What-if [MUST]

```text
50% Budget
100% Budget
200% Budget
```

각 Scenario에 대해:

- Target Count
- Expected Conversion
- Expected Saved Customers
- Expected Revenue
- Expected ROI

## OPT-006 Persistence

```text
results/budget_allocation.csv
results/optimization_summary.json
results/what_if_analysis.csv
```


## OPT-007 Budget Rationale [PROJECT · v3.0]

PRD §52.1. 결과 파일과 대시보드에 기준 예산을 세 가지로 함께 표시한다.

```text
C_rule (S1 계획 비용, DR-170)
C_rule ÷ 규칙 대상 고객 수      — 고객당 단가
C_rule ÷ 같은 기간 매출         — 매출 대비 비율
```

What-if 는 C_rule 배수와 함께 예산이 묶이는 구간(#274 에서 결과 전에 고정한 비율)을 포함한다.

---

# 23. A/B Test

## AB-001 Virtual Experiment [MUST]

Simulator Data로 가상 A/B Test를 수행한다.

## AB-002 Power Analysis [MUST]

```text
alpha = 0.05
power target >= 0.8
```

필요 Sample Size를 통계적으로 산출한다.

## AB-003 Statistical Test [MUST]

Treatment vs Control Churn/Retention 차이에 대해:

- Chi-square
- 또는 Z-test for proportions

## AB-004 Confidence Interval [MUST]

95% CI를 산출한다.

## AB-005 p-value [MUST]

p-value와 `p < 0.05` 여부를 명시한다.

## AB-006 Report [MUST]

```text
docs/ab_test_report.md
```

포함:

- Hypothesis
- Assignment Method
- Balance Check
- Sample Size
- Power Analysis
- Effect Size
- Test Method
- p-value
- 95% CI
- Statistical Significance
- Business Interpretation

---

# 24. Business / ROI

## ROI-001 Revenue

```text
Revenue = Σ(order_amount)
```

## ROI-002 Contribution Profit [PROJECT]

```text
Contribution Profit
= Revenue
- COGS
- Coupon Discount
- Shipping Subsidy
- Campaign Cost
- Message Cost
```

## ROI-003 Incremental Contribution [PROJECT]

```text
Incremental Contribution
= Contribution Profit_AI - Contribution Profit_Rule
```

## ROI-004 AI Net Incremental Value [PROJECT]

```text
AI Net Incremental Value
= Incremental Contribution - AI Cost
```

## ROI-005 AI ROI [PROJECT]

```text
AI ROI
= AI Net Incremental Value / AI Investment Cost
```

**[v3.0 확정]** AI Investment Cost 는 금액으로 계산할 수 있는 비용만 넣고, 로컬 PC 실행이라 학습 · 추론 · 모니터링 컴퓨팅을 0원으로 가정한다(ROI-007). 이 가정에서 위 식은 분모가 0 이므로 전략 비교의 대표 ROI 는 **증분 마케팅 ROI** 로 낸다.

```text
roi = incremental_profit_vs_S1 / (marketing_cost − marketing_cost_S1)
```

분모 ≤ 0 이면 계산 불가로 두고 사유를 적는다(0 으로 채우지 않는다).

## ROI-006 Interpretation Rule

다음은 성공으로 보지 않는다.

```text
Revenue 증가 + Profit 감소
Retention 증가 + Coupon/Marketing Cost 폭증
```

**[v3.0]** 최종 판단은 Incremental Profit 과 증분 마케팅 ROI(ROI-005)로 한다. 추가 마케팅비 ≤ 0 이면 ROI 는 계산 불가로 두고 사유와 구분(`roi_case`)을 적는다. AI ROI 는 ROI-007 서버 비용 민감도 표에서만 "AI ROI(서버 비용 가정)"으로 따로 표시한다.

## ROI-007 Cost Scope & Sensitivity [PROJECT · v3.0]

| 항목 | 값 |
|---|---|
| 개발 인력 · 시간 | 제외 — 금액 1대1 환산 불가 |
| 컴퓨팅(학습 · 추론 · 모니터링) | 0원 가정 — 로컬 실행 |
| 마케팅 비용 | 측정값(ROI-002) |

서버 비용 민감도: 월 서버 비용을 몇 단계로 가정해 AI Net Incremental Value · "AI ROI(서버 비용 가정)" 을 함께 낸다. 이 가정과 한계는 `docs/` limitations 에 적는다.

## ROI-008 Agent Operating Cost [PROJECT · v3.0]

분석 에이전트(AGT)의 LLM 호출 비용을 호출 단위로 기록한다. 전략 실행 비용이 아니므로 전략 ROI 에 넣지 않고 "분석 운영비"로 따로 표시한다.

---

# 25. Strategy Comparison

## STR-001 Strategy Set [PROJECT]

```text
S0 No Action
S1 Rule Based
S2 Churn AI
S3 Churn + Uplift
S4 Churn + Uplift + CLV
S5 Full AI + Budget Optimization
S6 Rule + AI                      (v3.0, STR-004)
```

## STR-002 Same Environment [PROJECT]

모든 Strategy는 동일한:

```text
Service Version
Customer Population
Behavior Rule
Economic Rule
Random Seed Design
```

에서 비교한다.

## STR-003 Final Table

| Strategy | Churn | Retention | Repurchase | Revenue | Marketing Cost | Contribution Profit | Incremental Profit | 증분 마케팅 ROI |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| No Action | | | | | | | | |
| Rule Based | | | | | | | | |
| Churn AI | | | | | | | | |
| Churn + Uplift | | | | | | | | |
| + CLV | | | | | | | | |
| Full AI + Budget | | | | | | | | |
| Rule + AI (S6) | | | | | | | | |

**[v3.0]**

- 증분 마케팅 ROI = ROI-005 식. 추가 마케팅비 ≤ 0 이면 계산 불가 + 사유 · 구분(`roi_case`), 빈칸이나 0 으로 두지 않는다.
- AI ROI 는 이 표에 넣지 않는다 — ROI-007 민감도 표의 "AI ROI(서버 비용 가정)".
- S6 은 분기 실측 전에는 "What-if 기대값" 행으로 구분해 싣고 실측 행과 섞지 않는다(STR-004).

## STR-004 Hybrid Strategy (S6) [PROJECT · v3.0]

PRD §61.1.

```text
대상 = S1 규칙 대상(BASE-002) 전원
처치 = 고객별로 AI 가 T1~T4 중 선택
예산 상한 = C_rule
```

- 형태(#274 D-1)는 결과를 보기 전에 실제 캠페인 운영 형태를 기준으로 골랐다.
- 1차 평가는 What-if 기대값, GATE 3 전에 시뮬레이터 분기 실측을 추가한다. 분기를 더할 때 분기 프로토콜 · 결과 파일 · S8 연결 키를 시뮬 팀과 맞춘다.
- **분기 실측 완료는 GATE 3 동결 조건이다.** 실측 전 S6 값은 STR-003 · DB-016 에서 "What-if 기대값"으로 표시하고 실측값과 섞지 않는다.
- S6 에서 아낀 예산을 규칙 밖 고객에게 쓰는 확장은 What-if 로만 낸다.

---

# 26. Environment / Baseline Freeze

## FREEZE-001 Environment Gate [PROJECT]

Main Experiment 전에 다음을 Lock한다.

```text
SERVICE v1
CUSTOMER PERSONA v1
HIDDEN TRAIT RULE v1
BEHAVIOR RULE v1
ECONOMIC RULE v1
CHURN DEFINITION v1
TREATMENT RESPONSE v1
EVENT SCHEMA v1
KPI DEFINITION v1
```

## FREEZE-002 No Result-driven Simulator Tuning

AI 결과가 낮다는 이유로 다음을 수정하지 않는다.

- Persona Ratio
- Churn Propensity
- Purchase Probability
- Treatment Effect
- Marketing Responsiveness

## FREEZE-003 Simulator Defect

Simulator 설계 결함 수정 시:

```text
Simulator Version Up
→ Previous Experiment Invalid
→ Baseline Re-run
→ All AI Strategies Re-run
```

## BASE-001 No Intervention

```text
S0 = No Marketing
```

## BASE-002 Rule-based [PROJECT · v3.0 확정 표기]

```text
마지막 구매 후 28~90일 · 주문 2회 이상
→ T3 (7,000원 쿠폰)
순서: 마지막 구매가 오래된 고객부터
```

정본은 `src/decision/strategies.py` 의 `S1_RULE` 과 DR-145 다. GATE 2 에서 잠근다(BASE-003).

## BASE-003 Baseline Lock

AI 결과를 본 뒤 Baseline Rule을 변경하지 않는다.

---

# 27. Final Holdout

## HOLD-001 Separate Seed [PROJECT]

```text
Development Customer Seed
Final Holdout Customer Seed
```

## HOLD-002 No Holdout Tuning

Holdout은 다음에 사용하지 않는다.

- Hyperparameter Tuning
- Threshold Selection
- Strategy Selection
- Budget Policy Tuning

## HOLD-003 Final Evaluation

최종 확정 Strategy를 별도 Holdout Population에서 평가한다.

---

# 28. Dashboard

## DB-001 Framework [MUST][PROJECT]

**Next.js + TypeScript.** 확정 근거는 PRD v2.3 §69를 따른다.

요약: `Plan/DESIGN.md`가 커머스와 대시보드의 공유 디자인 시스템을 정의하고 대시보드 전용 토큰·패턴을 이미 규정하는데, Streamlit으로는 사이드바 폭·지표 카드 형태·컨테이너 폭 기반 반응형·표 행 높이·그림자 규정을 충족할 수 없다. 무엇보다 `Ecommerce_Service`에서 동작 중인 토큰 생성 파이프라인을 재사용할 수 없어 **토큰을 두 벌 관리**하게 되고 DESIGN.md의 정본 원칙이 깨진다.

과제 원문의 Streamlit / Dash / Gradio 선택지는 **기존 과제 기준**이며 이 프로젝트의 제약이 아니다.

## DB-002 Port [MUST][PROJECT]

```text
http://localhost:3001
```

`Ecommerce_Service`가 3000을 사용하므로 3001을 쓴다. 과제 원문의 `8501`은 Streamlit 기본 포트를 전제한 값이다.

## DB-003 Churn View [MUST]

- Total Customers
- Churn Risk Distribution
- At-risk Count
- Model AUC

## DB-004 Cohort View [MUST]

- M1/M3/M6/M12 Retention Curve

## DB-005 Uplift View [MUST]

- Four Quadrant Distribution
- Count/Ratio
- Uplift Distribution

## DB-006 CLV View [MUST]

- CLV Distribution
- Top Customers
- High-value 20%

## DB-007 Segment View [MUST]

- 6+ Segment Distribution
- Avg CLV
- Avg Churn
- Priority Score

## DB-008 Optimization View [MUST]

- Budget Input
- Allocation Result
- Expected ROI
- 50/100/200% Scenario

## DB-009 A/B View [MUST]

- Control/Treatment
- Lift
- p-value
- 95% CI
- Significance Status

## DB-010 Target List [MUST]

```text
customer_id
churn_probability
uplift_score
CLV
segment
priority_score
recommended_action
```

## DB-011 Manual Refresh [MUST]

Data Update는 최소 수동 새로고침을 지원한다.

## DB-012 UI/Logic Separation [SHOULD]

`dashboard/`는 표시에 집중하고 **계산을 수행하지 않는다.** 지표·집계·모델 산출은 `src/decision/`이 배치로 계산해 결과 파일로 남기고, 대시보드는 그 파일을 읽어 표시한다.

## DB-013 Data Delivery [MUST][PROJECT]

```text
src/decision/*  (Python)
      ↓  배치 산출
results/*.json · results/*.csv
      ↓  파일 읽기
dashboard/  (Next.js)
```

- 별도 API 서버를 두지 않는다. 요구되는 갱신은 수동 새로고침(DB-011)뿐이고 실시간 조회가 없다.
- **예외(v3.0):** 분석 에이전트(AGT)는 대시보드 서버 쪽에서 외부 LLM API 를 호출한다. 도구는 이 절의 결과 파일만 읽는다 — 우리 쪽 API 서버를 따로 두지 않는다.
- 결과 파일이 없는 초기 상태에서는 **생성 방법을 안내**한다 (SYS-001 Acceptance Criteria와 동일).
- 결과 파일에는 `data_version` · `simulator_commit` · 생성 시각을 포함해 대시보드가 **무엇을 보여주고 있는지** 표시할 수 있게 한다.

## DB-014 Isolation [MUST][PROJECT]

`dashboard/`는 ISO-001의 `decision` 파트와 동일한 제약을 받는다.

- 읽기 허용: `results/`, `data/processed/`
- 접근 금지: `data/hidden/`, `data/ground_truth/`, `src/simulator/`
- `dashboard/`에도 `AGENTS.md`와 `CLAUDE.md`를 둔다 (ISO-004)

## DB-015 Model Selection Basis View [MUST · v3.0]

이탈 · Uplift 화면에 고른 모델 · 선택 기준 · 선택 점수를 다른 점수와 구분해 표시한다(ML-011). ML-009 지표(혼동행렬 · 상위 리프트 · 확률 분포)와 ML-010 고객군별 지표를 보인다.

## DB-016 Strategy Outcome Change View [PROJECT · v3.0]

PRD §67.2. 같은 예산에서 S1 · S4 · S5 · S6 를 썼을 때 세그먼트별 재구매 · 이탈 고객 수의 S0 대비 변화를 한 화면에 보인다. 화면 첫 줄에 "결정할 것"과 근거 수치를 둔다. S6 분기 실측 전에는 S6 을 "What-if 기대값"으로 구분 표시한다(STR-004).

# 28.1 Analysis Agent (AGT) [PROJECT · v3.0]

PRD §67.1.

## AGT-001 Embedded Panel

대시보드 안의 패널로 제공한다(별도 챗봇 앱이 아니다). 고객 · 세그먼트 · 전략 화면에서 열 수 있다.

## AGT-002 Read-only Tools

도구는 결과 파일(DB-013)을 읽어 값을 돌려주기만 한다 — 고객 조회 · 세그먼트 요약 · 전략 비교 · 예산 What-if · 모델 선택 근거. 새 지표를 계산하지 않는다(DB-012). 쓰기 · 발송 · 설정 변경 도구는 두지 않는다.

## AGT-003 Grounded Text Output

답은 텍스트 요약 + 근거 수치 + 출처 파일로 낸다. 수치는 도구가 돌려준 값만 쓴다. 추천은 하되 실행하지 않는다.

## AGT-004 Isolation

DB-014 와 같은 제약을 받는다. `data/hidden/` · `data/ground_truth/` · 시뮬레이터 내부를 도구 입력이나 프롬프트에 넣지 않는다.

## AGT-005 Absence State

API 키 미설정 · 호출 실패 · 도구 결과 파일 없음은 각각 그대로 표시한다. 빈 답이나 추측으로 채우지 않는다.

## AGT-006 Cost Log

호출마다 모델 · 입출력 토큰 · 비용을 기록한다(ROI-008). API 키는 환경 변수로만 받고 저장소에 넣지 않는다.

---

# 29. Model Monitoring

## MON-001 Data Drift [MUST]

PSI 또는 KS-test.

## MON-002 Performance over Time [MUST]

```text
AUC
Precision
Recall
```

시간별 추적.

## MON-003 Alert [MUST]

- Drift Threshold 초과
- Performance 저하

시 Alert 생성.

## MON-004 Output [MUST]

```text
results/monitoring_report.json
```

최소 구조:

```json
{
  "generated_at": "...",
  "drift_method": "PSI",
  "features": {},
  "threshold_exceeded": [],
  "performance_over_time": [],
  "alerts": []
}
```

---

# 30. Required Artifacts

| Artifact | Path | Acceptance |
|---|---|---|
| Feature Dictionary | `docs/feature_dictionary.md` | 30+ Feature |
| Model Report | `docs/model_report.md` | ML/DL/Ensemble 비교 |
| Retention Strategy | `docs/retention_strategy.md` | 6+ Segment 전략 |
| CLV Predictions | `results/clv_predictions.csv` | 고객별 CLV + Top 20% |
| 6+ Segments | `results/segments_6plus.csv` | Priority Score |
| Monitoring | `results/monitoring_report.json` | PSI/KS + Alert/Threshold |
| A/B Report | `docs/ab_test_report.md` | Power + p-value + CI |
| Uplift Report | `docs/uplift_analysis.md` | Qini/Uplift + 4분면 |
| SHAP Summary | `results/shap_summary.png` | Top 10 Feature |

---

# 31. Repository Structure

**[PROJECT]** 구조는 §33 ISO-001의 파트 경계를 반영한다. 각 파트 디렉터리에는 `AGENTS.md`와 `CLAUDE.md`를 함께 둔다 (ISO-004).

```text
project/
├── README.md
├── AGENTS.md                  ← 에이전트 지침 본문
├── CLAUDE.md                  ← @AGENTS.md import 한 줄
├── docker-compose.yml
├── requirements.txt
├── config/
│   ├── simulator_config.yaml
│   ├── model_config.yaml
│   ├── experiment_config.yaml
│   └── economic_config.yaml
├── src/
│   ├── AGENTS.md · CLAUDE.md          ← 파트 지도
│   ├── main.py
│   ├── measurement/                   ← 창구. 아무에게도 의존하지 않는다
│   │   ├── AGENTS.md · CLAUDE.md
│   │   ├── schema.py
│   │   ├── sink.py
│   │   ├── kpi.py
│   │   └── economics.py
│   ├── simulator/                     ← 출제자
│   │   ├── AGENTS.md · CLAUDE.md
│   │   ├── api.py                     ← init/advance/snapshot/restore/apply_treatment
│   │   ├── customer_generator.py
│   │   ├── assignment.py
│   │   ├── make_dataset.py
│   │   └── _internal/                 ← Hidden Trait · τ · Potential Outcome
│   │       ├── AGENTS.md · CLAUDE.md
│   │       ├── traits.py
│   │       ├── behavior.py
│   │       └── treatment_effect.py
│   ├── decision/                      ← 수험생
│   │   ├── AGENTS.md · CLAUDE.md
│   │   ├── analytics/       cohort.py · journey.py
│   │   ├── features/        rfm.py · behavior_change.py · session_quality.py
│   │   │                    temporal.py · sequence.py · feature_store.py
│   │   ├── models/          churn_ml.py · churn_dl.py · ensemble.py
│   │   │                    evaluate.py · explain.py
│   │   ├── uplift/          learners.py · evaluate.py · segmentation.py
│   │   ├── clv/             clv_model.py
│   │   ├── segmentation/    customer_segments.py
│   │   ├── optimization/    budget_optimizer.py
│   │   ├── strategies/      rule_based.py · ai_strategies.py
│   │   ├── experiments/     ab_test.py · statistics.py
│   │   └── monitoring/      drift.py
│   ├── diagnostics/                   ← 채점자. 아무도 import하지 않는다
│   │   ├── AGENTS.md · CLAUDE.md
│   │   ├── loader.py
│   │   └── uplift_oracle.py
│   └── orchestration/                 ← 지휘자
│       ├── AGENTS.md · CLAUDE.md
│       └── runner.py
├── dashboard/                         ← Next.js. decision 과 동일한 격리 제약 (DB-014)
│   ├── AGENTS.md · CLAUDE.md
│   ├── package.json
│   └── app/
├── data/
│   ├── raw/                  전체 접근
│   ├── processed/            전체 접근
│   ├── hidden/               simulator · diagnostics 만
│   └── ground_truth/         diagnostics 전용
├── models/
├── results/                  decision · orchestration 만
├── docs/
└── tests/
    └── test_isolation.py     파트 격리 강제
```

`src/experiments/assignment.py`는 처치 배정이 시뮬레이터의 책임이므로 `src/simulator/assignment.py`로 둔다. `src/monitoring/`은 운영 판단이므로 `decision` 하위에 둔다.

---

# 32. Code Quality / Documentation

## CQ-001 Modularization [MUST]

기능별 모듈 분리.

## CQ-002 Training / Evaluation Separation [MUST]

모델 학습과 평가 코드 분리.

## CQ-003 Config Separation [MUST]

Path / Threshold / Hyperparameter / Budget / Secret 하드코딩 금지.

## CQ-004 Docstring [MUST]

주요 Function/Class에 Docstring.

## CQ-005 Notebook Isolation [SHOULD]

Notebook은 EDA/간단 실험에 한정하고 최종 Pipeline은 `src/*.py`에 구현.

## CQ-006 Branch Strategy [MUST]

Git Flow 또는 GitHub Flow 사용.

## DOC-001 README [MUST]

최소 포함:

- Project Overview
- Architecture Diagram
- Quick Start
- `docker-compose up`
- CLI Usage
- Repository Structure
- Dataset Generation
- Model/Uplift/Optimization 실행법
- Dashboard 접속법
- Output Paths

## DOC-002 Feature Dictionary [MUST]

피처 계산법 + 비즈니스 의미 + Leakage Risk.

## DOC-003 Model Report [MUST]

ML/DL/Ensemble 비교 및 최종 선택 근거.

## DOC-004 Retention Strategy [MUST]

6+ Segment 전략, 목적함수, 제약조건.

## DOC-005 Uplift Analysis [MUST]

Uplift 방법, CATE, Qini/Uplift, 4분면 해석.

## DOC-006 A/B Report [MUST]

Power, Sample Size, Test, p-value, CI, 해석.

## DOC-007 Company & Customer Rationale [PROJECT · v3.0]

PRD §5.4 · §17.1. 가정한 회사 상황, 참고 자료 → 고객 유형 · 행동 가정 → 생성 수치의 흐름. 숨은 값은 적지 않는다. 담당: 시뮬 팀.

## DOC-008 Churn Definition Rationale [PROJECT · v3.0]

PRD §28.1. 이탈 기준의 근거(구매 주기 분포 + 공개 참고 자료, 출처 포함).

## DOC-009 Root-cause Procedure [PROJECT · v3.0]

PRD §80 Risk 11. 결과가 나쁠 때 모델 문제와 데이터 문제를 가르는 절차와 팀 간 질문 경로.

## DOC-010 EDA Report [PROJECT · v3.0]

ANA-007 · ANA-008 결과 해석. 시스템 팀 EDA 와 시뮬 팀 EDA 는 각각 따로 쓰고 서로의 비공개 정보를 담지 않는다.

| | 시스템 팀 EDA | 시뮬 팀 EDA |
|---|---|---|
| 대상 | 관측 이벤트 · 탐색 실험(ANA-007 · 008) | Persona 설계 의도 대비 생성 결과 |
| 게시 위치 | `results/eda/` · 대시보드 · 리포트 | 시뮬 팀 내부 문서(시스템 팀 must_not_read) |
| 팀 간 공유 | 시뮬 팀은 `results/` 를 읽지 않는다 | 관측 통계 공개판(#163)만 — Persona 라벨 · 생성 규칙 · 처치 효과 실측 제외 |

---

# 33. Non-functional Requirements

## NFR-001 Reproducibility

```text
service_version
simulator_version
customer_seed
random_seed
dataset_version
feature_version
model_version
strategy_version
experiment_version
```

기록.

## NFR-002 Leakage Prevention

Hidden Trait 및 Future Event가 AI Feature에 포함되면 안 된다. 강제 수단은 ISO-001~005를 따른다.

## NFR-003 Experiment Integrity

Control/Treatment 간 다음은 동일해야 한다.

- Customer Behavior Rule
- Service Rule
- Economic Rule

차이는 Treatment Policy뿐이어야 한다.

## NFR-004 Maintainability

새 Feature/Model/Treatment 추가 시 기존 코드 수정 범위를 최소화한다.

## NFR-005 Logging

주요 단계는 식별 가능한 로그를 남긴다.

```text
[Simulator]
[Feature]
[Model]
[Uplift]
[CLV]
[Optimization]
[A/B]
[Monitoring]
```

## NFR-006 Error Handling

입력/결과 파일 부재 시 원인과 해결 방법을 명확히 출력한다.

---

# 33.1 Part Isolation (ISO)

**[PROJECT]** PRD v2.2 §21.1의 격리 아키텍처를 검증 가능한 요구사항으로 옮긴다.

## ISO-001 Part Boundary [MUST]

소스는 다음 5개 파트로 나눈다. 파트 경계는 §31 구조를 따른다.

```text
measurement   창구   — 아무에게도 의존하지 않는다
simulator     출제자 — 정답을 생성한다
decision      수험생 — 행동 기록만으로 추론한다
diagnostics   채점자 — 사후 진단 전용
orchestration 지휘자 — 명령만 내린다
```

## ISO-002 Import Restriction [MUST]

| 모듈 | 금지 대상 |
|---|---|
| `src.decision` | `src.simulator`, `src.diagnostics` |
| `src.simulator` | `src.decision`, `src.diagnostics` |
| `src.measurement` | `src.simulator`, `src.decision`, `src.diagnostics` |
| `src.orchestration` | `src.simulator._internal`, `src.diagnostics` |

`src.diagnostics`는 **어떤 모듈도 import하지 않는다.** 리포트 생성 단계에서 독립 실행한다.

## ISO-003 Data Path Restriction [MUST]

| 경로 | 접근 가능 |
|---|---|
| `data/raw/`, `data/processed/` | 전체 |
| `data/hidden/` | `simulator`, `diagnostics` |
| `data/ground_truth/` | `diagnostics` 전용 |
| `results/` | `decision`, `orchestration` |

`simulator`는 `results/`를 읽지 않는다. AI 성능을 근거로 한 시뮬레이터 조정을 차단하기 위함이다 (FREEZE-002).

## ISO-004 Agent Guides [MUST]

`src/`와 각 파트 디렉터리에 `AGENTS.md`(본문)와 `CLAUDE.md`(`@AGENTS.md` import 한 줄)를 함께 둔다. Codex와 Claude가 같은 지침을 읽게 하기 위함이며, `CLAUDE.md`에 내용을 복제하지 않는다.

각 파트의 `AGENTS.md`에는 최소한 다음을 명시한다.

- 그 파트의 역할과 읽어서는 안 되는 경로
- 해당 파트에 적용되는 GATE 봉인 항목
- 위반 상황에서의 행동 (작업 중단 후 사용자 보고)

## ISO-005 Isolation Test [MUST]

```bash
python3 -m unittest tests.test_isolation
```

`tests/test_isolation.py`는 AST 분석으로 ISO-002·ISO-003 위반과 ISO-001·ISO-004의 구조·지침 파일 존재를 검사한다. 표준 라이브러리만 사용하여 의존성 설치 없이 실행할 수 있어야 한다. `src/` 변경이 포함된 모든 PR에서 실행하고 결과를 기록한다.

**`.gitignore`를 격리 수단으로 사용하지 않는다.** 저장소 반영 여부만 정할 뿐 런타임 접근을 막지 못하고 위반해도 실패하지 않는다. 민감 산출물의 삭제도 금지한다 — NFR-001 재현성과 UP-005 사후 진단이 깨진다.

## ISO-006 Seal Record [SHOULD]

결과 리포트와 `data/data_version.yaml`에 실행 시점의 `simulator_commit`을 기록한다. GATE 1 봉인 시점의 값과 다르면 FREEZE-003에 따라 Baseline부터 전 전략을 재실행한다.

---

# 34. CLI Contract

## CLI-TRAIN

```bash
python src/main.py --mode train
```

순서:

1. Processed Dataset load
2. 30+ Feature load
3. Tree Model 2+ train/tune
4. 5-Fold CV
5. DL train
6. Ensemble experiment
7. Same Test Set evaluation
8. Threshold analysis
9. SHAP
10. Model/artifact save
11. Report update

AUC < 0.78인 경우 결과를 숨기지 않고 Requirement Failure로 명시한다.

## CLI-UPLIFT

```bash
python src/main.py --mode uplift
```

1. T/C data load
2. Uplift Model 2+
3. CATE
4. Qini/Uplift Evaluation
5. Four Quadrants
6. CSV/Report save

## CLI-OPTIMIZE

```bash
python src/main.py --mode optimize --budget 50000000
```

1. Segment/Uplift/CLV/Cost load
2. Optimization
3. Constraint validation
4. 50/100/200% What-if
5. Expected ROI
6. Result save

---

# 35. Acceptance Test Matrix

## AT-SIM-01 Main Simulation

```text
customer_count >= 20,000
simulation_period >= 12 months
treatment_count >= 10,000
control_count >= 10,000
15% <= churn_rate <= 25%
event_type_count >= 8
persona_count >= 6
```

## AT-SIM-02 Reproducibility

동일 Seed/Config 2회 실행 시 핵심 결과가 재현된다.

## AT-ANA-01

M1/M3/M6/M12 Cohort Retention 모두 존재.

## AT-ANA-02

Churn Customer Last-30-day Top 5 Pattern 존재.

## AT-FE-01

Feature Dictionary >=30.

## AT-FE-02

RFM / Change>=5 / Purchase Anomaly / Session>=3 / Sequence>=2 / Temporal / Journey 모두 존재.

## AT-ML-01

Tree Model >=2, 5-Fold CV, Test AUC >=0.78.

## AT-ML-02

`results/shap_summary.png` 존재.

## AT-DL-01

PyTorch LSTM/Transformer Model과 Training Log 존재.

## AT-DL-02

ML/DL/Ensemble 동일 Test Set 비교.

## AT-UP-01

Uplift Model >=2 + Customer CATE + 4 Quadrants.

## AT-CLV-01

12M CLV + Top20% Flag + Validation.

## AT-SEG-01

6+ Segment + Priority Score.

## AT-OPT-01

Budget Constraint 초과 없음.

## AT-OPT-02

50/100/200% Scenario 존재.

## AT-AB-01

Power Analysis, p-value, 95% CI 존재.

## AT-DB-01

`localhost:8501`에서 필수 Section 조회 가능.

## AT-MON-01

`monitoring_report.json`에 PSI/KS와 threshold exceed 기록 존재.

## AT-DOCKER-01

Fresh Clone에서 `docker-compose up` 성공.

## AT-ML-03 Selection Basis [v3.0]

`churn_eval` 의 선택 점수 최댓값 후보 = `best_proposed`, CLI 요약에 선택 기준 · 선택 점수 표시.

## AT-ANA-03 EDA [v3.0]

`results/eda/` 에 전체 이탈률 · 등급별 이탈률 · 구매 간격 분포가 생성된다. hidden · ground truth 경로를 읽지 않는다. 시뮬 팀 내부 EDA(Persona 별 생성 결과) 파일이 `results/eda/` 에 없다.

## AT-STR-01 Hybrid Strategy [v3.0]

S6 대상 = S1 대상, S6 계획 비용 ≤ C_rule. GATE 3 전: S6 분기 실측 결과가 `strategy_comparison` 에 S1~S5 와 같은 측정 기준으로 있다. 실측 전 표 · 화면의 S6 값에는 "What-if 기대값" 표시가 있다.

## AT-AGT-01 Agent [v3.0]

API 키가 없을 때 "미설정"이 표시되고, 키가 있을 때 고객 조회 질문에 근거 수치와 출처 파일이 함께 나온다. 쓰기 도구가 없다. 답변의 수치가 도구 반환값과 일치한다(AGT-003). API 호출 실패와 결과 파일 없음에서 각각 사유가 표시되고 수치를 지어내지 않는다(AGT-005).

---

# 36. Assignment Traceability Matrix

| 과제 요구사항 | SRS ID |
|---|---|
| 6+ Persona | SIM-001 |
| 20K+ / 12M+ | SIM-003 |
| Small 5K / 6M | SIM-003 |
| T/C 10K+ each | SIM-004 |
| Churn 15~25% | SIM-005 |
| 8+ Event | SIM-006 |
| Behavior Change | SIM-007 |
| Positive/Neutral/Negative | SIM-008 |
| Configurable Churn | SIM-009 |
| M1/M3/M6/M12 Cohort | ANA-001 |
| Last 30d Top5 | ANA-004 |
| Journey Funnel | ANA-006 |
| 30+ Feature | FE-001 |
| RFM | FE-002 |
| Change >=5 | FE-003 |
| Purchase Anomaly | FE-004 |
| Session >=3 | FE-005 |
| Sequence >=2 | FE-006 |
| Temporal | FE-007 |
| Journey | FE-008 |
| Missing/Outlier | FE-009~010 |
| Feature Store | FS-001 |
| Tree Model >=2 | ML-001 |
| Imbalance | ML-002 |
| 5-Fold CV | ML-003 |
| AUC >=0.78 | ML-004 |
| Tuning | ML-005 |
| Threshold | ML-006 |
| SHAP | ML-007 |
| PyTorch LSTM/Transformer | DL-001 |
| Padding/Embedding | DL-003 |
| Early Stopping | DL-004 |
| Same Test | DL-005 |
| Ensemble | DL-006 |
| Uplift >=2 | UP-002 |
| CATE | UP-003 |
| 4 Quadrants | UP-004 |
| Qini/Uplift | UP-005 |
| Persuadables Analysis | UP-006 |
| 12M CLV | CLV-002 |
| Top20% | CLV-003 |
| CLV Validation | CLV-004 |
| 6+ Segments | SEG-002 |
| Priority Score | SEG-004 |
| Retention Strategy | RET-001~003 |
| Objective Function | OPT-001 |
| Budget Constraint | OPT-002 |
| Greedy/LP | OPT-003 |
| 50/100/200 | OPT-005 |
| Power Analysis | AB-002 |
| Chi-square/Z-test | AB-003 |
| 95% CI | AB-004 |
| p-value | AB-005 |
| Dashboard | DB-001~011 |
| PSI/KS | MON-001 |
| Performance Tracking | MON-002 |
| Alert | MON-003 |
| Monitoring JSON | MON-004 |
| Docker Compose | SYS-001 |
| CPU | SYS-002 |

---

# 37. Submission Requirements

## SUB-001 Public Repository [MUST]

제출 시 Public 상태.

## SUB-002 Main Branch [MUST]

최종 코드는 `main`에 존재.

## SUB-003 Submission Unit [MUST]

GitHub Repository URL만 제출.

## SUB-004 Bootstrap [MUST]

```bash
docker-compose up
```

---

# 38. Bonus Scope [OPTIONAL]

필수 완료 이후만 진행한다.

1. Kafka / Redis Streams 기반 Real-time Churn
2. Cox PH / Survival Random Forest
3. Personalized Recommendation
4. MLflow Experiment Tracking / Registry / Serving

---

# 39. Open Decisions Before Freeze

## Commerce

- [TBD] Brand Name
- [TBD] Product Price Distribution
- [TBD] Category Ratio
- [TBD] AOV Distribution
- [TBD] Unit Cost Ratio
- [TBD] Shipping Fee
- [TBD] Coupon Conditions

## Customer

- [TBD] Persona Ratio
- [TBD] Purchase Cycle Distribution
- [TBD] Visit Frequency Distribution
- [TBD] AOV by Persona

## Churn

- [TBD] no-purchase threshold
- [TBD] no-login threshold
- [TBD] Observation Window
- [TBD] Prediction Horizon

## Treatment

- [TBD] Main Binary Uplift Treatment
- [TBD] Coupon Amount
- [TBD] Exposure Frequency
- [TBD] Marketing Fatigue Threshold

## ML/DL

- [TBD] Tree Models 2종
- [TBD] Imbalance Method
- [TBD] Tuning Method
- [v3.0 확정] Train/Val/Test — SPLIT-004
- [TBD] DL Architecture
- [TBD] Ensemble Method

## Uplift

- [TBD] Uplift Methods 2종
- [TBD] Uplift Threshold

## CLV

- [TBD] BG/NBD+Gamma-Gamma vs ML
- [TBD] Validation Design

## Optimization

- [TBD] Greedy vs LP
- [TBD] Base Budget
- [TBD] Action Cost

## AI ROI

- [v3.0 확정] AI Development Cost — 제외(시간 비용)
- [v3.0 확정] Operating Cost — 컴퓨팅 0원 가정, 서버 비용은 민감도(ROI-007)
- [v3.0 확정] Monitoring Cost — 0원 가정
- [v3.0 확정] Amortization Period — 해당 없음(개발비 제외)

## Infrastructure

- [TBD] Streamlit/Dash/Gradio
- [TBD] File Feature Store/Redis

---

# 40. Gate Criteria

## GATE 0 — Assignment Requirement Freeze

과제 PDF 요구사항 Lock.

## GATE 1 — Environment Freeze

다음 확정:

```text
Commerce
Persona
Hidden Trait
Behavior Rule
Treatment Rule
Churn Rule
Economic Rule
Event Schema
Customer Seed
```

Output:

```text
EXPERIMENT_ENVIRONMENT_v1
```

## GATE 2 — Baseline Freeze

```text
S0 No Action
S1 Rule Based
```

결과 저장 후 Baseline Rule Lock.

## GATE 3 — AI Development Loop

변경 가능:

- Feature
- Model
- Hyperparameter
- Threshold
- Uplift
- CLV
- Priority
- Treatment Policy
- Budget Policy

Environment 변경 금지.

v3.0 — GATE 3 동결 조건에 추가:

- 모델 선택 기준 DR 고정(ML-011)
- 혼합 전략 S6 형태 고정과 **분기 실측 완료**(STR-004 · AT-STR-01) — 실측 전 S6 은 What-if 기대값으로만 표시
- Final Holdout(GATE 4)에 쓸 모델 · 정책 · seed 고정. 과제 Test(SPLIT-004 · ML-004) 1회 평가는 동결 **뒤**에 한다
- GATE 4 결과를 본 뒤에는 위 항목을 바꾸지 않는다

## GATE 4 — Final Holdout

Development에서 확정된 최종 Strategy만 별도 Seed에서 평가한다.

---

# 41. Definition of Done

## Simulator

- [ ] 6+ Persona
- [ ] 20,000+ Customers
- [ ] 12+ Months
- [ ] Small Mode
- [ ] 8+ Event
- [ ] Treatment 10,000+
- [ ] Control 10,000+
- [ ] Churn 15~25%
- [ ] Behavior Change
- [ ] Positive/Neutral/Negative Treatment Response
- [ ] Configurable Churn
- [ ] Seed Reproduction

## Analytics / Feature

- [ ] M1/M3/M6/M12 Cohort
- [ ] Last 30d Top5 Pattern
- [ ] Journey Funnel
- [ ] 30+ Feature
- [ ] RFM
- [ ] 5+ Change
- [ ] Purchase Anomaly
- [ ] 3+ Session Quality
- [ ] 2+ Sequence
- [ ] Temporal
- [ ] Journey
- [ ] Missing/Outlier
- [ ] Feature Store

## ML/DL

- [ ] 2+ Tree Model
- [ ] Imbalance Handling
- [ ] 5-Fold CV
- [ ] AUC >=0.78
- [ ] Tuning
- [ ] Threshold Analysis
- [ ] SHAP Global/Local
- [ ] PyTorch LSTM/Transformer
- [ ] Padding/Embedding
- [ ] Early Stopping
- [ ] Same Test Set
- [ ] Ensemble

## Uplift / CLV / Segment

- [ ] 2+ Uplift
- [ ] CATE
- [ ] 4 Quadrants
- [ ] Qini/Uplift
- [ ] Persuadables Analysis
- [ ] 12M CLV
- [ ] Top 20%
- [ ] Validation
- [ ] 6+ Segment
- [ ] Priority Score

## Strategy / Experiment

- [ ] Retention Strategy Document
- [ ] Objective Function
- [ ] Budget Constraint
- [ ] Greedy/LP
- [ ] 50/100/200% What-if
- [ ] Power Analysis
- [ ] Power >=0.8 Target
- [ ] Chi-square/Z-test
- [ ] p-value
- [ ] 95% CI

## Dashboard / Monitoring / Infrastructure

- [ ] Churn View
- [ ] Cohort View
- [ ] Uplift View
- [ ] CLV View
- [ ] 6+ Segment
- [ ] Priority List
- [ ] Budget/ROI
- [ ] A/B View
- [ ] Manual Refresh
- [ ] PSI/KS
- [ ] Performance Tracking
- [ ] Alert
- [ ] Monitoring JSON
- [ ] Docker Compose
- [ ] CPU
- [ ] Public GitHub
- [ ] main Branch
- [ ] Config Separation
- [ ] Module Separation
- [ ] Docstring
- [ ] README Architecture

## Experiment Integrity

- [ ] Hidden Trait Leakage 없음
- [ ] Future Leakage 없음
- [ ] Environment Freeze
- [ ] Baseline Freeze
- [ ] Final Holdout

## v3.0 추가

- [ ] ML-009 ~ ML-011 · DB-015
- [ ] SPLIT-004 표 · SPLIT-005 반복 검증
- [ ] ANA-007 · ANA-008 · DOC-010
- [ ] DOC-007 · DOC-008 · DOC-009
- [ ] OPT-007 · ROI-007 · ROI-008
- [ ] STR-004 결과 · DB-016
- [ ] AGT-001 ~ AGT-006

---

# 42. 최종 구현 원칙

본 시스템이 증명해야 하는 최종 흐름은 다음과 같다.

```text
Behavior Data
→ Churn Prediction
→ Uplift
→ CLV
→ Priority
→ Budget Allocation
→ Controlled Experiment
→ Incremental Profit
→ AI ROI
```

핵심 메시지:

> 높은 이탈 확률을 예측하는 것만으로는 충분하지 않다. 실제로 Marketing Intervention에 의해 행동이 바뀔 고객을 식별하고, 고객의 미래가치와 개입 비용까지 함께 고려해야 제한된 예산으로 더 높은 Retention과 경제적 가치를 만들 수 있다.

실험 원칙:

> 고객을 좋은 결과가 나오도록 수정하지 않는다. 고정된 고객에게 AI 시스템이 더 잘 대응하도록 개선한다.

