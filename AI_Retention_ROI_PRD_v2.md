# Product Requirements Document
## AI 기반 고객 이탈 예측 및 리텐션 ROI 최적화 시스템

**Document Version:** v2.3  
**Status:** Integrated PRD / Implementation Baseline  
**Project Domain:** E-Commerce / CRM / Customer Retention / AI Decision Optimization  
**Reference Service:** 반복구매형 온라인 장보기 커머스  
**Benchmark:** 마켓컬리형 반복구매 비즈니스 구조  
**Primary Business Goal:** Retention 및 Incremental Profit 개선, AI ROI 검증  
**Submission Unit:** Public GitHub Repository  
**Execution Requirement:** `docker-compose up`

---

## Requirement Label

- **[ASSIGNMENT-MUST]** 과제 원문에서 반드시 충족해야 하는 요구사항
- **[PROJECT-DECISION]** 이번 프로젝트에서 추가로 확정한 제품/실험 설계
- **[OPTIONAL]** 과제 보너스 또는 시간 여유 시 확장 기능
- **[TBD]** 구현 전에 확정해야 하지만 현재 임의 확정하지 않는 값

---

## Revision

- **v2.3 (2026-09-10)** [PROJECT-DECISION]
  - §69 Dashboard Technology 의 [TBD] 를 **Next.js + TypeScript** 로 확정
  - 대시보드 데이터 전달 경로를 결과 파일 읽기로 확정 (§69.1)
  - 커머스 실측 이벤트를 시뮬레이터와 동일 경로로 수집한다는 전제 명시 (§10.1)
- **v2.2 (2026-09-10)** [PROJECT-DECISION]
  - Simulator / Decision 파트 코드 격리 아키텍처 확정 (§21.1)
  - 격리 강제 수단 3층(디렉터리 지침 · import 검사 · 봉인 커밋 기록) 정의 (§21.1, §80 Risk 1)
- **v2.1 (2026-09-10)** [PROJECT-DECISION]
  - 구축 순서를 `서비스 → 측정 계층 → 시뮬레이터 → Rule-based → AI`로 확정 (§10, §86, §87)
  - 시뮬레이션 기간·고객 수를 고정값이 아닌 실행 파라미터로 정의 (§24)
  - 시뮬레이터 시간 제어 API와 Backend-only 실행 원칙 추가 (§25)
  - GATE 1 Freeze 항목에 `EVENT SCHEMA v1`, `KPI DEFINITION v1` 추가 (§22)
- **v2.0** Integrated PRD / Implementation Baseline

---

# 1. Product Overview

## 1.1 Product Definition

본 프로젝트는 **신선식품·간편식·유제품·음료·생활용품 등을 판매하는 가상의 반복구매형 온라인 장보기 서비스**를 기준 환경으로 구축하고, 그 안에서 20,000명 이상의 가상 고객 행동을 장기간 시뮬레이션한 뒤 AI 기반 리텐션 의사결정 전략의 실제 비즈니스 효과를 평가하는 End-to-End 시스템이다.

제품은 단순한 Churn Prediction Model이 아니다.

전체 흐름은 다음과 같다.

```text
Virtual Grocery Commerce
        ↓
Customer Persona / Behavior Definition
        ↓
SERVICE + CUSTOMER + BEHAVIOR FREEZE
        ↓
Customer Behavior Simulator
        ↓
Event Log / Cohort / Feature Store
        ↓
ML/DL Churn Prediction
        ↓
Uplift Modeling
        ↓
CLV
        ↓
Customer Priority / Segmentation
        ↓
Retention Strategy
        ↓
Budget Optimization
        ↓
A/B Test
        ↓
Retention / Profit / ROI Evaluation
        ↓
AI Strategy Improvement
        ↓
Same Simulator Re-test
```

---

# 2. Product Vision

> **누가 떠날지를 예측하는 것을 넘어, 누구에게 마케팅했을 때 행동이 실제로 변하고, 어떤 고객을 유지하는 것이 경제적으로 가치 있으며, 제한된 예산을 어디에 배분해야 ROI가 최대화되는지 결정할 수 있는 AI 기반 Customer Retention Decision System을 구축한다.**

---

# 3. Core Product Question

본 프로젝트의 최상위 질문은 다음과 같다.

> **고정된 서비스와 동일한 고객 환경에서 AI 기반 의사결정 시스템을 적용했을 때 기존 Rule-based Marketing보다 고객 Retention과 ROI를 얼마나 개선할 수 있는가?**

하위 질문은 다음과 같다.

### Q1. Churn
누가 향후 이탈할 가능성이 높은가?

### Q2. Uplift
그 고객에게 Marketing Treatment를 제공했을 때 행동이 실제로 변하는가?

### Q3. CLV
그 고객을 유지하는 것이 경제적으로 가치 있는가?

### Q4. Treatment
무료배송, 쿠폰, 복귀 할인, 리마인드 중 어떤 개입이 적합한가?

### Q5. Budget
제한된 Campaign Budget을 어떤 고객에게 배분해야 하는가?

### Q6. Incrementality
AI Targeting은 기존 Rule-based Marketing보다 실제 순증 효과를 만드는가?

### Q7. AI ROI
AI를 구축·운영하는 비용까지 포함했을 때 경제적 가치가 남는가?

### Q8. Generalization
개발 과정에서 사용하지 않은 별도 Customer Seed에서도 효과가 유지되는가?

---

# 4. Problem Definition

CRM 팀이 Churn Risk가 높은 고객을 정확하게 찾아내더라도 그 자체로 비즈니스 성과가 보장되지는 않는다.

다음과 같은 상황이 발생할 수 있다.

- 쿠폰이 없어도 구매할 고객에게 할인 제공
- 쿠폰을 제공해도 행동이 변하지 않는 고객에게 비용 지출
- CLV가 낮은 고객에게 과도한 Retention Cost 사용
- 마케팅 노출로 인해 오히려 고객 반응 악화
- Churn Risk만 기준으로 Targeting하여 제한된 예산 낭비
- 높은 AUC를 달성했지만 실제 Incremental Profit은 거의 없음

따라서 문제를 다음과 같이 재정의한다.

> **Churn Prediction Problem이 아니라 Customer Intervention Optimization Problem으로 접근한다.**

즉:

```text
Prediction
→ Incremental Effect
→ Customer Value
→ Decision
→ Experiment
→ Business Value
```

의 연결이 핵심이다.

---

# 5. Why Repeated-Purchase Grocery Commerce

## 5.1 [PROJECT-DECISION] Benchmark

서비스는 **마켓컬리형 반복구매 온라인 장보기 비즈니스 구조**를 벤치마크한다.

단, 실제 마켓컬리를 복제하지 않는다.

구현하지 않는 것:

- 실제 브랜드
- 실제 상품
- 실제 UI 디자인
- 실제 물류
- 새벽배송
- 실제 판매자/입점사 구조
- 실제 운영 정책

벤치마크하는 것은 다음 특성뿐이다.

- 짧은 구매 주기
- 높은 반복구매 가능성
- 식품·생필품 중심 소비
- 배송비 민감도
- 가격/쿠폰 민감도
- 재구매 및 휴면 패턴
- CRM Intervention이 자연스러운 구조

## 5.2 반복 구매 적합성

식품·생활용품은 구매 주기가 짧고 재구매가 반복적으로 발생하기 때문에 다음을 관찰하기 적합하다.

- Retention
- Repurchase
- Purchase Cycle
- Purchase Interval Change
- Dormancy
- Churn
- CLV

## 5.3 Treatment 설계 적합성

온라인 장보기 서비스에서는 다음 Marketing Intervention이 자연스럽다.

- 무료배송
- 정액 할인
- 할인율 Coupon
- Minimum Order Coupon
- Win-back Coupon
- Repurchase Reminder
- Push Notification

따라서 Control/Treatment와 Uplift Modeling을 구현하기 용이하다.

---

# 6. Product Goals

## 6.1 Primary Goal

**[PROJECT-DECISION]**

Rule-based Marketing 대비 AI Targeting Strategy의:

- Retention
- Repurchase
- Incremental Profit
- ROI
- AI ROI

개선 여부를 동일 Customer Environment에서 검증한다.

## 6.2 Assignment Success Goal

**[ASSIGNMENT-MUST]**

다음 End-to-End 기능을 구현한다.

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

# 7. Non-Goals

본 프로젝트의 목표가 아닌 것은 다음과 같다.

### Commerce Production System

- 실제 결제
- 실제 배송
- WMS
- OMS 고도화
- 실제 재고
- 실제 주문 취소/반품
- 실제 CS 운영
- 판매자 정산

### Commerce Optimization

- Recommendation System 고도화
- Search Ranking
- Dynamic Pricing
- Delivery Route Optimization
- UI/UX A/B Testing

### Real-world ROI Claim

Simulator에서 나온 절대적인 ROI 값을 실제 기업의 ROI로 일반화하지 않는다.

본 프로젝트의 핵심은 **동일한 통제 환경 안에서 Strategy 간 상대적인 성과 차이를 검증하는 것**이다.

---

# 8. Requirement Priority

요구사항 간 충돌 시 다음 우선순위를 적용한다.

```text
1. Assignment Original PDF
        ↓
2. Latest Project Decisions
        ↓
3. Existing Project Workflow
        ↓
4. Proposed Implementation Detail
```

과제 원문의 필수 조건과 충돌하는 이전 수치는 폐기한다.

예:

```text
기존 10,000 Customers
→ 폐기

Assignment Requirement
→ 20,000+ Customers
```

```text
기존 180 Days
→ 폐기

Assignment Requirement
→ 12+ Months
```

---

# 9. Primary Users & Stakeholders

## 9.1 CRM / Retention Manager

주요 질문:

