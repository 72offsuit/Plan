---
version: alpha
name: Ecommerce & Codyssey Shared Design
description: 커머스와 분석 대시보드의 데스크톱 중심 공유 디자인 초안
colors:
  primary-hover: "#1957C2"
  primary: "#1B64DA"
  secondary: "#3182F6"
  promotion-ink: "#1957C2"
  brand-05: "#C9E2FF"
  brand-06: "#90C2FF"
  brand-07: "#64A8FF"
  brand-08: "#3182F6"
  brand-09: "#1957C2"
  accent: "#F04452"
  background: "#FFFFFF"
  surface: "{colors.background}"
  surface-muted: "#F2F4F6"
  surface-selected: "#E8F3FF"
  text: "#191F28"
  text-secondary: "#4E5968"
  text-muted: "#5F6B7A"
  on-primary: "{colors.background}"
  border: "#E5E8EB"
  border-control: "#7D8896"
  focus: "{colors.primary-hover}"
  disabled-background: "#E5E8EB"
  disabled-text: "#6B7684"
  success: "#166534"
  success-surface: "#F0FDF4"
  warning: "#854D0E"
  warning-surface: "#FEFCE8"
  error: "#B91C1C"
  error-surface: "#FEF2F2"
  info: "{colors.primary}"
  info-surface: "{colors.surface-selected}"
typography:
  body-md:
    fontFamily: Pretendard
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  headline-lg:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 2rem
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.02em
  headline-md:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 1.5rem
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 1.25rem
    fontWeight: 600
    lineHeight: 1.4
  body-sm:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 0.875rem
    fontWeight: 600
    lineHeight: 1.4
  caption:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.5
  price:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.4
    fontFeature: '"tnum"'
  metric:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 2rem
    fontWeight: 700
    lineHeight: 1.2
    fontFeature: '"tnum"'
  table-number:
    fontFamily: "{typography.body-md.fontFamily}"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: '"tnum"'
spacing:
  none: 0px
  xs: 4px
  sm: 8px
  md: 12px
  base: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  page-gutter: "{spacing.xl}"
  grid-gap: "{spacing.lg}"
  commerce-max: 1200px
  dashboard-max: 1440px
  dashboard-sidebar: 224px
  product-min: 220px
  control-sm: 36px
  control-md: 44px
  control-lg: 48px
rounded:
  none: 0px
  sm: 8px
  md: 12px
  lg: 20px
  full: 9999px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    height: "{spacing.control-md}"
    padding: "{spacing.base}"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  button-primary-pressed:
    backgroundColor: "{colors.primary-hover}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    height: "{spacing.control-md}"
    padding: "{spacing.base}"
  button-secondary-hover:
    backgroundColor: "{colors.surface-selected}"
  button-disabled:
    backgroundColor: "{colors.disabled-background}"
    textColor: "{colors.disabled-text}"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    height: "{spacing.control-md}"
    padding: "{spacing.md}"
  chip-selected:
    backgroundColor: "{colors.surface-selected}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  product-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
  metric-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  dialog:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
---

# 커머스·Codyssey 공유 디자인 시스템

## Overview

반복 구매형 장보기 커머스와 해당 서비스의 데이터를 확인하는 Codyssey 대시보드에 적용하는 디자인 기준입니다. 커머스에서는 상품 탐색과 가격 비교, 대시보드에서는 수치 비교와 상태 판독을 우선합니다. 흰 바탕 위에 상품 이미지와 정보를 놓고, 파란색 동작과 제한적인 빨간색 강조로 두 화면의 정체성을 연결합니다.

### 문서 상태와 적용 범위

- 사용자 확정: 지정한 10색 팔레트, Pretendard, 데스크톱 중심의 적절한 반응형, 별도 모바일 뷰 제외, 라이트·다크 모드 전환 제외.
- 초안에서 구체화한 제안: 라이트 테마 고정, 색상 역할과 보조색, 글자 크기·간격·형태, 콘텐츠 너비, 컴포넌트 상태. 사용자 확인으로 조정할 수 있습니다.
- 자동 OS 테마 전환도 적용하지 않는 단일 라이트 화면을 기준으로 합니다. 모바일 전용 내비게이션·화면 설계는 범위에 포함하지 않습니다.
- 공유 대상은 시각적 의미와 UI 규칙입니다. 두 저장소의 런타임, UI 코드, 상품·쿠폰·주문 계약을 통합한다는 뜻은 아닙니다.
- 서비스명, 로고, 최종 상품 이미지, 대시보드 실제 기능·차트 팔레트는 후속 결정입니다.

