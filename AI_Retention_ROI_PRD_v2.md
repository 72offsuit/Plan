# Product Requirements Document
## AI 기반 고객 이탈 예측 및 리텐션 ROI 최적화 시스템

**Document Version:** v3.0  
**Status:** Final Sprint Baseline — 산업체 멘토링 반영 (v3.0)  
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

- **v3.0 (2026-11-23)** [PROJECT-DECISION] — 산업체 멘토링(11/13 서면 · 11/17 화상) 반영. 마지막 개발 스프린트(~12/03)와 최종 발표(12/10)의 기준선
  - 가정한 회사 상황과 고객 · 고객군 정의 근거를 설명 요구사항으로 추가 (§5.4, §17.1)
  - 이탈 기준의 근거 자료 제시 (§28.1)
  - 가상 데이터 탐색(EDA)과 등급별 이탈률 (§35.1)
  - 모델 평가 지표 확장(혼동행렬 · F1 · 상위 리프트 · 확률 분포 / 보정)과 모델 선택 기준 · 표시 일치 (§38.1, §66.4)
  - 고객군별 모델 성능과 모델 적용 범위 (§38.2)
  - Train / Validation / Test 시간 분할 확정, 여러 기준일 반복 검증 (§43.1) · 불균형 처리 확정 (§39)
  - Uplift 학습기(S · T · X-learner) 비교 이유 (§46.1)
  - 예산 근거 — 규칙 기반 계획 비용 상한 + 고객당 단가 · 매출 대비 비율 (§52.1)
  - S1 규칙 확정 표기, 규칙 + AI 혼합 전략 S6 추가 (§60, §61.1)
  - AI 비용 범위 확정 — 금액으로 계산할 수 있는 비용만, 로컬 학습 비용 0원 가정 (§64)
  - 대시보드 분석 에이전트(읽기 전용 도구 호출 · 텍스트 요약)와 전략 결과 고객 변화 화면 (§67.1, §67.2)
  - 결과가 나쁠 때 모델 문제와 데이터 문제를 가르는 절차 (§80 Risk 11)
  - 최종 발표를 "상황 → 문제 → 해결 → 실험 결과" 흐름으로 재구성 (§93)
  - v3.0 완료 정의 (§90), 상태표 갱신 · 문서 끝 광고 문구 삭제 (§95)
  - 리뷰 반영(2026-11-23, Plan #6) — 과제 Test 는 학습 고객을 뺀 t2 고객으로(§43.1), 대표 ROI = 증분 마케팅 ROI(§65), EDA 게시 위치 · 공개 범위(§35.1), S6 분기 실측을 GATE 3 동결 조건으로(§61.1, §67.2, §84)
  - 리뷰 반영 2(2026-11-24, Plan #6) — 최종 평가표를 SRS STR-003 에 맞춤(증분 마케팅 ROI 열 · S6 행, §92), 발표 지표를 기본 · 서버 비용 민감도로 나눔(§93), KPI 목록 · 모니터링 트리거의 AI ROI 를 같은 규칙으로(§66.3, §71)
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

## 5.4 [PROJECT-DECISION · v3.0] 가정한 회사 상황

이탈률은 업종과 회사 상황에 따라 크게 다르다. 고객 유치가 잘 되는 회사와 경영이 어려워 이탈이 많은 회사는 조건이 다르다(멘토링 11/17). 그래서 숫자보다 먼저 **어떤 상황의 회사를 가정했는지**를 밝힌다.

- 기본 가정(초안 — 시뮬 팀 근거 문서 §17.1 에서 확정): 반복구매형 온라인 장보기 커머스(§5.1). 신규 고객 유치는 일정 수준으로 꾸준하고, 기존 고객 일부가 구매 간격이 늘어나며 이탈하는 회사.
- 이 가정에서 쓰는 이탈률 · 구매 주기 · 객단가 같은 고객 지표는 **공개 자료(이커머스 기업 공시 · 업계 리포트 · 공개 데이터셋)의 범위**로 설명한다.
- 기업 내부 데이터처럼 알 수 없는 값은 참고 사례(멘토링에서 들은 통신사 등급별 이탈률 산출 방식 등)를 근거로 "가설에서 출발해 정했다"고 밝힌다.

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

## 17.1 [PROJECT-DECISION · v3.0] 고객 · 고객군 정의 근거

가상 데이터를 직접 만드는 과제라 **고객과 고객군을 어떻게 정의했는지**가 신빙성의 중심이다(멘토링 11/17). Persona 는 수식보다 아래 순서로 설명한다.

1. 참고한 업계 자료 · 사례 — 출처를 적는다
2. 거기서 가정한 고객 유형과 행동
3. 생성 수치는 그 가설에서 출발해 정했고 외부 근거로 점검했다는 흐름 — 숨은 값(Hidden Trait 수치 · 생성 확률)은 공개 문서에 적지 않는다(§21.1)
4. 왜 이 고객군들을 만들었는지 — 무엇을 실험하려고. 예: 쿠폰에 반응하는 고객 · 반응하지 않는 고객 · 역효과 고객이 섞여 있어야 Uplift 비교가 의미를 갖는다

담당: 시뮬 팀(#225). 시스템 팀은 이 문서를 발표 흐름(§93)에 그대로 인용한다.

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

## 28.1 [PROJECT-DECISION · v3.0] 이탈 기준의 근거 제시

"어떤 고객을 이탈로 봤고, 그 기준은 어떻게 정했나"에 답할 수 있어야 한다(멘토링 11/17).

- 이탈 기준(현재 config 값)의 근거를 **정상 구매 주기 분포 + 공개 참고 자료**로 함께 제시한다. 참고 자료는 출처(발행처 · 연도 · URL)를 적는다.
- 임계값의 확정 · 변경은 GATE 1 봉인 절차를 따른다(§82). 근거 문서는 값을 바꾸지 않고 "왜 이 값인가"만 설명한다.
- 담당: 기준 근거 = 시뮬 팀(봉인 대상 결정의 소유자). 관측 데이터의 구매 간격 분포는 시스템 팀 EDA(§35.1)에 싣는다.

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

## 35.1 [PROJECT-DECISION · v3.0] 가상 데이터 탐색(EDA)

가상 데이터를 만들고 **열어 보지 않으면** 신빙성을 설명할 수 없다(멘토링 11/17 — 데이터를 만들고 설명하지 않은 사례). 발표와 문서에 EDA 를 싣는다.

| 무엇 | 담당 | 쓰는 데이터 |
|---|---|---|
| 전체 고객 중 이탈 고객 비율 · 기간별 추이 | 시스템 | 관측 이벤트 |
| 관측 가능한 고객 등급별 이탈률 — 가치 등급(구매 금액 구간) · 구매 횟수 · 가입 시기(신규 / 기존) · 주 구매 상품군 | 시스템 | 관측 이벤트 |
| 구매 간격 분포(이탈 기준 근거 §28.1) · 처치군별 재구매율(A/B) | 시스템 | 관측 이벤트 · 탐색 실험 |
| 고객군(Persona) 설계 의도 대비 생성 결과 — 구매 빈도 · 이탈률이 참고 자료 범위 안인지 | 시뮬 | 생성 데이터(시뮬 팀 내부) |

- 등급별 이탈률은 통신사가 골드 · 실버 같은 등급별로 이탈률을 조사하는 방식과 같은 틀로 보여준다(멘토링 사례).
- 시스템 팀 EDA 는 숨은 Persona 라벨을 쓰지 않는다(§21). 시뮬 팀 EDA 는 AI 결과를 담지 않는다(§80 Risk 1).
- **게시 위치와 공개 범위:** `results/eda/` 와 대시보드 · 리포트에는 시스템 팀의 관측 EDA(위 표 1~3행, SRS ANA-007 · 008)만 싣는다.
  - 시뮬 팀의 Persona 별 생성 결과(4행)는 시뮬 팀 내부 문서에 둔다 — 시스템 팀 열람 금지(`docs/team_boundaries.json`).
  - 팀 사이에 넘기는 것은 Persona 라벨 · 생성 규칙 · 처치 효과 실측을 뺀 **관측 통계 공개판**(#163)뿐이다. 시뮬 팀은 `results/` 를 읽지 않는다(SRS DOC-010).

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

## 38.1 [PROJECT-DECISION · v3.0] 평가 지표와 모델 선택 기준

ROC-AUC 하나로는 채택 근거가 부족하다(멘토링 11/13 · 11/17). 다음을 함께 보고 **무엇을 종합해 골랐는지** 적는다.

| 지표 | 보는 이유 |
|---|---|
| ROC-AUC | 이탈할 고객을 안 할 고객보다 위에 놓는 **순서**의 품질. 대상 고르기가 순위 기반이라 1차 기준 |
| 혼동행렬(운영 임계값) · Precision · Recall · F1 | F1 은 한 값으로 압축된다 — 혼동행렬을 펼쳐 무엇을 맞히고 틀렸는지 본다 |
| 상위 k% 리프트 · 포착률(10 · 20 · 30%) | 위험 점수가 높은 고객부터 골랐을 때 이탈 고객을 얼마나 잡는지 — 예산이 대상 수를 제한하는 운영 조건과 같다 |
| 확률 분포 · 보정(Brier · ECE · 신뢰도 그림) | 점수가 한쪽에 몰리는지, 확률을 그대로 믿을 수 있는지 |
| 고객군별 위 지표(§38.2) | 어디서 잘 맞고 어디서 안 맞는지 |

**선택 규칙**
- 튜닝 · 선택은 **시간 순서 검증**(§43.1)으로 한다. Test · Final Holdout 은 쓰지 않는다.
- 1차 기준과 보조 확인 규칙은 GATE 3 전에 결정 기록(DR)으로 고정한다. 기본값: 1차 = 시간 순서 검증 ROC-AUC, 보조 = 상위 20% 리프트 · 보정. 1차 1위가 보조 지표에서 크게 뒤지면 그 사실과 판단을 기록한다.
- **CLI 요약 · 결과 파일 · 대시보드 · 보고서는 선택에 쓴 점수와 기준을 같은 자리에 보여준다.** 무작위 교차검증 점수만 보이는데 다른 점수로 고르면 오류처럼 읽힌다(멘토링 11/17 — 랜덤 포레스트 점수가 더 높게 보이는데 XGBoost 가 선택된 사례).

## 38.2 [PROJECT-DECISION · v3.0] 고객군별 모델 성능과 적용 범위

- 관측 가능한 고객군(§35.1 등급 · AI 세그먼트 §20)마다 §38.1 지표를 나란히 낸다.
- 성능이 낮은 고객군은 숨기지 않고 보고한다. 현업처럼 **모델이 잘 맞는 고객군에만 모델을 적용하고 나머지는 규칙으로 운영**하는 선택지를 둔다 — 이 판단은 검증 데이터로만 하고 Test 결과를 보고 바꾸지 않는다. 혼합 전략(§61.1)과 연결된다.

---

# 39. Class Imbalance

다음 중 최소 하나:

- SMOTE
- `class_weight`
- Focal Loss

정확한 방식:

**[v3.0 확정]** `class_weight`(balanced · balanced_subsample), 규칙 기준선은 F1 최대 임계 — DR-215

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

**[v3.0 확정 — §43.1]** 고정 비율이 아니라 기준일과 라벨 창으로 나누는 시간 분할

원칙:

- 동일 고객의 미래 정보 Leakage 방지
- Feature Cutoff 이후 Event 사용 금지
- Churn Label 기간과 Feature Window 분리
- ML/DL 동일 Test Population

Temporal Split 을 쓴다(§43.1).

## 43.1 [PROJECT-DECISION · v3.0] 시간 분할과 반복 검증

고객 행동은 시간 순서로 쌓이므로 무작위 분할만으로 검증하지 않는다(멘토링 11/17 — 시간 가정 · 시계열 학습 전략).

| 구분 | 데이터 | 쓰임 |
|---|---|---|
| Train | 기준일 t1 의 Feature(그 전 이벤트만) · 탐색 실험 무처치군의 42일 라벨 | 학습 |
| Validation | 앞 기준일 t_prior 로 학습 → t1 로 평가하는 **시간 순서 검증** | 튜닝 · 모델 선택(§38.1) |
| Test | 기준일 t2 의 Feature · 무처치 분기 42일 라벨 — 학습 · 선택에 쓰지 않은 미래 시점, **최종 모델의 학습 표본(t1 · t_prior)에 든 고객은 뺀다** | 1회 평가 · 과제 Test AUC (GATE 3 동결 뒤) |
| Final Holdout | 별도 seed 고객(§85) | GATE 4 최종 1회 |

- **고객 분리 — SRS SPLIT-001 을 유지한다.** t2 평가 대상 중 t1 학습(탐색 실험 무처치군) · t_prior 학습에 쓴 고객은 과제 Test 에서 뺀다. 같은 고객을 넣은 t2 평가는 **기존 고객의 미래 시점 평가**(DR-179)로 이름을 따로 붙여 함께 싣되 과제 Test AUC 판정에는 쓰지 않는다.
  - 고객 분리 Test 는 t1 탐색 실험 대상(t1 Eligible)이 아니던 고객이 중심이라 모집단 구성이 다르다 — 고객 수 · 등급 분포를 함께 적는다.
  - 표본이 작아 AUC 를 낼 수 없으면 판정 불가로 두고 사유를 적는다. 고객이 겹치는 평가로 대신하지 않는다.
- 같은 시점 데이터의 무작위 교차검증 점수는 낙관적이다 — 과제 요구(5-Fold)로 함께 싣되 선택 근거로 쓰지 않는다.
- **여러 기준일 반복 검증(rolling origin):** 사전 기간 안에서 기준일을 여러 번 옮겨 같은 절차를 반복하고, 기준일에 따라 성능이 얼마나 흔들리는지 보고한다. 시계열 학습 전략을 조사한 결과와 채택 이유를 결정 기록으로 남긴다.
- 기간 길이 · 라벨 창은 `experiment_config` 가 정본이다.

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

## 46.1 [PROJECT-DECISION · v3.0] Uplift 학습기 비교 이유

왜 이 학습기들을 비교했는지 설명한다(멘토링 11/17).

- S-learner(기준선): 처치를 Feature 하나로 넣는 가장 단순한 방법. 처치 효과가 작으면 모델이 처치 변수를 덜 써서 효과를 0 쪽으로 줄이는 경향이 있어 비교 기준으로 둔다.
- T-learner: 처치군 · 대조군을 따로 학습해 차이를 본다. 구조가 단순해 설명이 쉽다.
- X-learner: 군 크기가 다를 때(이 실험은 무처치 50% · 처치 4종 각 12.5%) 큰 군의 정보를 작은 군 추정에 빌려 쓰도록 설계된 방법이다.
- 선택은 Validation Qini 로 하고, 고른 이유와 점수를 §38.1 과 같은 방식으로 표시한다.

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

## 52.1 [PROJECT-DECISION · v3.0] 예산 근거

"왜 이 예산인가"를 설명한다(멘토링 11/13). 현업은 리텐션 예산을 고객당 단가나 매출 대비 비율로 비교적 단순하게 잡는다(멘토링 11/17).

- 기준 예산 = **C_rule** — 규칙 기반 캠페인(S1)이 같은 시점에 대상으로 잡은 고객에게 쓰겠다고 계획한 돈(쿠폰 전량 사용 가정, DR-170). AI 전략은 이 돈을 넘겨 쓸 수 없다.
- 같은 예산을 **고객당 단가**(C_rule ÷ 규칙 대상 고객 수)와 **매출 대비 비율**(C_rule ÷ 같은 기간 매출)로도 표시해 현업 기준과 비교할 수 있게 한다.
- 예산이 실제로 묶이는 구간까지 What-if 로 본다 — 구속 예산 비율은 결과를 보기 전에 고정했다(#274).
- 시간(인력) 비용은 금액으로 1대1 환산하기 어려워 넣지 않는다(§64).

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

**[v3.0 확정 표기]** 마지막 구매 후 28~90일 · 주문 2회 이상 고객에게 T3(7,000원 쿠폰), 마지막 구매가 오래된 순서. GATE 2 에서 잠근다(SRS BASE-003 · DR-145).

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

S6
Rule + AI (v3.0, §61.1)
```

각 단계의 Business Result를 비교한다.

중요:

> AI 기능이 추가될수록 ROI가 반드시 증가한다고 가정하지 않는다.

## 61.1 [PROJECT-DECISION · v3.0] S6 — 규칙 + AI 혼합 전략

현업은 문자 · 혜택 발송을 대부분 규칙으로 운영한다. AI 는 학습 · 예측 · 검증 · 운영 비용이 들어 ROI 가 안 나오는 경우가 있기 때문이다. 그래도 규칙으로 표현하기 어려운 고객 행동이 있어 AI 를 섞는다(멘토링 11/17). **간단히 정할 수 있는 규칙은 유지하고, 규칙이 정하기 어려운 판단만 AI 가 한다.**

```text
S6  Rule + AI
규칙(S1)이 대상 고객을 정한다
→ AI 가 고객별로 처치 종류(T1~T4)를 고른다
예산 상한 = C_rule (§52.1)
```

- 형태는 결과를 보기 전에 정해 둔 두 안(#274 D-1 · D-2) 가운데 **실제 캠페인 운영 형태**를 기준으로 고른 D-1 이다. 규칙과 같은 고객 · 같은 예산이라 "AI 가 무엇을 바꿨는가"가 그대로 보인다.
- 규칙 밖 고객을 AI 가 맡는 확장(멘토링 제안)은 C_rule 이 규칙 대상에 모두 배정돼 남는 예산이 없다. 그래서 S6 에서 아낀 예산을 규칙 밖 고객에게 쓰는 What-if 로만 본다.
- 비교 질문: 규칙만(S1) · AI만(S4 · S5) · 규칙 + AI(S6) 가운데 같은 예산에서 어느 쪽 증분이익이 큰가. 현업은 이익이 큰 쪽을 고른다(멘토링 11/17).
- 평가: 먼저 What-if 기대값으로 내고, GATE 3 전에 같은 시뮬레이터 분기로 실측한다. 분기를 더할 때는 분기 프로토콜 · 결과 파일 · S8 연결 키를 시뮬 팀과 맞춘다.
- **분기 실측 완료는 GATE 3 동결 조건이다**(SRS GATE 3 · AT-STR-01). 실측 전에는 S6 값을 모든 표 · 화면에 "What-if 기대값(모델 예측)"으로 표시하고, S1~S5 실측값과 같은 열에 섞지 않는다.
- 이름 주의: 전략 S0~S6 과 AI 세그먼트 S1~S6(§20)은 다른 것이다.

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

**[v3.0 확정]** 금액으로 계산할 수 있는 비용만 넣는다(멘토링 11/17).

| 항목 | 이번 프로젝트 값 | 이유 |
|---|---|---|
| 개발 인력 · 시간 | 넣지 않음 | 시간과 돈은 1대1 로 환산하기 어렵다 |
| 학습 · 추론 · 모니터링 컴퓨팅 | **0원 가정** | 팀원 로컬 PC 에서 실행한다. 기업은 서버를 써야 해 0원이 아니다 — 한계로 적고, 서버 비용을 넣었을 때 결과가 어떻게 바뀌는지 민감도 표로 보인다 |
| 마케팅 비용(쿠폰 할인 · 배송비 지원 · 메시지) | 측정값 | Economic Rule(§62) |
| LLM 에이전트 호출(§67.1) | 호출당 실제 과금 × 호출 수 | 실제로 돈이 나가는 비용. 전략 실행에는 쓰지 않으므로 전략 ROI 와 따로 "분석 운영비"로 적는다 |

- AI Investment Cost 가 0원 가정이라 위 AI ROI 식은 분모가 0 이 된다. 그래서 전략 비교의 대표 ROI 는 **증분 마케팅 ROI**(S1 대비 증분이익 ÷ S1 대비 추가 마케팅비, SRS ROI-005)로 내고, AI Net Incremental Value 는 증분이익과 같다.
- 서버 비용 민감도: 월 서버 비용을 몇 단계로 가정해 AI Net Incremental Value 와 AI ROI 를 함께 보인다.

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

~~최종 판단은 Incremental Profit과 AI ROI까지 포함한다.~~

**[v3.0 확정]** 최종 판단은 **Incremental Profit 과 증분 마케팅 ROI**(§64, SRS ROI-005)로 한다.

- 추가 마케팅비 ≤ 0 이면 ROI 는 계산 불가로 두고, 사유와 구분(S1 보다 적거나 같은 비용으로 이익 증가 / 비용 절감 · 이익 감소)을 적는다. 증분이익과 추가 마케팅비는 늘 함께 싣는다.
- AI ROI(AI 투자비가 분모)는 로컬 컴퓨팅 0원 가정에서 계산되지 않는다. 서버 비용을 양수로 가정한 민감도 표에서만 **"AI ROI(서버 비용 가정)"** 으로 따로 표시한다(§64).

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
- AI ROI — **[v3.0]** 대표 ROI 는 증분 마케팅 ROI 다. AI ROI 는 서버 비용 민감도에서만 "AI ROI(서버 비용 가정)"으로 낸다(§65)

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

v3.0 추가(§38.1 · §38.2):

- Confusion Matrix(운영 임계값)
- Top-k Lift · Capture Rate (10 · 20 · 30%)
- Probability Distribution · Calibration (Brier · ECE)
- 고객군별 위 지표
- 선택 기준과 선택에 쓴 점수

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

## 67.1 [PROJECT-DECISION · v3.0] 대시보드 분석 에이전트

차별화 지점이다. 지금 만든 기능을 **에이전트가 불러 쓰는 도구(tool)** 로 등록하고, 별도 챗봇이 아니라 대시보드 안에 붙인다(멘토링 11/17). 고객이 어떤 사람인지 한눈에 알기 어려울 때 고객 특성을 텍스트로 정리해 보여주는 데서 시작한다.

| 도구 | 하는 일 | 읽는 것 |
|---|---|---|
| 고객 조회 | 고객 1명의 관측 특성 · 이탈 확률 · 처치 효과 추정 · 가치 · 세그먼트 · 추천 처치 | 고객별 점수 · Target List(`results/`) |
| 세그먼트 요약 | 세그먼트별 규모 · 평균 점수 · 권장 전략 | `segments` |
| 전략 비교 | 같은 예산에서 전략별 증분이익 · 마케팅비 · ROI | `strategy_comparison` |
| 예산 What-if | 미리 계산한 예산 격자의 값 | `strategy_comparison` What-if |
| 모델 선택 근거 | 고른 모델 · 기준 · 점수(§38.1) | `churn_eval` · `uplift_eval` |

- 에이전트는 질문에 맞는 도구를 스스로 골라 실행하고, 결과를 **근거 수치와 함께 텍스트로** 정리한다. 수치는 도구가 돌려준 값만 쓴다 — 새 지표를 계산하지 않는다(SRS DB-012 · DB-014).
- **읽기 전용이다.** 쿠폰 발송 · 설정 변경 같은 행동은 하지 않는다. 추천만 하고 결정은 사람이 한다.
- 숨은 데이터 · 시뮬레이터 내부는 도구 입력에 넣지 않는다(§21.1).
- API 키가 없거나 호출이 실패하면 "에이전트 미설정 · 호출 실패"를 그대로 표시한다. 빈 답이나 추측을 내지 않는다.
- 호출 비용을 기록하고 §64 의 "분석 운영비"로 따로 적는다.
- 범위: 최종 발표 시연용 MVP. 자율 실행(스케줄 · 자동 발송)은 하지 않는다.

## 67.2 [PROJECT-DECISION · v3.0] 의사결정 화면 — 전략을 쓰면 고객이 어떻게 달라지는가

의사결정권자에게는 기술 세부보다 **화면에서 어떤 변화가 있었고 무슨 결정을 내릴 수 있는지**를 보여준다. 대시보드를 보여주는 이유는 어떤 고객들이 넘어갔는지 한눈에 확인할 수 있기 때문이다(멘토링 11/17).

- 같은 예산에서 규칙(S1) · AI(S4 · S5) · 혼합(S6)을 썼을 때 세그먼트별 재구매 · 이탈 고객 수가 무처치(S0) 대비 어떻게 달라졌는지 한 화면에 보인다.
- 화면 첫 줄에 "결정할 것"(예: 이 예산이면 어떤 전략을 쓸 것인가)과 근거 수치를 적는다.
- S6 분기 실측 전에는 S6 을 "What-if 기대값"으로 구분해 보이고 실측 전략과 같은 막대 · 열에 섞지 않는다(§61.1).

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

**[v3.0]** `AI ROI < Rule Baseline` 은 **S1 대비 증분이익 < 0** 으로 판정한다. AI ROI 는 로컬 컴퓨팅 0원 가정에서 계산되지 않는다(§64 · §65).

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

## Risk 11. 결과가 나쁠 때 원인을 가리지 못함 [v3.0]

모델 성능이 기대보다 낮을 때 원인이 모델일 수도, 입력 데이터일 수도 있다(멘토링 11/17).

**Mitigation — 원인 구분 절차**

1. 시스템 팀 점검(모델 쪽): 규칙 · 로지스틱 기준선 대비 차이, 시간 순서 검증과 무작위 교차검증의 차이, 누수 점검(§43), 고객군별 성능(§38.2), 기준일 반복 검증의 흔들림(§43.1)
2. 공유 계약 점검(데이터 쪽): 스키마 · 데이터 품질 보고, 공개 realism 지표, 라벨 비율이 참고 자료 범위 안인지(§28.1 · §35.1)
3. 데이터 쪽이 의심되면 시스템 팀은 **정의 수준의 질문**만 이슈로 보낸다(AI 수치를 담지 않는다). 시뮬 팀은 설계 의도와 대조하고, 결함이면 FREEZE-003(판 올림 → 데이터 재생성 → 기준 실행부터 재실행)을 따른다. 성능을 올리려고 데이터를 고치지 않는다(Risk 1 · 3).

이 절차가 두 팀으로 나눈 이유의 실제 모습이다. 데이터를 만든 쪽과 모델을 만든 쪽이 분리돼 있어야 결과를 보고 데이터를 고치는 일을 막으면서, 데이터 결함은 절차로 고칠 수 있다.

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

**[v3.0] 동결 조건(SRS GATE 3):** 모델 선택 기준 결정 기록(§38.1) · S6 형태와 분기 실측 완료(§61.1) · Final Holdout(GATE 4)에 쓸 모델 · 정책과 seed 고정. 과제 Test(§43.1) 1회 평가는 동결 **뒤**에 한다.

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

## v3.0 추가 (멘토링 반영)

- [ ] 모델 선택 기준 DR · CLI / 결과 파일 / 대시보드 / 보고서의 선택 점수 표시 일치 (§38.1)
- [ ] 혼동행렬 · 상위 리프트 · 확률 분포 · 보정 · 고객군별 지표 (§38.1 · §38.2)
- [ ] 시간 분할 표 · 기준일 반복 검증 (§43.1)
- [ ] EDA (§35.1) · 고객 정의 근거 (§17.1) · 이탈 기준 근거 (§28.1)
- [ ] 예산 근거 표기 (§52.1) · AI 비용 가정과 서버 비용 민감도 (§64)
- [ ] 혼합 전략 S6 결과 (§61.1)
- [ ] 분석 에이전트 MVP (§67.1) · 고객 변화 화면 (§67.2)
- [ ] 원인 구분 절차 문서 (§80 Risk 11)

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

**[v3.0]** 최종 평가표의 정본은 **SRS STR-003** 이고 열 · 행이 같다. v2 의 마지막 열 `AI ROI` 를 증분 마케팅 ROI 로 바꾸고 S6 행을 더했다(§65 · §61.1).

| Strategy | Churn | Retention | Repurchase | Revenue | Marketing Cost | Contribution Profit | Incremental Profit | 증분 마케팅 ROI |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| No Action | | | | | | | | |
| Rule Based | | | | | | | | |
| Churn AI | | | | | | | | |
| Churn + Uplift | | | | | | | | |
| + CLV | | | | | | | | |
| Full AI + Budget | | | | | | | | |
| Rule + AI (S6) | | | | | | | | |

- 증분 마케팅 ROI = S1 대비 증분이익 ÷ S1 대비 추가 마케팅비(§64, SRS ROI-005). 추가 마케팅비 ≤ 0 이면 계산 불가로 두고 사유와 구분을 적는다(§65) — 빈칸이나 0 으로 두지 않는다.
- AI ROI 는 이 표에 넣지 않는다. 서버 비용을 가정한 민감도 표에 **"AI ROI(서버 비용 가정)"** 으로 따로 싣는다(§64, SRS ROI-007).
- S6 은 분기 실측 전에는 "What-if 기대값" 행으로 구분해 싣고 실측 행과 섞지 않는다(§61.1). 분기 실측 완료는 GATE 3 동결 조건이다(§84).

---

# 93. Final Demo Narrative

## [PROJECT-DECISION · v3.0] 상황 → 문제 → 해결 → 실험 결과

기능 나열이 아니라 **이야기**로 발표한다(멘토링 11/17). 실험을 보여줄 때마다 "어떤 문제를 풀려고 무엇을 실행했는지"를 먼저 말한다.

### 1. 상황 — 어떤 회사를 가정했나

> 반복구매형 장보기 커머스. 고객 유치는 꾸준한데 일부 고객의 구매 간격이 늘어나며 이탈한다. (§5.4)

### 2. 데이터 — 고객을 어떻게 정의하고 만들었나

> 참고 자료 → 가정한 고객 유형 → 가상 고객 생성. 만든 데이터를 열어 본 결과(EDA): 전체 이탈률 · 등급별 이탈률 · 구매 간격. (§17.1 · §28.1 · §35.1)

### 3. 두 팀 구조 — 왜 나눴고 어떻게 실험했나

> 데이터를 만든 팀과 모델을 만든 팀을 나눠, 결과를 보고 데이터를 고치는 일을 막았다. 결과가 나쁠 때 원인을 가르는 절차. (§21.1 · §80 Risk 11)

### 4. 문제 — 지금 방식(규칙)의 한계

> 규칙은 "최근 N일 미구매 고객 전체"에게 같은 쿠폰을 보낸다. 싸고 설명하기 쉽지만, 쿠폰 없이도 돌아올 고객과 쿠폰에 반응하지 않는 고객에게도 돈을 쓴다.

### 5. 해결 — AI 가 더한 것

> 이탈 예측(누가 떠날까) → 쿠폰 효과 추정(누가 쿠폰에 반응할까) → 고객 가치(누가 중요한가) → 예산 배분. 모델을 왜 골랐는지: 평가 지표 · 선택 기준 · 고객군별 성능. (§38.1 · §38.2 · §46.1)

### 6. 실험 결과 — 같은 고객 · 같은 예산에서 무엇이 달라졌나

> 무작위 배정 실험(A/B)과 전략 비교 — 규칙만 · AI만 · 규칙 + AI 의 증분이익 · ROI. 규칙으로 다루기 어려운 부분에 AI 를 섞었을 때 무엇이 좋아졌는지 수치로. (§56~§65 · §61.1)

### 7. 의사결정 화면 — 무엇을 결정할 수 있나

> 대시보드에서 전략별 고객 변화와 예산 What-if, 에이전트의 고객 · 전략 요약. (§67.1 · §67.2)

### 8. 한계와 다음 단계

> 가상 데이터라는 전제, 로컬 학습 비용 0원 가정, 효과 크기 가정. 실제 운영으로 옮길 때 필요한 것.

측정해 보여줄 값 — **[v3.0]** 기본 지표와 서버 비용 민감도를 나눈다(§65). 기본 지표는 §92 최종 평가표(SRS STR-003)와 같다.

```text
기본 — 전략 비교(§92 · SRS STR-003)
  Retention
  Churn
  Repurchase
  Revenue
  Marketing Cost
  Incremental Profit
  증분 마케팅 ROI   (추가 마케팅비 ≤ 0 이면 계산 불가 + 구분)

민감도 — 서버 비용 가정(§64 · SRS ROI-007)
  AI Net Incremental Value
  AI ROI(서버 비용 가정)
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

## v3.0 (2026-11-23)

확정된 것:

```text
✅ Assignment Requirements
✅ 3-System Architecture · 파트 격리 (§21.1)
✅ Grocery Commerce Direction · 5 Product Categories
✅ Service/Customer Freeze Philosophy · GATE 1~4
✅ Churn → Uplift → CLV → Budget Flow
✅ Rule-based vs AI Experiment Structure · S1 규칙 (§60) · 혼합 전략 S6 (§61.1)
✅ Dashboard Framework — Next.js (§69)
✅ Train / Validation / Test 시간 분할 (§43.1)
✅ AI Cost Definition — 금액 비용만 · 로컬 학습 0원 가정 (§64)
✅ Final Holdout Philosophy
```

v2 의 TBD 가운데 구현 · 결정 기록으로 확정된 항목(값은 각 기록이 정본):

| v2 의 TBD | 확정 위치 |
|---|---|
| Product Economics | `config/economic_config.yaml` · DR-101 · DR-108 · DR-169 |
| Persona Distribution · Purchase Cycle | 시뮬 팀 결정 기록 — GATE 1 봉인 대상 |
| Final Churn Threshold | config 이탈 정의 — GATE 1 봉인 대상 (§28.1) |
| ML Models · Imbalance | DR-215 (§39) |
| DL Architecture | DR-218 |
| Uplift Models | DR-217 · §46.1 |
| CLV Method | DR-217 (12개월 CLV) |
| Optimization Algorithm | DR-145 |
| AI Cost Definition | §64 (v3.0) |

남은 것(마지막 개발 스프린트 ~12/03):

```text
GATE 1 봉인 → GATE 2 기준선 봉인 → GATE 3 모델 · 정책 동결 → GATE 4 최종 홀드아웃
모델 선택 기준 결정 기록 (§38.1) · 혼합 전략 S6 평가 (§61.1)
EDA · 근거 문서 (§17.1 · §28.1 · §35.1) · 분석 에이전트 (§67.1)
```