- 어떤 고객에게 Campaign을 해야 하는가?
- 누구에게 Coupon을 주지 않아도 되는가?
- 어느 Segment에 예산을 써야 하는가?
- AI 전략이 Rule-based 전략보다 실제로 효과적인가?

주요 기능:

- Customer Overview
- Churn Risk
- Retention Target List
- Recommended Action
- Budget Simulation
- ROI

## 9.2 Data Analyst

주요 질문:

- 어떤 Cohort에서 이탈이 빠른가?
- 구매주기가 어떻게 변하고 있는가?
- Churn 직전 행동은 무엇인가?
- Campaign 결과가 통계적으로 유의한가?

주요 기능:

- EDA
- Cohort
- Funnel
- RFM
- Behavior Change
- A/B Test Analysis

## 9.3 Data Scientist / ML Engineer

주요 질문:

- 어떤 Feature가 Churn에 영향을 주는가?
- ML과 DL 중 어떤 모델이 좋은가?
- 어떤 Uplift Model이 CATE를 잘 추정하는가?
- Threshold를 변경하면 Business Outcome이 어떻게 달라지는가?

주요 기능:

- Model Comparison
- SHAP
- Uplift Evaluation
- Model Monitoring
- Feature Store

## 9.4 Project Reviewer / Evaluator

검증 내용:

- 과제 요구사항 충족 여부
- 전체 실행 가능 여부
- 재현성
- Data Leakage 여부
- Experiment Design 타당성
- ROI 계산 논리
- 코드 품질

---

# 10. Overall System Architecture

3대 산출물(①②③) 구조는 유지한다. 단 **구축 순서**는 v2.1에서 다음과 같이 확정한다.

## [PROJECT-DECISION] 구축 순서

```text
① Virtual Grocery Commerce
        ↓
③-A Measurement Layer           ← 시뮬레이터보다 먼저 확정
        ↓
② Customer Simulator & Tester   ← 측정 계층에 직접 기록 (UI 우회)
        ↓
③-B Decision Layer              ← Rule-based Baseline → AI
        ↓
② Simulator advance() → Re-test → Measure → Improve  (기간별 반복)
```

③ AI Decision & ROI System을 두 계층으로 나눈다.

- **③-A Measurement Layer (측정 계층)** — Event Schema, 식별자 규칙, KPI·지표 정의, Economic Rule, Event Sink(저장소). GA에 해당하는 계층이다. **실제 서비스 UI와 시뮬레이터가 동일한 스키마로 이 계층에 기록한다.**
- **③-B Decision Layer (의사결정 계층)** — Feature, Rule-based Baseline, Churn/Uplift/CLV, Segmentation, Optimization, A/B, Dashboard.

측정 계층을 시뮬레이터보다 먼저 확정하는 이유:

1. 무엇을 측정하고 어떤 통계를 잡을지가 먼저 정해져야, 시뮬레이터가 **측정되지 않는 행동을 구현하느라 낭비하지 않고, 측정에 필요한 신호를 빠뜨리지 않는다.**
2. 측정 계층이 서비스와 시뮬레이터 사이의 **계약**이 되므로, AI_ROI가 실제 서비스와 동일한 구조·환경으로 인식된다.
3. 시뮬레이터가 UI를 타지 않고 Backend에서 측정 계층에 직접 기록하므로, 20,000명 × 1개월치 데이터를 실시간이 아니라 **수 초~수 분 안에** 생성해 AI ROI 결과를 빠르게 확인할 수 있다.

### 커머스 실측 이벤트도 같은 경로로 들어온다

측정 계층의 Sink 는 시뮬레이터만을 위한 것이 아니다. **`Ecommerce_Service` 의 실제 사용자 동작도 같은 스키마로 이 Sink 에 기록**되어 동일한 지표 계산을 거친다. 두 저장소는 런타임 의존이 없고 공유하는 것은 스키마뿐이다.

따라서 측정 계층은 커머스가 아직 제공하지 않는 필드(카테고리·원가 등)를 **누락으로 처리하되 조용히 0 으로 채우지 않는다.** 결손을 명시적으로 기록하고, 그 필드에 의존하는 지표는 계산 불가로 표시한다.

### 주의 — 측정 계층은 "무엇을 기록할지"를 정한다. "고객이 무엇을 하지 않을지"까지 정하지 않는다.

시뮬레이터를 측정 항목에 맞춰 설계하더라도 **예측에 기여하지 않는 행동(잡음)은 유지**해야 한다. 측정 항목과 예측 신호가 1:1로 맞물리면 Churn 문제가 비현실적으로 쉬워진다 (§80 Risk 2). "쓸데없는 행동을 하지 않게"는 **측정되지 않는 행동을 구현하지 않는다**는 뜻이지, 고객을 예측 가능하게 만든다는 뜻이 아니다.

```text
┌────────────────────────────────────┐
│ ① Virtual Grocery Commerce        │
│                                    │
│ Product / Price / Funnel          │
│ Search / Cart / Purchase          │
│ Coupon / Free Shipping            │
└────────────────┬───────────────────┘
                 ↓
┌────────────────────────────────────┐
│ ③-A Measurement Layer             │
│                                    │
│ Event Schema / ID Rule            │
│ KPI Definition / Economic Rule    │
│ Event Sink                        │  ← 실제 서비스 UI도 동일 스키마로 기록
└────────────────┬───────────────────┘
                 ↓
┌────────────────────────────────────┐
│ Customer Persona & Behavior       │
│ Hidden Trait / Purchase Cycle     │
└────────────────┬───────────────────┘
                 │
   SERVICE & MEASUREMENT & CUSTOMER FREEZE (GATE 1)
                 │
                 ↓
┌────────────────────────────────────┐
│ ② Customer Simulator & Tester    │
│                                    │
│ Customer Generator                │
│ Time Control (advance N days)     │
│ Marketing Response                │
│ Treatment / Control               │
│ Experiment Execution              │
└────────────────┬───────────────────┘
                 │
     Events → ③-A Sink (Backend 직접 기록)
                 ↓
┌────────────────────────────────────┐
│ Feature / Dataset Pipeline        │
│ RFM / Change / Sequence           │
└────────────────┬───────────────────┘
                 ↓
┌────────────────────────────────────┐
│ ③-B Decision Layer               │
│                                    │
│ Rule-based Baseline (GATE 2)      │
│ Churn ML/DL                       │
│ Uplift                            │
│ CLV                               │
│ Segmentation                      │
│ Budget Optimization               │
│ A/B / Monitoring / ROI            │
└────────────────┬───────────────────┘
                 │
           New AI Strategy
                 ↓
       ② Simulator advance() → Re-test
                 ↓
       Measure → Improve (기간별 반복)
```

---

# 11. Relationship Between 3 Product Deliverables and Assignment Outputs

| Project Architecture | Assignment Deliverable |
|---|---|
| ① Virtual Grocery Commerce | Simulator Context / Event Definition |
| ② Customer Simulator & Tester | Customer Behavior Data / T-C / A-B Test |
| ③-A Measurement Layer | Event Definition / KPI / Economic Rule (시뮬레이터보다 먼저) |
| ③-B Decision Layer | Rule-based / Churn / Uplift / Optimize / Dashboard |

과제 제출 관점의 핵심 실행 기능은 다음 네 가지다.

```bash
python src/main.py --mode train
```

```bash
python src/main.py --mode uplift
```

```bash
python src/main.py --mode optimize --budget 50000000
```

Dashboard:

```text
http://localhost:8501
```

---

# 12. Deliverable ① — Virtual Grocery Commerce

## 12.1 Objective

**[PROJECT-DECISION]**

Simulator와 AI Experiment가 해석 가능한 서비스 Context를 제공한다.

Commerce UI 자체의 완성도가 목적이 아니다.

## 12.2 Product Categories

초기 Category:

- 신선식품
- 간편식
- 유제품
- 음료
- 생활용품

UI 상품:

**약 30~50개**

Simulator 내부 Product Pool:

**[TBD]**

---

# 13. Commerce User Journey

기본 UI Journey:

```text
Home
 ↓
Product List
 ↓
Search
 ↓
Product Detail
 ↓
Add To Cart
 ↓
Cart
 ↓
Checkout
 ↓
Purchase Complete
 ↓
Purchase History
 ↓
Return / Repurchase
```

---

# 14. Commerce Funnel

## 14.1 Commerce Funnel

```text
Visit
→ Product View
→ Add To Cart
→ Checkout Start
→ Purchase
→ Return Visit
→ Repurchase
```

## 14.2 Customer Lifecycle Funnel

```text
Signup
→ First Purchase
→ Repurchase
→ Loyal
→ At Risk
→ Churn
```

---

# 15. Marketing Treatment Space

## T0 — No Treatment

Control.

```text
No Coupon
No Push
No Free Shipping
```

## T1 — Free Shipping

예:

- 배송비 면제
- 특정 구매금액 미만 고객 무료배송

정확한 배송비:

**[TBD]**

## T2 — Fixed Amount Coupon

초기 예시:

```text
30,000원 이상 주문
→ 3,000원 할인
```

정확한 조건:

**[TBD]**

## T3 — Strong Win-back Coupon

초기 예시:

```text
50,000원 이상 주문
→ 7,000원 할인
```

정확한 조건:

**[TBD]**

## T4 — Repurchase Reminder

- 최근 구매 상품 재구매 알림
- 평균 구매주기 기반 Push

## 15.1 Uplift MVP Treatment Policy

**[PROJECT-DECISION]**

과제 필수 Uplift Modeling은 먼저 Binary Treatment로 구현한다.

예:

```text
Control
T0 No Treatment

Treatment
T3 Win-back Coupon
```

Multi-treatment Uplift는 이후 확장 기능으로 둔다.

---

# 16. Customer Modeling Architecture