### 정본과 구현 경계

디자인 정본은 `Plan` 저장소 루트의 `DESIGN.md`이며, 각 서비스에서는 `Plan/DESIGN.md` 경로로 참조합니다. 상단 YAML은 수치와 토큰의 기준이고 본문은 사용 조건입니다. 동일한 값을 UI마다 새로 정의하지 않고, 구현 시 토큰을 한 곳에서 스타일로 연결합니다. 그림자·모션처럼 YAML 표준 그룹에 없는 규칙은 해당 본문을 기준으로 합니다.

두 서비스는 `Plan` 서브모듈을 통해 같은 문서를 참조하고, 각 저장소가 가리키는 `Plan` 커밋 SHA로 적용 버전을 확인합니다. 공유 토큰·UI 코드의 배포 여부는 대시보드 스택 확인 후 정합니다. Vault에는 결정 근거와 정본 링크를 남기는 방식으로 관리하며 디자인 값 전체를 별도 정본으로 복제하지 않습니다.

현재 `Ecommerce_Service` 앱의 초기 Geist 글꼴, Arial 본문 설정, OS 다크 모드 스타일은 이 문서 기준과 다릅니다. 이 문서는 목표 디자인이며, 문서 생성만으로 앱에 적용되거나 검증된 것은 아닙니다. UI 적용 작업에서는 Pretendard 로딩·한국어 문서 언어·단일 라이트 스타일을 함께 반영합니다.

## Colors

### 팔레트 역할

