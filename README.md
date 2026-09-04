# Plan

72offsuit 서비스 저장소들이 공유하는 **기획 문서 · 공통 규약** 저장소.
`Ecommerce_Service`, `AI_ROI`에 `Plan/` 경로로 서브모듈 연결되어 있다.

## 문서

| 경로 | 내용 |
|---|---|
| `AI_Retention_ROI_PRD_v2.md` | AI 고객 이탈 방지 ROI — 제품 요구사항 |
| `AI_Customer_Retention_ROI_SRS_v2.0.md` | 동 — 소프트웨어 요구사항 명세 |
| `docs/GIT_WORKFLOW_CORE.md` | **조직 공통 git 규약** (불변 코어 · 에이전트 권한 · 서브모듈 정책) |
| `GIT_WORKFLOW_BOOTSTRAP.md` | 저장소별 워크플로우 문서를 생성하는 절차서 v1.0 (수정 금지) |

## git 작업

- 공통 규약은 `docs/GIT_WORKFLOW_CORE.md`를 따른다.
- 저장소별 실측값(scope · 검증 명령 · CI job)은 각 서비스 저장소의 `docs/GIT_WORKFLOW.md`에 있다.