고객을 세 가지 Layer로 구분한다.

```text
Layer 1
Simulator Persona
       ↓
Layer 2
Hidden Behavioral Traits
       ↓
Layer 3
AI-derived Business Segment
```

---

# 17. Simulator Persona

## [ASSIGNMENT-MUST]

`config/simulator_config.yaml`에 최소 다음 6개 Persona를 정의한다.

### P1. VIP 충성고객

- 높은 구매빈도
- 높은 AOV
- 높은 Loyalty
- 낮은 Churn Propensity

### P2. 일반 충성고객

- 안정적 반복구매
- 중간 AOV
- 정상 구매주기

### P3. 가격민감형

- Coupon Response 높음
- 정상가 Conversion 낮음
- Promotion Dependency 존재

### P4. 탐색형

- Search/Page View 많음
- 구매 전 탐색시간 길음
- Cart Abandonment 가능성 높음

### P5. 이탈진행형

- 방문 빈도 감소
- 구매 간격 증가
- Session Duration 감소

### P6. 신규가입자

- History 부족
- First Purchase 여부가 중요
- Onboarding 영향을 크게 받음

---

# 18. Hidden Behavioral Traits

## [PROJECT-DECISION]

각 Persona 내부에서도 고객별 차이를 만든다.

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

---

# 19. Shipping-sensitive / Promotion-fatigued Customers

사용자가 기존에 정의했던 다음 고객 유형은 별도 Mandatory Persona로 추가하지 않고 Hidden Trait을 통해 표현한다.

### Shipping-sensitive

```text
shipping_fee_sensitivity = high
```

### Promotion-fatigued

```text
marketing_fatigue = high
```

---

# 20. AI-derived Business Segmentation

Simulator Persona와 AI 결과 Segment는 분리한다.

초기 Business Segment:

### S1. High-value Persuadables

- CLV High
- Uplift Positive
- Churn Risk High

→ 최우선 Retention

### S2. High-value Sure Things

- CLV High
- Uplift Near Zero
- Churn Low

→ 과도한 Discount 지양

### S3. High-value Lost Causes

- CLV High
- Churn High
- Uplift Low

→ Deep Analysis

### S4. Low-value Persuadables

- CLV Low
- Uplift Positive

→ 저비용 Intervention

### S5. Low-value Lost Causes

- CLV Low
- Uplift Low

→ No Action

### S6. New Customers

→ Onboarding Strategy

---

# 21. Observable vs Hidden Data

Simulator만 알고 있는:

```text
price_sensitivity
shipping_fee_sensitivity
marketing_responsiveness
churn_propensity
marketing_fatigue
```

등을 AI Feature로 직접 제공하지 않는다.

AI는 다음 Observable Data만 사용한다.

```text
last_visit_date
last_purchase_date
visit_count
purchase_count
purchase_interval
average_order_value
cumulative_revenue
cart_abandonment_count
coupon_exposure_count
coupon_usage_count
campaign_response_count
session_duration
page_views
search_count
cs_contact_count
review_count
```

## 21.1 [PROJECT-DECISION] 파트 격리 아키텍처

Observable / Hidden 구분은 **원칙**이고, 이 절은 그 원칙을 **코드 구조로 강제하는 방법**을 정한다.

### 왜 필요한가

`Simulator`는 고객 행동의 정답을 만들어내고, `Decision`은 그 행동 기록만 보고 정답을 맞혀야 한다. 수험생이 답안지를 보면 점수는 높지만 실력은 0이다. 그런데 **가장 위험한 누수는 코드가 파일을 훔쳐보는 것이 아니라, AI 성능이 낮다는 이유로 시뮬레이터를 고치는 것**이다 (§80 Risk 1). 사람도 코딩 에이전트도 이 유혹에 빠지므로, 선의에 기대지 않고 구조로 막는다.

### 파트 구분

```text
src/measurement/     창구   — 이벤트 스키마 · KPI · 경제 규칙 · Event Sink
src/simulator/       출제자 — 고객 생성 · 행동 · 처치 반응
    _internal/              Hidden Trait · τ_i · Potential Outcome
src/decision/        수험생 — Feature · Churn · Uplift · CLV · 전략 · 최적화 · 대시보드
src/diagnostics/     채점자 — Ground-truth 대비 사후 진단 전용
src/orchestration/   지휘자 — 양쪽에 명령만 내린다
```

### import 경계

| 이 모듈이 | import할 수 없는 대상 |
|---|---|
| `src.decision` | `src.simulator`, `src.diagnostics` |
| `src.simulator` | `src.decision`, `src.diagnostics` |
| `src.measurement` | `src.simulator`, `src.decision`, `src.diagnostics` |
| `src.orchestration` | `src.simulator._internal`, `src.diagnostics` |

`measurement`는 아무에게도 의존하지 않는다. 창구가 한쪽 편을 들면 계약이 아니게 된다. `diagnostics`는 **어떤 모듈도 import하지 않으며** 리포트 생성 단계에서 독립 실행한다.

### 데이터 경로 경계

| 경로 | 접근 가능 파트 |
|---|---|
| `data/raw/`, `data/processed/` | 전체 |
| `data/hidden/` | `simulator`, `diagnostics` |
| `data/ground_truth/` | `diagnostics` 전용 |
| `results/` | `decision`, `orchestration` — **`simulator`는 읽지 않는다** |

### 강제 수단 3층

| 층 | 수단 | 역할 |
|---|---|---|
| ① 알린다 | 파트 디렉터리마다 `AGENTS.md` + `CLAUDE.md` | 사람과 코딩 에이전트가 **자기 파트 경계를 알고 시작**한다 |
| ② 막는다 | `tests/test_isolation.py` (AST 기반 import·경로 검사) | 경계를 넘는 코드가 들어오면 **검사가 실패한다** |
| ③ 들키게 한다 | 결과 리포트에 `simulator_commit` 기록 | 봉인 후 시뮬레이터를 고치면 **값이 어긋나 드러난다** |

`.gitignore`는 이 목적에 사용하지 않는다. 저장소 반영 여부를 정할 뿐 **런타임 접근을 막지 못하고, 어겨도 아무 일이 일어나지 않기 때문**이다. 민감 산출물(`data/hidden/`, `data/ground_truth/`)은 생성물이므로 `data/` 전체를 ignore하면 저장소에는 자연히 들어가지 않는다. **삭제도 하지 않는다** — 재현성(NFR-01)과 사후 진단(§46)이 깨진다.

### 협업 시 파트 배정

여러 작업자·에이전트가 나눠 개발할 때 파트를 명시한다. 다만 **파트 배정보다 순서가 더 결정적이다.**

```text
Simulator 파트 완료 → GATE 1 봉인 → 이후 Decision 파트만 작업
                                   → 시뮬레이터 수정이 필요하면 전 전략 재실행
```

봉인 후에는 Simulator 담당자도 자기 코드를 고치지 않는다. 한 사람이 양쪽을 모두 담당하더라도 이 순서를 지키면 결과는 유효하고, 순서를 어기면 파트를 아무리 잘 나눠도 무효다.

### 현실적 기대치

소규모 팀에서 완전한 격리는 불가능하다. 목표는 **누수 0이 아니라 누수가 드러나게 하는 것**이다. 결과 리포트에 `simulator_commit`·`data_version`·`config` 해시를 남기면 사후에 누구든 검증할 수 있다.

---

# 22. Service & Customer Freeze

## GATE 1

**[PROJECT-DECISION]**

다음이 확정된 후 Main Experiment를 시작한다.

```text
SERVICE v1               LOCK
CUSTOMER PERSONA v1      LOCK
HIDDEN TRAIT RULE v1     LOCK
BEHAVIOR RULE v1         LOCK
ECONOMIC RULE v1         LOCK
CHURN DEFINITION v1      LOCK
TREATMENT RESPONSE v1    LOCK
EVENT SCHEMA v1          LOCK
KPI DEFINITION v1        LOCK
```

이후 결과가 좋지 않다는 이유로 다음을 수정하지 않는다.

- Persona Ratio
- Purchase Probability
- Marketing Response
- Churn Propensity
- Price Sensitivity
- Treatment Effect

설계 결함이 있는 경우 Simulator Version을 새로 만들고 기존 실험을 모두 재실행한다.

---

# 23. Deliverable ② — Customer Behavior Simulator & Tester

## 23.1 Objective

고정된 Customer Environment에서 시간 흐름에 따른 고객 행동과 Marketing Response를 생성한다.

---

# 24. Simulator Scale

## [ASSIGNMENT-MUST]

Main Mode:

```text
Customers >= 20,000
Simulation Period >= 12 Months
```

Small Mode:

```text
Customers = 5,000
Simulation Period = 6 Months
```

Treatment / Control:

```text
Treatment >= 10,000
Control   >= 10,000
```

Generated Churn Rate:

```text
15% <= Churn Rate <= 25%
```

## [PROJECT-DECISION] 기간과 규모는 실행 파라미터다

위 MUST 값은 **과제 제출 런의 하한**이다. 시뮬레이터는 임의 기간을 진행할 수 있어야 하며(1개월, 6개월, 12개월, 2~3년), 기간과 고객 수는 `config/simulator_config.yaml`의 실행 프로파일로 관리한다.

고정하는 것은 값이 아니라 **구간 사이의 관계**다.

```text
warmup_days        ≥ 가장 긴 Feature Window (180일)
label_window_days  = 42   (프로파일 간 고정 — 바뀌면 런끼리 비교 불가)
clv_horizon_days   : 검증하려면 런이 T0 이후 그만큼 진행되어야 함
required_run_days  = warmup_days + max(label_window_days, clv_horizon_days) + buffer
```