2026-12-08 에 보라 · 핑크 팔레트를 파랑 · 회색 팔레트로 바꿨습니다(리드 결정 — 발표 자료와 같은 색 체계). 브랜드 색은 `primary-hover`, `primary`, `secondary`, `promotion-ink`, `brand-05`부터 `brand-09`, `accent`입니다. `brand-05`에서 `brand-09`는 옅은 파랑에서 짙은 파랑으로 가는 단계이고, `secondary`(#3182F6)는 글자가 아닌 그림 · 로고 · 큰 면에 쓰는 밝은 파랑입니다. 전체를 한 화면에 같은 비중으로 배치하지 않습니다.

| 토큰 | 역할 | 사용 조건 |
| --- | --- | --- |
| `primary` | 주요 동작, 선택, 링크 | 결제 진행·필터 적용 등 각 작업 영역의 대표 동작 |
| `primary-hover` | 주요 동작 호버·누름 | 기본보다 더 짙은 동작 피드백 |
| `secondary` | 보조 브랜드 강조 | 주요 동작과 경쟁하지 않는 선택적 강조. 흰 바탕의 작은 글자와 흰 글자 버튼에는 사용하지 않음(대비 3.71:1) |
| `promotion-ink` | 혜택·할인 문구 | 흰 바탕의 작은 글자에도 사용하는 진한 강조색 |
| `accent` | 빨강 포인트 | 장식, 강조선, 작은 마크. 본문·작은 가격·흰 글자 버튼에는 사용하지 않음 |
| `brand-05` … `brand-09` | 확장 브랜드 색 | 캠페인 등 별도 시각 검토가 있는 경우만 사용 |
| `background`, `surface`, `surface-muted` | 페이지·콘텐츠·보조 영역 | 커머스는 흰 바탕, 대시보드 작업 영역은 옅은 회색 바탕 가능 |
| `surface-selected` | 선택 영역 | `primary` 글자·선택 표시와 함께 사용 |
| `text`, `text-secondary`, `text-muted` | 본문·보조 정보·메타 정보 | 최종 가격과 핵심 지표는 `text` |
| `border` | 비상호작용 구분선 | 표 행과 컨테이너 구분. 입력 가능 여부를 이 색만으로 표시하지 않음 |
| `border-control` | 입력·선택 컨트롤 경계 | 흰 바탕에서 조작 영역을 구별해야 할 때 |
| `success`, `warning`, `error`, `info` | 의미 있는 상태 | 각각 대응하는 `*-surface` 위의 글자·아이콘과 상태명 |

중성색, 옅은 파란색 배경, 성공·경고·오류 색은 가독성과 상태 구분을 위한 보조색 제안입니다. 브랜드 팔레트를 대체하지 않습니다. 빨강 포인트(`accent`)를 오류, 파란색을 성공으로 임의 대응하지 않습니다.

### 대비와 상태 구분

일반 텍스트는 배경 대비 4.5:1 이상, 큰 글자와 필요한 컨트롤 경계·상태 표시는 3:1 이상을 기준으로 합니다. 큰 글자는 24px 이상 또는 굵은 18.67px 이상입니다. 작은 혜택 문구에 큰 글자 기준을 적용하지 않습니다.

흰색과의 계산 대비는 `primary` 5.41:1, `primary-hover` 6.60:1, `secondary` 3.71:1, `accent` 3.71:1입니다. 따라서 `accent`·`secondary` 위의 흰 작은 글자와 흰 바탕의 `accent`·`secondary` 작은 글자는 허용하지 않습니다. `primary` 글자는 `surface-selected` 위에서 4.82:1, `surface-muted` 위에서 4.91:1이고, `text-muted`는 흰색에서 5.43:1, `surface-muted`에서 4.92:1입니다. `border-control`은 흰색과 3.60:1입니다. `text-muted`는 흰색 또는 `surface-muted`에만 사용하고 색이 있는 배경에서는 해당 상태 글자색을 사용합니다.

포커스는 `focus` 색의 2px 외곽선과 2px 간격으로 표시합니다. 주색 버튼에도 흰 간격을 두어 경계를 분리합니다. 오류는 문구·아이콘, 선택은 체크·윤곽, 차트는 레이블·선 모양을 병행합니다. 색상만으로 의미를 전달하지 않습니다.

## Typography

본문·제목·가격·표·버튼 모두 Pretendard를 사용합니다. 대체 글꼴 순서는 `Pretendard, -apple-system, BlinkMacSystemFont, system-ui, sans-serif`입니다. 실제 UI 적용 시 공식 배포본의 버전을 고정하고 웹폰트 로딩 실패 시에도 한국어와 숫자가 표시되도록 합니다.

기본 브라우저 글자 크기를 강제로 축소하지 않습니다. YAML의 rem 값은 기본 16px 기준이며 사용자 확대 설정을 존중합니다.

| 토큰 | 적용 |
| --- | --- |
| `headline-lg` | 페이지 제목 |
| `headline-md` | 상품 묶음·분석 섹션 제목 |
| `headline-sm` | 주문 요약·패널 제목 |
| `body-md` | 상품명, 설명, 입력값 |
| `body-sm` | 표 본문, 보조 설명 |
| `label-md` | 버튼, 입력 레이블, 필터 |
| `caption` | 보조 배지, 날짜 등 부가 정보. 필수 오류 안내에는 사용하지 않음 |
| `price` | 상품 현재 가격, 주문 금액 |
| `metric` | 대시보드 핵심 지표 |
| `table-number` | 비교하는 금액·수량·비율 열 |

일반 문구와 제목은 왼쪽 정렬하고, 금액·수량 열은 오른쪽 정렬합니다. 수치는 동일 자릿수 폭을 사용하며 `12,900원`, `24.8%`처럼 단위를 명시합니다. 소수 자릿수·반올림·할인 계산은 도메인 규칙으로 정하고 디자인에서 새로 계산하지 않습니다.

상품 목록 이름은 최대 두 줄로 표시할 수 있지만 상세 화면에서는 전체 이름을 제공합니다. 오류·도움말·최종 결제 금액은 말줄임하지 않습니다. 이전 가격을 표시할 때는 작은 취소선 가격으로 낮추고 현재 가격과 혜택을 구별합니다.

## Layout

### 공통 배치

검토 기준 뷰포트는 데스크톱 1024px, 1280px, 1440px, 1920px입니다. 콘텐츠 너비는 창 크기에 따라 줄어들고 최대 너비에서 중앙 정렬합니다. 좌우 기본 여백은 `page-gutter`, 1024px 미만에서는 `base`를 사용합니다.

간격은 4px 단위의 YAML 척도를 사용합니다. 레이블과 입력은 `sm`, 관련 요소는 `base`, 그리드와 패널 내부는 `lg`, 큰 묶음은 `xl`, 커머스 섹션 사이는 `2xl` 또는 `3xl`을 사용합니다. 동일한 관계에 화면마다 다른 여백을 추가하지 않습니다.

### 커머스

- 최대 콘텐츠 너비는 `commerce-max`입니다. 헤더의 검색 영역·카테고리와 본문 그리드의 좌우 정렬선을 맞춥니다.
- 검색과 상품 탐색을 상단의 중심 기능으로 두고, 배너를 도입하더라도 상품 접근을 밀어내는 화면 전체 높이를 사용하지 않습니다.
- 상품 그리드는 `product-min`을 최소 목표 너비로 삼아 가용 폭에 맞춰 열 수를 줄입니다. 최대 4열, 간격은 `grid-gap`입니다. 화면 너비보다 컨테이너의 실제 가용 폭으로 열 수를 결정합니다.
- 장바구니·주문 요약은 공간이 충분하면 목록과 요약의 두 열로, 각 열의 내용을 읽기 어려워지면 위아래 순서로 배치합니다. 별도 주문 화면의 필요 여부는 기능 설계에서 결정합니다.

### 대시보드

- 최대 전체 레이아웃 너비는 `dashboard-max`입니다. 좌측 탐색이 필요할 때는 `dashboard-sidebar`를 사용하고 본문은 남은 공간을 채웁니다.
- 페이지 제목·기간 필터·요약 지표·표 또는 차트 순서로 정보를 배치합니다. 실제 지표와 필터 기능은 후속 대시보드 설계에서 정합니다.
- 요약 지표는 가용 폭에 따라 4열·2열·1열로 줄이고, 상품 이미지 비율이나 커머스 섹션의 넓은 간격을 강제하지 않습니다.
- 긴 표는 해당 영역에서 가로 스크롤합니다. 페이지 전체가 가로로 밀리거나 중요 열을 임의로 숨기지 않습니다.

### 좁은 창과 확대

모바일 전용 화면을 만들지는 않지만 좁은 데스크톱 창·브라우저 확대에서 겹침이나 조작 불가를 허용하지 않습니다. 필터는 줄바꿈하고, 다열 콘텐츠는 열 수를 줄이며, 대화상자는 가용 너비 안에 유지합니다. 상품 카드는 창이 최소 목표 너비보다 작으면 가용 폭까지 줄일 수 있습니다. 모바일 하단 탭·햄버거 메뉴는 이 문서에서 요구하지 않습니다.

## Elevation & Depth

상품 그리드는 이미지·여백·타이포그래피로 묶고 카드 전체에 그림자를 반복하지 않습니다. 대시보드 패널은 `surface`와 `border` 1px 선으로 주변과 구분합니다. 연관 정보에만 패널을 사용하고 모든 제목과 본문을 별도 상자로 나누지 않습니다.

떠 있는 팝오버는 `0 4px 16px rgb(0 0 0 / 0.08)`, 대화상자는 `0 12px 32px rgb(0 0 0 / 0.14)` 그림자를 사용합니다. 대화상자 배경막은 `rgb(0 0 0 / 0.40)`입니다. 이 세 값은 본문이 기준이며 구현 시 중앙 스타일 정의로 옮깁니다. 일반 카드에 이 그림자를 재사용하지 않습니다.

레이어 순서는 기본 콘텐츠 → 고정 헤더 → 팝오버 → 대화상자 배경막·본문 → 전역 알림입니다. 팝오버가 스크롤 컨테이너에 잘리지 않고, 고정 요소가 키보드 포커스를 가리지 않도록 구현 시 확인합니다.

## Shapes

| 토큰 | 용도 |
| --- | --- |
| `none` | 표·행 |
| `sm` | 체크박스, 상품 이미지 모서리 |
| `md` | 버튼, 입력, 검색 필드 |
| `lg` | 상품 카드의 바깥 틀, 지표 패널, 대화상자 |
| `full` | 선택 칩, 작은 상태 배지 |

2026-12-08 에 `sm`·`md`·`lg`를 4·8·12px에서 8·12·20px로 키우고, 상품 카드의 바깥 틀을 `none`에서 `lg`로 옮겼습니다. 상품 이미지(`sm`)와 UI 컨테이너의 모서리를 구별합니다. 모든 버튼을 캡슐 형태로 만들지 않습니다. 아이콘은 20px을 기본으로, 밀도 높은 표의 보조 조작은 16px을 사용합니다. 동일한 선 스타일의 아이콘 모음을 사용하되 라이브러리는 구현 단계에서 정합니다. 아이콘만 있는 버튼에도 접근 가능한 이름을 제공합니다.

## Components

### 공통 동작과 상태

기본 조작 높이는 `control-md`, 구매 진행처럼 강조할 동작은 `control-lg`, 표 안의 보조 조작은 `control-sm`입니다. YAML의 버튼·입력 `padding`은 좌우 여백 기준이며 높이 안에서 세로 중앙 정렬합니다. 긴 문구나 글자 확대 시 고정 높이로 자르지 않고 높이를 늘립니다.

| 상태 | 표현·동작 |
| --- | --- |
| 기본 | 레이블과 경계로 조작 목적을 표시 |
| 호버 | 주요 버튼은 `primary-hover`, 보조 버튼은 `surface-selected` 배경 |
| 누름 | 주요 버튼은 `primary-hover` 유지와 안쪽 1px `on-primary` 선으로 호버와 구별 |
| 포커스 | Colors의 공통 외곽선 적용. 호버와 독립적으로 표시 |
| 비활성 | `button-disabled` 색 또는 대응 컨트롤 색, 실제 비활성 동작 적용. 필요한 이유는 주변 문구 제공 |
| 처리 중 | 너비를 유지하며 진행 아이콘과 진행 문구, 중복 실행 방지. 실제 처리가 있을 때만 표시 |
| 오류 | 입력·내용 가까이에 `error` 문구와 아이콘, 복구 방법 제공 |

색·경계 전환은 120ms ease-out을 기준으로 합니다. 반복적인 카드 부상·자동 배너 전환·장식 애니메이션은 기본값에 포함하지 않습니다. 감소된 모션 설정에서는 불필요한 전환을 제거합니다.

### 버튼·입력·선택·대화상자

- 주요 버튼은 `button-primary`, 보조 버튼은 `button-secondary`와 1px `primary` 경계선을 사용합니다. 상품 카드의 반복되는 담기는 보조 버튼으로 표현하고 주문 진행을 주요 버튼으로 강조합니다.
- 일반 삭제는 텍스트 버튼과 분명한 레이블로 표시합니다. 데이터 손실이 큰 삭제를 실제 도입하면 별도로 확인 흐름을 설계합니다.
- 입력은 외부 레이블과 1px `border-control` 선을 사용합니다. 플레이스홀더가 레이블을 대체하지 않습니다. 오류 상태는 `error` 선과 오류 문구를 함께 표시합니다.
- 체크박스·라디오는 미선택 시 `border-control`, 선택 시 `primary`와 `on-primary` 표시를 사용합니다. 선택 칩에도 체크 또는 분명한 선택 표시를 병행합니다.
- 대화상자는 제목·내용·동작을 읽는 순서로 구성하고, 내부에 포커스를 유지하며 닫힌 뒤 실행 위치로 돌려보냅니다. 키보드 닫기·스크롤·접근 가능한 이름을 제공합니다.

### 커머스 패턴

- 상품 카드는 이미지 → 상품명 → 현재 가격 → 조건이 있는 혜택 → 담기 순서입니다. 혜택은 실제 데이터가 있을 때만 표시합니다.
- 기본 상품 이미지는 4:5 비율, `rounded.sm`입니다. 자산에 따라 잘라내기를 조정하고 포장·상품 정보가 핵심이면 전체 이미지를 보존합니다. 실자산 사용 권한과 출처는 별도로 확인합니다.
- 수량 조절은 감소·현재 수량·증가를 한 묶음으로 배치합니다. 상·하한과 품절 조건은 도메인에서 받아 비활성 사유를 표시하고 디자인에서 정하지 않습니다.
- 쿠폰은 이름·혜택·적용 가능 여부·이유의 위계를 공유합니다. 선택 방식과 중첩·계산·사용 처리 정책은 후속 기능 계약입니다.
- 금액 요약은 상품 합계·할인·배송비·최종 금액을 구분하고, 최종 금액은 `price` 또는 `headline-md`로 강조합니다. 표시되는 항목은 실제 도입한 정책에 따릅니다.
- 모의 결제는 외부 결제 절차나 인위적 대기 애니메이션을 추가하지 않습니다. 완료 화면에는 완료 사실과 실제 주문 결과를 보여줍니다.

### 대시보드 패턴

- 지표 카드는 지표명 → 값·단위 → 기간·설명의 순서입니다. 값은 `metric`, 설명은 `body-sm`을 사용합니다.
- 변화율을 제공한다면 비교 기준 기간을 함께 표시합니다. 증가를 항상 성공색으로 표시하지 않고 지표의 개선 방향을 확인합니다.
- 표는 텍스트 왼쪽·수치 오른쪽 정렬, `body-sm`과 `table-number`, 기본 행 높이 44px을 사용하되 여러 줄은 높이를 늘립니다.
- 단일 계열 차트의 기본 강조는 `primary`입니다. 10개 브랜드색을 다중 계열에 그대로 배분하지 않습니다. 범주형·연속형·발산형 색 체계는 실제 차트 설계에서 결정하고 레이블·선 모양·데이터 표를 함께 검토합니다.
- 미수집·미관측 값은 `—`와 사유를 사용합니다. 관측하지 않은 기간을 0으로 표현하거나 없는 비교값을 생성하지 않습니다.

### 로딩·빈 상태·실패

이미지 로딩 영역은 크기를 유지하고 실제 데이터 요청이 있을 때만 스켈레톤을 사용합니다. 빈 장바구니·조회 결과 없음·조건에 맞는 데이터 없음은 서로 구별하여 다음 행동을 안내합니다. 실패 화면은 원인에 맞는 설명과 가능한 재시도 동작을 제공합니다. 성공 안내는 색이나 순간적인 토스트만으로 전달하지 않습니다.

## Do's and Don'ts

### 적용 원칙

- 같은 의미의 색·크기·상태는 토큰을 재사용합니다. 예외가 필요하면 공통 규칙 변경인지 화면 전용 패턴인지 먼저 구분합니다.
- 커머스의 상품·가격과 대시보드의 수치·기간이 장식보다 먼저 읽히게 합니다.
- 할인·오류·선택·증감은 색 이외의 문자와 형태를 병행합니다.
- 팔레트의 모든 색, 그라데이션, 그림자를 한 화면에 전시하지 않습니다.
- 차트 색과 거래 정책을 디자인 문서만으로 확정하지 않습니다.
- 토큰 변경 시 커머스와 대시보드 양쪽의 적용 버전과 영향받는 예시를 확인합니다.

### 후속 UI 적용 확인 기준

1. 같은 토큰으로 상품 카드와 지표 카드 예시를 나란히 비교하고 색·타이포그래피·정보 밀도를 확인합니다.
2. 기준 데스크톱 너비와 200% 확대에서 콘텐츠 겹침·잘림·조작 불가가 없는지 확인합니다.
3. Pretendard의 실제 로딩과 실패 시 대체 글꼴, 한국어 줄바꿈, 숫자 정렬을 확인합니다.
4. 키보드 포커스·선택·비활성·처리 중·오류·빈 상태와 실제 배경 대비를 확인합니다.
5. OS 테마와 무관하게 같은 라이트 화면이 표시되는지 확인합니다.

위 항목은 UI 구현 단계의 확인 기준입니다. 이 문서의 토큰 계산과 구조 검토만으로 실제 화면 검증이나 디자인 승인을 완료한 것으로 보지 않습니다.
