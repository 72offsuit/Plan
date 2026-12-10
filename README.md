# Plan — 기획 문서 · 공통 규칙

팀 72offsuit 의 프로젝트 「AI ROI — 쿠폰, 누구에게 보내야 남을까」에서 **무엇을 만들지와 어떻게 일할지**를 적어 둔 저장소입니다.
코드는 없고 문서만 있습니다. 두 서비스 저장소([`AI_ROI`](https://github.com/72offsuit/AI_ROI) ·
[`Ecommerce_Service`](https://github.com/72offsuit/Ecommerce_Service))에 `Plan/` 경로의 서브모듈로 연결되어 있습니다.
프로젝트 전체 소개는 [조직 첫 화면](https://github.com/72offsuit)에 있습니다.

2026-12-10 에 공개로 전환했습니다(두 서비스 저장소도 공개입니다). 문서에 나오는 고객과 금액은 모두 가상 값입니다.

## 문서

| 경로 | 내용 |
|---|---|
| `AI_Retention_ROI_PRD_v2.md` | 제품 요구사항(PRD) — 지금 내용은 **v3.0**(산업체 멘토링 반영)입니다. 파일 이름은 연결을 유지하려고 그대로 둡니다 |
| `AI_Customer_Retention_ROI_SRS_v2.0.md` | 소프트웨어 요구사항 명세(SRS) — 지금 내용은 **v3.0** 입니다. 파일 이름은 그대로 둡니다 |
| `DESIGN.md` | 쇼핑몰과 대시보드가 함께 쓰는 디자인 기준(색 · 글자 · 모서리). 두 저장소가 이 파일에서 화면 값을 만듭니다 |
| `docs/GIT_WORKFLOW_CORE.md` | **조직 공통 git 규약** (불변 코어 · 에이전트 권한 · 서브모듈 정책) |
| `GIT_WORKFLOW_BOOTSTRAP.md` | 저장소별 워크플로우 문서를 생성하는 절차서 v1.0 (수정 금지) |

## git 작업

- 공통 규약은 `docs/GIT_WORKFLOW_CORE.md` 를 따릅니다.
- 저장소별 실측값(scope · 검증 명령 · CI job)은 각 서비스 저장소의 `docs/GIT_WORKFLOW.md` 에 있습니다.
- 이 저장소의 커밋은 두 서비스 저장소의 서브모듈 포인터에 영향을 줍니다. 포인터 갱신은 각 서비스 저장소에서 따로 합니다.