같은 `customer_seed`로 더 긴 기간을 돌리면 **같은 고객이 더 오래 산 것**이므로, 짧은 런에서 얻은 결론을 긴 런에서 재확인하는 방식이 성립한다. 프로파일 상세는 AI_ROI `docs/data_spec` §2를 따른다.

---

# 25. Time Simulation

기본 Simulation Tick:

```text
1 Day
```

Customer마다 다음을 결정한다.

```text
오늘 방문할까?
        ↓
무엇을 탐색할까?
        ↓
검색할까?
        ↓
장바구니에 담을까?
        ↓
구매할까?
        ↓
쿠폰에 반응할까?
        ↓
리뷰/CS 행동이 발생할까?
        ↓
언제 다시 구매할까?
```

## [PROJECT-DECISION] 시간 제어와 실행 방식

시뮬레이터는 일괄 생성기가 아니라 **상태를 가진 엔진**이다. 의사결정 계층이 캠페인 사이사이에 시간을 진행시킬 수 있어야 기간별 지표 개선 루프가 성립한다.

```text
init(seed, num_customers, profile)
advance(n_days)                 # n일 진행, 이벤트를 측정 계층에 기록
snapshot() / restore(id)        # 상태 저장·복원 (전략 비교 시 동일 시점에서 분기)
apply_treatment(assignments)    # 캠페인 집행
```

원칙:

- **Backend-only** — 서비스 UI를 타지 않고 측정 계층(Event Sink)에 직접 기록한다. 20,000명 × 1개월치는 실시간이 아니라 수 초~수 분 안에 생성된다.
- **분할 불변성** — `advance(30)` 두 번과 `advance(60)` 한 번은 동일한 이벤트를 생성한다. 이 조건이 깨지면 오케스트레이션 결과를 재현할 수 없다.
- **작은 범위의 무작위성** — 난수는 `customer_seed` 기반 스트림으로 고정하고, 잡음 행동은 유지한다 (§10 주의 참조).
- 기존 `python src/data/make_dataset.py`(SRS PIPE-001)는 이 엔진을 `init → advance(required_run_days)`로 한 번 호출하는 래퍼다.

---

# 26. Behavioral Change Simulation

## [ASSIGNMENT-MUST]

시간에 따라 고객 행동이 변해야 한다.

- Visit Frequency 감소
- Purchase Cycle 증가
- Session Duration 감소

장보기 프로젝트에서는 추가로 다음을 표현한다.

```text
purchase_interval ↑
search_to_purchase_conversion ↓
cart_abandonment ↑
coupon_response ↓ or ↑
repurchase_probability ↓
```

---

# 27. Marketing Response Simulation

동일 Treatment에 모든 고객이 동일하게 반응해서는 안 된다.

다음 세 가지 Response를 표현해야 한다.

## Positive

Treatment 때문에 구매/유지.

→ Persuadable

## Neutral

Treatment를 해도 거의 변화 없음.

→ Sure Thing 또는 Lost Cause

## Negative

Treatment 때문에 반응 악화.

→ Sleeping Dog

---

# 28. Churn Definition

## [ASSIGNMENT-MUST]

Churn Rule은 Config에서 변경 가능해야 한다.

예:

```yaml
churn:
  no_purchase_days: TBD
  no_login_days: TBD
```

과제 예시:

- 30일 미구매
- 또는 60일 미접속

## [PROJECT-DECISION]

온라인 장보기 서비스 초기 가설:

```text
At Risk
최근 28일 구매 없음

Churn
최근 42일 이상 구매 없음
```

단, **현재 확정값이 아니다.**

Service Freeze 전에 정상 Purchase Cycle Distribution을 분석한 뒤 확정한다.

---

# 29. Treatment / Control Assignment

## [ASSIGNMENT-MUST]

Treatment와 Control을 각각 10,000명 이상 구성한다.

배정 방식:

- Random Assignment
- 또는 Propensity Score Matching

## [PROJECT-DECISION]

Simulator에서는 기본적으로 **Random Assignment**를 사용한다.

추가로 Balance Check를 수행한다.

확인 항목:

- Persona Distribution
- Historical Purchase Count
- AOV
- Recency
- Baseline Churn Risk

---

# 30. Event Requirements

## 30.1 Raw Behavioral Events

**[ASSIGNMENT-MUST]**

최소 8개 Event를 요구한다.

본 프로젝트에서는 상위 집합으로 다음을 사용한다.

```text
session_start / visit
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

## 30.2 Derived State Events

```text
inactive
at_risk
churn
```

주의:

`churn`과 같은 Target-derived State는 Training Feature에 사용하지 않는다.

---

# 31. Event Schema

기본 Event Schema:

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
```

적용되지 않는 Field는 Nullable로 처리한다.

---

# 32. Product Data

```text
product_id
product_name
category
selling_price
unit_cost
gross_margin
active_status
```

가격 분포:

**[TBD]**

---

# 33. Customer Master Data

```text
customer_id
signup_date
persona
initial_state
customer_seed
treatment_group
```

Hidden Trait Table은 별도로 관리하며 Model Dataset에 직접 Join하지 않는다.

---

# 34. Marketing Data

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

---

# 35. Cohort & Customer Journey Analysis

## [ASSIGNMENT-MUST]

가입월 Cohort 기준으로 다음 Retention Curve를 산출한다.

```text
M1
M3
M6
M12
```

또한:

- Cohort별 Churn Rate 분석
- Retention Curve Visualization
- 결과 파일 `results/` 저장
- Churn Customer 마지막 30일 행동 Sequence Top 5
- Churn 직전 Event Frequency
- Signup → First Purchase → Repurchase → Loyal → Churn Funnel

을 분석한다.

---

# 36. Feature Engineering Requirements

## [ASSIGNMENT-MUST]

`docs/feature_dictionary.md`에 **30개 이상 Feature**를 정의한다.

## 36.1 RFM

```text
recency
frequency
monetary
```

## 36.2 Behavioral Change Features

최소 5개.

```text
visit_count_recent_2w / visit_count_previous_2w
purchase_frequency_change
purchase_interval_change
session_duration_change
cart_conversion_change
coupon_response_change
```

## 36.3 Purchase Cycle Anomaly

```text
days_since_last_purchase
────────────────────────
average_purchase_interval
```

## 36.4 Session Quality Features

최소 3개.

```text
avg_session_duration
page_views_per_session
search_to_purchase_conversion
```

## 36.5 Sequence Features

최소 2개.

```text
recent_event_sequence_embedding
behavior_pattern_cluster_id
```

## 36.6 Temporal Features

```text
weekday_purchase_ratio
weekend_purchase_ratio
morning_activity_ratio
evening_activity_ratio
```

## 36.7 Customer Journey Features

```text
current_journey_stage
days_in_current_stage
days_signup_to_first_purchase
repurchase_count
```

## 36.8 Missing / Outlier

모든 Feature에:

- Missing Value 처리
- Outlier 처리

로직을 적용한다.

---

# 37. Feature Store

## [ASSIGNMENT-MUST]

산출 Feature는 다음 중 하나로 저장한다.

- Redis
- File-based Feature Store

## [PROJECT-DECISION]

CPU 환경과 과제 범위를 고려해 MVP는 **File-based Feature Store**를 우선 고려한다.

최종 선택:

**[TBD]**

---

# 38. Churn Prediction — ML

## [ASSIGNMENT-MUST]

다음 중 최소 2개 Tree Model을 학습하고 비교한다.

- XGBoost
- LightGBM
- CatBoost

추가 요구:

- Class Imbalance Handling
- 5-Fold Cross Validation
- Test AUC-ROC ≥ 0.78
- Hyperparameter Tuning
- Threshold Analysis
- SHAP Global
- SHAP Local
- Top 10 Feature Importance

---

# 39. Class Imbalance

다음 중 최소 하나:

- SMOTE
- `class_weight`
- Focal Loss

정확한 방식:

**[TBD after EDA]**

---

# 40. Threshold Optimization

Default `0.5`를 자동 사용하지 않는다.

다음을 비교한다.

```text
Threshold
Precision
Recall
F1
Customers Targeted
Expected Campaign Cost
```

최종 Threshold는 Business Objective와 연결하여 선택한다.

---

# 41. SHAP Requirements

필수 Output:

```text
results/shap_summary.png
```

필수:

- Global Feature Importance
- Local Interpretation
- Top 10 Feature Importance

---

# 42. Churn Prediction — Deep Learning

## [ASSIGNMENT-MUST]

다음 중 하나를 구현한다.

```text
LSTM
or
Transformer
```

요구사항:

- Customer Event Sequence Input
- Padding
- Embedding
- Early Stopping
- PyTorch 구현
- ML과 동일 Test Set 비교
- ML + DL Ensemble 실험
- Model File 저장
- Training Log 저장
- ML/DL Comparison Report
- 최종 Model 선택 근거 문서화

---

# 43. Dataset Split Integrity

## [PROJECT-DECISION]

모든 ML/DL Model은 동일 Test Set을 사용해야 한다.

정확한 Train / Validation / Test 비율:

**[TBD]**

원칙:

- 동일 고객의 미래 정보 Leakage 방지
- Feature Cutoff 이후 Event 사용 금지
- Churn Label 기간과 Feature Window 분리
- ML/DL 동일 Test Population

Temporal Split 사용을 우선 검토한다.

---

# 44. Uplift Modeling

## [ASSIGNMENT-MUST]

최소 2개 Method를 비교한다.

후보:

```text
T-Learner
S-Learner
X-Learner
Causal Forest
```

고객별:

```text
CATE / Uplift Score
```

를 산출한다.

---

# 45. Uplift 4-Quadrant

```text
Persuadables
Treatment 때문에 Retention 개선

Sure Things
Treatment 없어도 유지

Lost Causes
Treatment해도 이탈

Sleeping Dogs
Treatment가 역효과
```

분류에는:

- Uplift Score
- Baseline Churn Probability

를 활용한다.

---

# 46. Uplift Model Evaluation

필수:

- Qini Curve 또는 Uplift Curve
- Customer-level Uplift Score
- Persuadables 특성 분석

저장:

```text
results/
```

과제 제출 산출물:

```text
docs/uplift_analysis.md
```

---

# 47. CLV Prediction

## [ASSIGNMENT-MUST]

다음 중 하나:

### Probabilistic

```text
BG/NBD
+
Gamma-Gamma
```

### Machine Learning-based

예측 Horizon:

```text
향후 12개월
```

필수:

- Customer-level CLV
- CLV Distribution
- Top 20% High-value Customer
- Actual vs Predicted Validation

---

# 48. CLV Output

필수 파일:

```text
results/clv_predictions.csv
```

포함:

```text
customer_id
predicted_clv_12m
clv_percentile
high_value_flag
```

---

# 49. AI Targeting Engine

```text
Churn Risk
      +
Uplift
      +
CLV
      +
Action Cost
      ↓
Target Priority
```

핵심 원칙:

> Churn Risk가 가장 높은 고객이 반드시 가장 좋은 Marketing Target은 아니다.

---

# 50. Retention Priority Score

## [ASSIGNMENT-MUST]

과제 예시:

```text
Priority Score
=
Uplift Score × CLV
```

## [PROJECT-DECISION]

확장 버전에서는 Cost를 반영한다.

```text
Expected Incremental Value
=
Expected Uplift × Expected Customer Value
-
Expected Treatment Cost
```

---

# 51. Retention Strategy

각 Segment별 Action을 `docs/retention_strategy.md`에 정의한다.

| Segment | Recommended Strategy |
|---|---|
| HV Persuadable | 적극 Retention Treatment |
| HV Sure Thing | 할인 최소화 |
| HV Lost Cause | 비용 통제 + 심층 분석 |
| LV Persuadable | 저비용 Coupon/Reminder |
| LV Lost Cause | No Action |
| New | Onboarding |

정확한 Coupon Amount는 Economic Rule Freeze 시 결정한다.

---

# 52. Budget Optimization

## [ASSIGNMENT-MUST]

과제 공식 목적함수:

```text
Maximize
Σ(Uplift_i × CLV_i × Action_i)
```

제약조건:

```text
Σ(Cost_i × Action_i)
≤
Budget
```

---

# 53. Optimization Algorithm

Baseline으로 다음 중 하나를 구현한다.

- Greedy
- Linear Programming

정확한 방식:

**[TBD]**

필요한 경우:

- SciPy
- PuLP
- OR-Tools

사용 가능하다.

---

# 54. What-if Analysis

## [ASSIGNMENT-MUST]

다음 Scenario를 비교한다.

```text
50% Budget
100% Budget
200% Budget
```

결과:

- Target Count
- Expected Conversion
- Expected Saved Customers
- Expected Revenue
- Expected ROI

---

# 55. Experiment Architecture

```text
③ AI Decision
      ↓
Strategy Definition
      ↓
② Experiment Tester
      ↓
Treatment / Control Simulation
      ↓
Event Result
      ↓
③ Statistical Analysis
      ↓
Business Result
```

---

# 56. A/B Test Requirements

## [ASSIGNMENT-MUST]

필수:

```text
Power Analysis
Sample Size Calculation
Chi-square or Z-test
95% Confidence Interval
p-value
α = 0.05
Power target >= 0.8
```

---

# 57. A/B Test Primary Hypothesis

초기 핵심 Experiment:

```text
H0:
AI Targeting과 Rule-based Targeting의
Churn / Retention 성과 차이가 없다.

H1:
AI Targeting이 Rule-based Targeting보다
Retention 또는 Incremental Profit을 개선한다.
```

---

# 58. A/B Test Metrics

Primary:

```text
Churn Rate
or
Retention Rate
```

Secondary:

```text
Repurchase Rate
Revenue per Customer
Marketing Cost
Incremental Profit
```

---

# 59. Experiment Configuration

```text
experiment_id
experiment_name
hypothesis

eligible_population

control_strategy
treatment_strategy

assignment_method
random_seed

sample_size
power
alpha

treatment_period
observation_period

primary_metric
secondary_metrics
budget
```

---

# 60. Baseline Strategies

## S0 — No Intervention

```text
No Marketing
```

## S1 — Rule-based Marketing

예:

```text
최근 N일 미구매
→ Win-back Coupon
```

정확한 N과 Coupon:

**[TBD]**

---

# 61. AI Strategy Evolution

```text
S0
No Action

S1
Rule Based

S2
Churn AI

S3
Churn + Uplift

S4
Churn + Uplift + CLV

S5
Full AI
+ Budget Optimization
```

각 단계의 Business Result를 비교한다.

중요:

> AI 기능이 추가될수록 ROI가 반드시 증가한다고 가정하지 않는다.

---

# 62. Business / Economic Model

## Revenue

```text
Revenue
=
Σ Purchase Order Amount
```

## Product Contribution

```text
Contribution Profit
=
Revenue
-
COGS
-
Coupon Discount
-
Shipping Subsidy
-
Campaign Cost
-
Message Cost
```

---

# 63. Incremental Profit

## [PROJECT-DECISION]

Rule-based Baseline 대비:

```text
Incremental Contribution
=
Contribution Profit_AI
-
Contribution Profit_Rule
```

AI 비용까지 포함하면:

```text
AI Net Incremental Value
=
Incremental Contribution
-
AI Cost
```

---

# 64. AI ROI

## [PROJECT-DECISION]

```text
AI ROI
=
AI Net Incremental Value
────────────────────────
AI Investment Cost
```

AI Investment Cost 범위는 Freeze 전에 결정한다.

- Model Development Cost
- Compute Cost
- Model Operating Cost
- Monitoring Cost

현재 비용값:

**[TBD]**

---

# 65. ROI Interpretation Rule

다음은 좋은 결과로 판단하지 않는다.

```text
Revenue 증가
but
Profit 감소
```

또는:

```text
Retention 증가
but
Coupon Cost 폭증
```

최종 판단은 Incremental Profit과 AI ROI까지 포함한다.

---

# 66. KPI Framework

## 66.1 North Star

**[PROJECT-DECISION]**

```text
Incremental Profit
over Rule-based Baseline
```

## 66.2 Customer KPI

- Churn Rate
- Retention Rate
- Repurchase Rate
- Win-back Rate
- Purchase Frequency
- Purchase Interval
- AOV

## 66.3 Business KPI

- Revenue
- COGS
- Gross/Contribution Profit
- Marketing Cost
- Coupon Cost
- Shipping Subsidy
- Incremental Revenue
- Incremental Profit
- ROI
- AI ROI

## 66.4 Churn Model KPI

- AUC-ROC
- Precision
- Recall
- F1
- PR Curve
- Threshold

Mandatory:

```text
AUC-ROC >= 0.78
```

## 66.5 Uplift KPI

- Qini
- AUUC / Uplift Curve
- CATE Distribution
- Incremental Conversion
- Persuadables Ratio

## 66.6 CLV KPI

- Predicted CLV
- Actual vs Predicted Accuracy
- Top 20% High-value Identification

---

# 67. Dashboard

## [ASSIGNMENT-MUST]

### Overview

- Total Customers
- Churn Risk Distribution
- At-risk Customers
- Model Performance

### Cohort

- M1
- M3
- M6
- M12 Retention

### Uplift

- Four Quadrant Distribution
- Persuadables
- Sure Things
- Lost Causes
- Sleeping Dogs

### CLV

- CLV Distribution
- Top Customers

### Segmentation

- 6+ Segment Distribution
- Priority Score

### Optimization

- Budget Input
- Allocation
- Expected ROI

### A/B Test

- Control
- Treatment
- Lift
- p-value
- Confidence Interval

### Target List

```text
customer_id
churn_probability
uplift_score
CLV
segment
priority_score
recommended_action
```

---

# 68. Dashboard Refresh

## [ASSIGNMENT-MUST]

Data Update는 최소:

```text
Manual Refresh
```

방식으로 지원해야 한다.

---

# 69. Dashboard Technology

## [PROJECT-DECISION] Next.js + TypeScript 로 확정

과제 원문이 허용한 후보는 Streamlit · Dash · Gradio 이며 실행 예시가 `localhost:8501` 이었다. v2.3 에서 **Next.js + TypeScript** 로 확정한다.

### 확정 근거

`Plan/DESIGN.md` 는 커머스와 대시보드가 **하나의 디자인 시스템을 공유**한다고 정의하고, 대시보드 전용 토큰(`dashboard-max` 1440px, `dashboard-sidebar` 224px, `metric-card`, `metric`, `table-number`)과 패턴(지표 카드 순서, 표 44px 행 높이, 4열→2열→1열 반응형, 팝오버·대화상자 그림자와 레이어 순서)을 이미 규정하고 있다. 같은 문서가 **"공유 토큰·UI 코드의 배포 여부는 대시보드 스택 확인 후 정한다"** 며 이 결정을 남겨두었다.

Streamlit 으로는 위 규정을 충족할 수 없다.

| DESIGN.md 규정 | Streamlit 제약 |
|---|---|
| `dashboard-sidebar` 224px 고정 | 사이드바 폭을 CSS 주입 없이 지정할 수 없다 |
| `metric-card` 형태·여백·테두리 | `st.metric` 의 스타일을 제어할 수 없다 |
| 지표 카드의 **컨테이너 폭 기반** 4열→2열→1열 | `st.columns` 는 고정 비율이며 반응형이 없다 |
| 표 44px 행 높이 · `tnum` · 텍스트 좌/수치 우 정렬 | `st.dataframe` 제어가 제한적이다 |
| 팝오버·대화상자 그림자와 레이어 순서 | 적용 수단이 없다 |

결정적 근거는 **토큰 이중 정의**다. DESIGN.md 는 "동일한 값을 UI 마다 새로 정의하지 않고 토큰을 한 곳에서 스타일로 연결한다" 고 규정한다. `Ecommerce_Service` 에는 이미 YAML 토큰을 CSS 변수로 생성하고 정본 일치를 검증하는 파이프라인이 동작한다. Streamlit 을 선택하면 이 파이프라인을 재사용할 수 없어 토큰을 두 벌 관리하게 되고 정본 원칙이 깨진다.

부수적으로 `AI_ROI` 를 **`Ecommerce_Service` 와 동일한 구조·환경으로 인식**한다는 전제(§10)와도 맞는다.

### 포기하는 것

Python 단일 스택이 아니게 되므로 프론트엔드 빌드와 데이터 전달 경로가 추가된다. 이는 §69.1 로 최소화한다.

## 69.1 [PROJECT-DECISION] 데이터 전달 경로

대시보드는 **결과 파일을 읽는다.** 별도 API 서버를 두지 않는다.

```text
src/decision/*  (Python)
      ↓  배치 산출
results/*.json · results/*.csv
      ↓  파일 읽기
dashboard/  (Next.js)
```

근거: 대시보드가 보여주는 것은 배치 산출물이고, 요구되는 갱신은 수동 새로고침(SRS DB-011)뿐이다. 실시간 조회가 없으므로 API 계층은 불필요한 복잡도다. 실시간 요구가 생기면 그때 도입한다.

### 포트

```text
http://localhost:3001
```

`Ecommerce_Service` 가 3000 을 사용하므로 3001 을 쓴다. 과제 원문의 `8501` 은 Streamlit 기본 포트를 전제한 값이며 이 프로젝트의 제약이 아니다.

### 격리 제약

`dashboard/` 는 §21.1 의 `decision` 파트와 동일한 제약을 받는다. `results/` 와 `data/processed/` 만 읽고 `data/hidden/` · `data/ground_truth/` · `src/simulator/` 에 접근하지 않는다.

---

# 70. Model Monitoring

## [ASSIGNMENT-MUST]

Data Drift:

```text
PSI
or
KS-test
```

Model Performance over Time:

```text
AUC
Precision
Recall
```

Alert:

- Drift Threshold exceeded
- Performance degraded

결과 저장:

```text
results/monitoring_report.json
```

---

# 71. Monitoring Dashboard Trigger

## [PROJECT-DECISION]

```text
Churn ↑
→ Segment Analysis

Retention ↓
→ Cohort Analysis

AI ROI < Rule Baseline
→ Strategy Review

Marketing Cost ↑
→ Target Threshold Review

Uplift ↓
→ Treatment Policy Review
```

---

# 72. Required Repository Outputs

## [ASSIGNMENT-MUST]

### Feature Dictionary

```text
docs/feature_dictionary.md
```

30+ Feature Definition.

### Model Report

```text
docs/model_report.md
```

ML/DL Comparison 포함.

### Retention Strategy

```text
docs/retention_strategy.md
```

6+ Segment Strategy.

### CLV Prediction

```text
results/clv_predictions.csv
```

Customer CLV + Top 20%.

### 6+ Segmentation

```text
results/segments_6plus.csv
```

Priority Score 포함.

### Monitoring

```text
results/monitoring_report.json
```

PSI / KS 결과.

### A/B Test

```text
docs/ab_test_report.md
```

Power + p-value.

### Uplift

```text
docs/uplift_analysis.md
```

Qini + Four Quadrant Interpretation.

### SHAP

```text
results/shap_summary.png
```

Top 10 Feature Importance.

---

# 73. Main CLI Requirements

## Train

```bash
python src/main.py --mode train
```

Expected:

```text
models/
→ trained model

results/
→ AUC-ROC
→ SHAP Summary Plot
```

## Uplift

```bash
python src/main.py --mode uplift
```

Expected:

```text
Customer Uplift Score
4-Quadrant Segment CSV
```

## Optimize

```bash
python src/main.py --mode optimize --budget 50000000
```

Expected:

```text
Segment Budget Allocation
Expected ROI
```

---

# 74. Simulator CLI / Dataset Pipeline

예:

```bash
python src/data/make_dataset.py
```

Flow:

```text
Simulator
→ Raw Event
→ Preprocessing
→ Feature Generation
→ Processed Dataset
```

---

# 75. Functional Requirements

## FR-01

**[PROJECT-DECISION]**  
시스템은 반복구매형 Grocery Commerce Context를 제공해야 한다.

## FR-02

**[ASSIGNMENT-MUST]**  
Simulator는 최소 6개 Customer Persona를 정의해야 한다.

## FR-03

**[ASSIGNMENT-MUST]**  
20,000명 이상 고객의 12개월 이상 행동을 생성해야 한다.

## FR-04

**[ASSIGNMENT-MUST]**  
Small Mode는 5,000명 / 6개월로 실행할 수 있어야 한다.

## FR-05

**[ASSIGNMENT-MUST]**  
Treatment / Control 각각 10,000명 이상이어야 한다.

## FR-06

**[ASSIGNMENT-MUST]**  
Generated Churn Rate는 15~25%여야 한다.

## FR-07

**[ASSIGNMENT-MUST]**  
8개 이상의 Event Type을 생성해야 한다.

## FR-08

**[ASSIGNMENT-MUST]**  
고객 행동은 시간에 따라 변화해야 한다.

## FR-09

**[ASSIGNMENT-MUST]**  
Marketing Intervention은 Positive / Neutral / Negative Response를 생성할 수 있어야 한다.

## FR-10

**[ASSIGNMENT-MUST]**  
Churn Definition을 Config에서 변경 가능해야 한다.

## FR-11

**[ASSIGNMENT-MUST]**  
M1/M3/M6/M12 Cohort Retention을 계산해야 한다.

## FR-12

**[ASSIGNMENT-MUST]**  
30개 이상의 Feature를 생성해야 한다.

## FR-13

**[ASSIGNMENT-MUST]**  
Feature Store를 제공해야 한다.

## FR-14

**[ASSIGNMENT-MUST]**  
Tree-based Churn Model 2개 이상을 학습해야 한다.

## FR-15

**[ASSIGNMENT-MUST]**  
5-Fold CV 및 AUC ≥ 0.78을 충족해야 한다.

## FR-16

**[ASSIGNMENT-MUST]**  
SHAP Global/Local Explanation을 제공해야 한다.

## FR-17

**[ASSIGNMENT-MUST]**  
PyTorch 기반 LSTM 또는 Transformer를 구현해야 한다.

## FR-18

**[ASSIGNMENT-MUST]**  
ML + DL Ensemble 효과를 실험해야 한다.

## FR-19

**[ASSIGNMENT-MUST]**  
최소 2개 Uplift Model을 비교해야 한다.

## FR-20

**[ASSIGNMENT-MUST]**  
Customer-level CATE를 출력해야 한다.

## FR-21

**[ASSIGNMENT-MUST]**  
Uplift Four Quadrant를 분류해야 한다.

## FR-22

**[ASSIGNMENT-MUST]**  
향후 12개월 Customer CLV를 산출해야 한다.

## FR-23

**[ASSIGNMENT-MUST]**  
Top 20% High-value Customer를 식별해야 한다.

## FR-24

**[ASSIGNMENT-MUST]**  
Churn + Uplift + CLV 기반 6+ Segment를 만들어야 한다.

## FR-25

**[ASSIGNMENT-MUST]**  
Priority Score를 산출해야 한다.

## FR-26

**[ASSIGNMENT-MUST]**  
Budget Constraint 하 Optimization을 실행해야 한다.

## FR-27

**[ASSIGNMENT-MUST]**  
50/100/200% Budget What-if를 제공해야 한다.

## FR-28

**[ASSIGNMENT-MUST]**  
A/B Test Power Analysis를 수행해야 한다.

## FR-29

**[ASSIGNMENT-MUST]**  
p-value 및 95% CI를 출력해야 한다.

## FR-30

**[ASSIGNMENT-MUST]**  
Integrated Dashboard를 제공해야 한다.

## FR-31

**[ASSIGNMENT-MUST]**  
PSI 또는 KS 기반 Data Drift를 탐지해야 한다.

## FR-32

**[PROJECT-DECISION]**  
Rule-based vs 단계별 AI Strategy를 동일 Simulator에서 반복 비교할 수 있어야 한다.

## FR-33

**[PROJECT-DECISION]**  
별도 Final Holdout Customer Seed에서 최종 AI Strategy를 평가할 수 있어야 한다.

---

# 76. Non-functional Requirements

## NFR-01 Reproducibility

다음을 기록한다.

```text
service_version
simulator_version
customer_seed
random_seed
feature_version
model_version
strategy_version
experiment_version
```

## NFR-02 Docker

**[ASSIGNMENT-MUST]**

```bash
docker-compose up
```

하나로 전체 시스템이 실행되어야 한다.

## NFR-03 CPU

**[ASSIGNMENT-MUST]**

전체 시스템은 CPU 환경에서 동작해야 한다.

## NFR-04 Python

```text
Python >= 3.10
```

## NFR-05 PyTorch

```text
PyTorch >= 2.0
```

## NFR-06 Configuration

하드코딩하지 않는다.

Config 예:

```text
config/simulator_config.yaml
config/model_config.yaml
config/experiment_config.yaml
config/economic_config.yaml
```

## NFR-07 Modularity

분리:

```text
data/
features/
models/
uplift/
clv/
optimization/
experiments/
monitoring/
dashboard/
```

## NFR-08 UI / Logic Separation

Dashboard 파일에는 UI 중심 코드만 둔다.

Business Logic은 `src/` Module에서 제공한다.

## NFR-09 Documentation

주요 Function/Class에 Docstring을 작성한다.

## NFR-10 Leakage Prevention

Hidden Customer Trait 및 미래 Event는 AI Feature에 직접 들어갈 수 없다.

## NFR-11 Experiment Integrity

Control/Treatment 간 다음을 다르게 만들 수 없다.

- Customer Behavior Rule
- Service Rule
- Economic Rule

차이는 Treatment Policy뿐이어야 한다.

---

# 77. Development Constraints

## [ASSIGNMENT-MUST]

실제 고객 데이터를 사용하지 않는다.

```text
Only Simulator-generated Customer Data
```

Reference Dataset은 Simulator 설계 참고용으로만 사용 가능하다.

AutoML은 Churn Main Model로 사용하지 않는다.

DL은 PyTorch로 직접 구현한다.

Dashboard에는 외부 유료 BI를 사용하지 않는다.

---

# 78. Out of Scope

- Real Payment
- Real Logistics
- Warehouse
- Inventory Optimization
- Marketplace Seller System
- Real Refund / Exchange
- Search Engine 고도화
- Recommendation Engine 고도화
- UI/UX Experiment
- Real-time Production CRM Integration
- Real Brand Clone

---

# 79. Assumptions

### A1
반복구매 식품·생활용품 서비스에서는 Purchase Cycle이 Churn Signal로 활용 가능하다.

### A2
고객마다 Marketing Response가 다르다.

### A3
Coupon 또는 Free Shipping이 모든 고객에게 Positive하지는 않다.

### A4
일부 고객은 Marketing Fatigue로 Negative Treatment Effect를 보인다.

### A5
Simulator Hidden Trait은 Observable Behavior에 확률적으로 영향을 미치지만 완벽히 노출되지는 않는다.

### A6
Simulator ROI 절대값보다 Strategy 간 비교가 프로젝트에서 더 중요하다.

### A7
AI 기능을 추가한다고 항상 ROI가 상승하지 않는다.

---

# 80. Risks

## Risk 1. Simulator Tuning Leakage

**완화 수단은 §21.1 격리 아키텍처 3층(디렉터리 지침 · import 검사 · 봉인 커밋 기록)이다.**

AI 결과를 좋게 만들기 위해 Simulator Probability를 변경할 위험.

**Mitigation**

Freeze + Versioning + Full Experiment Re-run.

## Risk 2. Unrealistically Easy Model

Observable Feature가 Hidden Trait을 너무 직접적으로 드러내는 경우.

**Mitigation**

Noise / Overlap / Heterogeneity 추가.

## Risk 3. Forced AUC

AUC ≥ 0.78을 맞추기 위해 Label/Behavior Rule을 사후 조정할 위험.

**Mitigation**

Model Improvement와 Simulator Adjustment를 분리한다.

Simulator 결함 수정 시 기존 실험 전체 폐기.

## Risk 4. Treatment Too Strong

Coupon만 주면 대부분 고객이 Conversion하는 구조.

**Mitigation**

Heterogeneous Effect와 Negative Effect를 설정한다.

## Risk 5. Cost Ignored

Coupon Cost 없이 Revenue만 비교할 위험.

**Mitigation**

Treatment Cost를 Economic Model에 반드시 반영한다.

## Risk 6. Persona = AI Segment 혼동

Simulator Persona를 그대로 AI Target Segment로 사용하면 문제가 너무 쉬워질 수 있다.

**Mitigation**

Generative Persona와 AI-derived Segment 분리.

## Risk 7. Churn Label Leakage

`churn` Event 또는 미래 기간 Data가 Feature에 들어갈 위험.

**Mitigation**

Observation Window / Label Window 명확화.

## Risk 8. Project Scope Explosion

Commerce UI에 지나치게 많은 시간을 사용할 위험.

**Mitigation**

Commerce는 Experiment Context로 최소화하고 AI Pipeline 우선.

## Risk 9. Uplift Validity

Treatment Assignment가 불균형하면 CATE 해석이 왜곡될 수 있다.

**Mitigation**

Randomization + Balance Check.

## Risk 10. Development Overfitting

동일 Customer Seed에 Strategy를 반복 최적화할 위험.

**Mitigation**

Final Holdout Customer Seed 사용.

---

# 81. Open Questions

구현 전에 반드시 결정해야 하는 항목이다.

## Commerce Economics

- Brand Name
- Product Price Distribution
- Category Product Ratio
- Average Order Amount
- Unit Cost Ratio
- Shipping Fee
- Free Shipping Cost
- Coupon Conditions

## Customer

- Persona Population Ratio
- Purchase Cycle Distribution
- AOV Distribution
- Visit Frequency Distribution

## Churn

- 28일/42일 최종 적용 여부
- Purchase 기준인가 Visit 기준인가
- Observation Window
- Prediction Horizon

## Treatment

- Main Binary Uplift Treatment
- Coupon Amount
- Treatment Exposure Frequency
- Marketing Fatigue Threshold

## ML

- Tree Model 2종
- DL Architecture
- Class Imbalance Method
- Train/Val/Test Split
- Ensemble Method

## Uplift

- 2개 Modeling Method
- Uplift Threshold

## CLV

- BG/NBD + Gamma-Gamma vs ML
- CLV Validation Window

## Optimization

- Greedy vs LP
- Base Budget
- Cost Definition

## AI ROI

- AI Development Cost
- Operating Cost
- Cost Amortization Period

## Infrastructure

- Streamlit/Dash/Gradio
- Redis vs File Feature Store

---

# 82. GATE 1 — Environment Freeze

다음이 완료되어야 Baseline Simulation을 시작한다.

```text
Commerce Spec Done
Product Economics Done
Persona Spec Done
Behavior Rule Done
Treatment Rule Done
Churn Rule Done
Event Schema Done
Customer Seed Done
```

Output:

```text
EXPERIMENT_ENVIRONMENT_v1
```

---

# 83. GATE 2 — Baseline Freeze

다음을 실행한다.

```text
No Intervention
Rule-based Marketing
```

Baseline Result를 저장한다.

Baseline Rule은 AI Result를 본 뒤 변경하지 않는다.

---

# 84. GATE 3 — AI Development Loop

Environment는 그대로 유지한다.

변경 가능:

- Feature
- Model
- Hyperparameter
- Threshold
- Uplift Method
- CLV Method
- Priority Score
- Treatment Policy
- Budget Policy

**서비스와 고객은 그대로 두고 시스템만 개선한다.**

---

# 85. GATE 4 — Final Holdout

## [PROJECT-DECISION]

```text
Development Customer Seed
→ Model/Strategy Development

Final Holdout Customer Seed
→ Final Strategy Evaluation Only
```

Final Holdout은 Strategy Selection이나 Threshold Tuning에 사용하지 않는다.

---

# 86. End-to-End Development Workflow

```text
PHASE 0
Assignment Requirement Freeze
        ↓

PHASE 1
Virtual Grocery Service Design
        ↓
Product / Price / Funnel
Marketing / Cost
        ↓

PHASE 2
Measurement Layer (③-A)
        ↓
Event Schema / ID Rule
KPI Definition / Economic Rule
Event Sink
        ↓

PHASE 3
Customer Persona Design
        ↓
Hidden Trait
Behavior Change
Marketing Response
        ↓

GATE 1
SERVICE + MEASUREMENT + CUSTOMER + BEHAVIOR FREEZE
        ↓

PHASE 4
Simulator (Backend-only · Time Control)
20,000+ × 12+ Months (제출 런)
        ↓
T / C Randomization
        ↓
Raw Event → Measurement Sink
        ↓

PHASE 5
Cohort / Journey / EDA
        ↓

PHASE 6
Feature Engineering
30+ Features
        ↓
Feature Store
        ↓

PHASE 7
Rule-based Baseline
        ↓
GATE 2
BASELINE FREEZE
        ↓

PHASE 8
ML Churn
        ↓
DL Churn
        ↓
ML/DL/Ensemble Comparison
        ↓

PHASE 9
Uplift Modeling
        ↓
4 Quadrant
        ↓

PHASE 10
CLV
        ↓
6+ Segmentation
        ↓
Priority Score
        ↓

PHASE 11
Retention Strategy
        ↓
Budget Optimization
        ↓

PHASE 12
A/B Test
        ↓
Statistical Evaluation
        ↓

PHASE 13
Business Evaluation
Retention / Profit / ROI
        ↓

GATE 3
AI Strategy Improvement Only
        ↓

Simulator advance() → Re-Test
(기간별 반복: 1M / 6M / 12M / …)
        ↓

GATE 4
Final Holdout
        ↓

FINAL
Rule-based vs Full AI
```

---

# 87. System Dependencies

### Commerce → Measurement Layer

Product Price, Funnel, Coupon, Shipping Rule이 먼저 존재해야 무엇을 이벤트로 기록하고 어떤 KPI를 잡을지 정의할 수 있다.

### Measurement Layer → Simulator

Event Schema와 KPI 정의가 먼저 확정되어야 Simulator가 **측정되는 행동만** 구현하고 측정에 필요한 신호를 빠뜨리지 않는다. 실제 서비스 UI와 Simulator는 같은 Sink에 같은 스키마로 기록한다.

### Simulator → Cohort / Feature

Raw Event가 생성되어야 Customer Analytics가 가능하다.

### Feature → Churn

Feature Store가 구축되어야 ML/DL Dataset이 생성된다.

### Treatment/Control → Uplift

Randomized Treatment Data가 있어야 CATE를 추정한다.

### Transaction → CLV

반복구매 History가 있어야 Customer Value를 추정한다.

### Uplift + CLV → Priority

두 결과가 있어야 Economic Targeting이 가능하다.

### Cost → Optimization

Campaign Cost가 없으면 Budget Optimization 의미가 없다.

### Baseline → ROI

Rule-based 결과가 없으면 AI Incremental Value를 평가할 수 없다.

---

# 88. Suggested Repository Structure

```text
project/
│
├── README.md
├── docker-compose.yml
├── requirements.txt
│
├── config/
│   ├── simulator_config.yaml
│   ├── model_config.yaml
│   ├── experiment_config.yaml
│   └── economic_config.yaml
│
├── src/
│   ├── main.py
│   │
│   ├── data/
│   │   ├── simulator.py
│   │   ├── customer_generator.py
│   │   ├── behavior_simulator.py
│   │   ├── treatment_simulator.py
│   │   └── make_dataset.py
│   │
│   ├── features/
│   │   ├── rfm.py
│   │   ├── behavior_change.py
│   │   ├── sequence.py
│   │   └── feature_store.py
│   │
│   ├── models/
│   │   ├── churn_ml.py
│   │   ├── churn_dl.py
│   │   ├── ensemble.py
│   │   └── explain.py
│   │
│   ├── uplift/
│   │   ├── learner.py
│   │   └── segmentation.py
│   │
│   ├── clv/
│   │   └── clv_model.py
│   │
│   ├── optimization/
│   │   └── budget_optimizer.py
│   │
│   ├── experiments/
│   │   ├── ab_test.py
│   │   └── statistics.py
│   │
│   ├── monitoring/
│   │   └── drift.py
│   │
│   └── dashboard/
│       └── app.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│
├── results/
│
├── docs/
│   ├── feature_dictionary.md
│   ├── model_report.md
│   ├── retention_strategy.md
│   ├── uplift_analysis.md
│   └── ab_test_report.md
│
└── tests/
```

---

# 89. Submission Requirements

## [ASSIGNMENT-MUST]

최종 제출:

```text
Public GitHub Repository URL
```

조건:

```text
main branch에 최종 코드
Repository Public
docker-compose up 실행 가능
```

---

# 90. Definition of Done

프로젝트는 아래 조건을 모두 충족했을 때 완료로 판단한다.

## Simulator

- [ ] 6+ Persona
- [ ] 20,000+ Customers
- [ ] 12+ Months
- [ ] Small Mode
- [ ] 8+ Events
- [ ] Treatment 10,000+
- [ ] Control 10,000+
- [ ] Churn Rate 15~25%
- [ ] Behavior Change
- [ ] Positive / Neutral / Negative Treatment Response

## Analytics

- [ ] M1/M3/M6/M12 Cohort
- [ ] Customer Journey Funnel
- [ ] Last 30-day Churn Pattern
- [ ] Churn Pre-event Analysis

## Feature

- [ ] 30+ Features
- [ ] RFM
- [ ] 5+ Change Features
- [ ] Purchase Cycle Anomaly
- [ ] 3+ Session Quality
- [ ] 2+ Sequence
- [ ] Time Features
- [ ] Journey Features
- [ ] Missing/Outlier
- [ ] Feature Store

## ML

- [ ] 2+ Tree Models
- [ ] Imbalance Handling
- [ ] 5-Fold CV
- [ ] AUC ≥ 0.78
- [ ] Tuning
- [ ] Threshold Analysis
- [ ] SHAP Global
- [ ] SHAP Local

## DL

- [ ] LSTM or Transformer
- [ ] Padding / Embedding
- [ ] Early Stopping
- [ ] Same Test Set Comparison
- [ ] Ensemble
- [ ] Training Log

## Uplift

- [ ] 2+ Methods
- [ ] CATE
- [ ] 4 Quadrants
- [ ] Qini/Uplift Curve
- [ ] Persuadables Analysis

## CLV

- [ ] 12-month CLV
- [ ] Top 20%
- [ ] Validation
- [ ] `clv_predictions.csv`

## Segmentation

- [ ] 6+ AI Segments
- [ ] Customer Count/Ratio
- [ ] Avg CLV
- [ ] Avg Churn
- [ ] Priority Score

## Optimization

- [ ] Objective Function
- [ ] Budget Constraint
- [ ] Allocation
- [ ] 50/100/200% What-if
- [ ] Expected ROI

## A/B

- [ ] Power Analysis
- [ ] Power ≥ 0.8 Target
- [ ] Chi-square/Z-test
- [ ] p-value
- [ ] 95% CI
- [ ] α = 0.05
- [ ] Report

## Dashboard

- [ ] Churn Distribution
- [ ] Cohort Retention
- [ ] Uplift Quadrant
- [ ] CLV
- [ ] 6+ Segments
- [ ] Priority List
- [ ] Budget
- [ ] ROI
- [ ] A/B Test

## Monitoring

- [ ] PSI/KS
- [ ] AUC/Precision/Recall over time
- [ ] Alert
- [ ] `monitoring_report.json`

## Infrastructure

- [ ] Docker Compose
- [ ] CPU Execution
- [ ] Public GitHub
- [ ] Main Branch
- [ ] Config Separation
- [ ] Module Separation
- [ ] Docstrings

---

# 91. Optional / Bonus Scope

## [OPTIONAL] Real-time Churn

Kafka / Redis Streams.

## [OPTIONAL] Survival Analysis

Cox PH / Survival Random Forest.

## [OPTIONAL] Recommendation Integration

High-risk Customer Personalized Recommendation.

## [OPTIONAL] MLflow

Experiment Tracking / Model Registry.

이 기능들은 **필수 Requirement가 완료된 뒤에만 구현한다.**

---

# 92. Final Evaluation Table

| Strategy | Churn | Retention | Repurchase | Revenue | Marketing Cost | Contribution Profit | Incremental Profit | AI ROI |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| No Action | | | | | | | | |
| Rule Based | | | | | | | | |
| Churn AI | | | | | | | | |
| Churn + Uplift | | | | | | | | |
| + CLV | | | | | | | | |
| Full AI + Budget | | | | | | | | |

---

# 93. Final Demo Narrative

### 1. Customer Situation

> 반복 구매하던 일부 고객의 방문·구매 간격이 늘어나기 시작한다.

### 2. Existing CRM

> 기존 Rule은 최근 N일 미구매 고객 전체에게 Coupon을 보낸다.

### 3. Churn AI

> AI가 누가 이탈할 가능성이 높은지 예측한다.

### 4. Problem

> 하지만 Churn Risk가 높다고 해서 모든 고객이 Coupon에 반응하는 것은 아니다.

### 5. Uplift

> Persuadables와 Sure Things/Lost Causes/Sleeping Dogs를 분리한다.

### 6. CLV

> 반응 가능한 고객 중 가치가 높은 고객을 확인한다.

### 7. Decision

> Churn + Uplift + CLV를 이용해 Retention Priority를 계산한다.

### 8. Budget

> 제한된 예산 안에서 Target Customer를 선택한다.

### 9. Experiment

> 동일 Simulator에서 Rule-based와 AI Strategy를 비교한다.

### 10. Result

다음을 측정한다.

```text
Retention
Churn
Repurchase
Revenue
Marketing Cost
Incremental Profit
AI ROI
```

---

# 94. Final Product Message

본 프로젝트의 핵심 메시지는 다음이다.

> **높은 이탈 확률을 예측하는 것만으로는 충분하지 않다. 실제로 Marketing Intervention에 의해 행동이 바뀔 고객을 식별하고, 고객의 미래가치와 개입 비용까지 함께 고려해야 제한된 예산으로 더 높은 Retention과 경제적 가치를 만들 수 있다.**

따라서 프로젝트가 증명해야 하는 최종 Flow는:

```text
Behavior Data
      ↓
Churn Prediction
      ↓
Uplift
      ↓
CLV
      ↓
Priority
      ↓
Budget Allocation
      ↓
Controlled Experiment
      ↓
Incremental Profit
      ↓
AI ROI
```

이다.

그리고 가장 중요한 실험 원칙은 끝까지 유지한다.

> **고객을 좋은 결과가 나오도록 수정하지 않는다. 고정된 고객에게 AI 시스템이 더 잘 대응하도록 개선한다.**

---

# 95. PRD Status

현재 확정된 것:

```text
✅ Assignment Requirements
✅ 3-System Architecture
✅ Grocery Commerce Direction
✅ 5 Product Categories
✅ Repeated-Purchase Business Model
✅ Service/Customer Freeze Philosophy
✅ Churn → Uplift → CLV → Budget Flow
✅ Rule-based vs AI Experiment Structure
✅ Final Holdout Philosophy
```

다음 구현 전 확정이 필요한 핵심 항목:

```text
TBD Product Economics
TBD Persona Distribution
TBD Purchase Cycle Distribution
TBD Final Churn Threshold
TBD Main Binary Treatment
TBD ML Models
TBD DL Architecture
TBD Uplift Models
TBD CLV Method
TBD Optimization Algorithm
TBD Dashboard Framework
TBD AI Cost Definition
```

즉, **이 PRD부터는 전체 프로젝트의 기준 문서로 사용할 수 있고**, 다음 단계는 PRD를 다시 크게 수정하는 것이 아니라 `TBD` 항목을 하나씩 확정하여 **Simulator Specification → Data/Feature Specification → Technical Architecture** 순서로 내려가면 된다.

---
> **💡 Pro Tip:** Are you ready to create a slide deck from this PRD? Don't start from scratch. Use **Gamma** to convert this PRD into a presentation automatically.
Use the [Gamma AI Presentation Generator](https://try.gamma.app/PRD)
_(Sponsored)_
✅ Professional slides, auto-formatted  
✅ Dozens of polished, customizable templates  
✅ Export and share easily (PDF/PowerPoint)  
✅ No credit card required  

👉 **[Create with Gamma AI – For Free](https://try.gamma.app/PRD)**
