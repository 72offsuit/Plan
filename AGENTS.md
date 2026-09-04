# 72offsuit / Plan — 에이전트 지침

기획 문서와 조직 공통 규약을 담는 저장소.
`Ecommerce_Service`, `AI_ROI`에 `Plan/` 경로로 **서브모듈 연결**되어 있다.

## 먼저 읽을 것

**git 작업(브랜치·커밋·PR·이슈) 전에 `docs/GIT_WORKFLOW_CORE.md`를 읽는다.** 그 문서가 정본이다.
아래 요약은 정본을 대체하지 않는다.

## 반드시 지킬 것 (요약 — 전문은 `docs/GIT_WORKFLOW_CORE.md`)

- **에이전트 기본 권한은 L1(제안만).** commit·push는 사용자가 "커밋해"/"푸시해"를,
  Issue·PR 생성은 "이슈 만들어"/"PR 올려"를 명시한 뒤에만. **승격을 스스로 추론하지 않는다.**
- `main`에 직접 커밋하지 않는다. 브랜치는 `<type>/<short-kebab-description>`.
- merge · Issue close · 브랜치 삭제 · `push --force` · `reset --hard` · `rebase`는 **항상 개별 승인.**
- 미실행 검증을 통과로 표시하지 않는다. 실행 불가는 `BLOCKED`로 이유와 함께 기록한다.
- 결함을 조용히 고치지 않는다. 발견 → Issue 기록 → 수정 → 재시험.
- 스테이징은 경로를 명시한다. `git add -A` 지양.

## 이 저장소 고유 규칙

- **`GIT_WORKFLOW_BOOTSTRAP.md`는 수정하지 않는다.** 워크플로우 문서를 생성하는 절차서 원본(v1.0)이며,
  프로젝트별 값은 산출물(`docs/GIT_WORKFLOW.md`)에만 쓴다.
- `docs/GIT_WORKFLOW_CORE.md`에는 **실측값을 넣지 않는다.**
  scope 목록·검증 명령·CI job 이름은 각 서비스 저장소의 `docs/GIT_WORKFLOW.md` 소관이다.
- 이 저장소의 커밋은 두 서비스 저장소의 서브모듈 포인터에 파급된다.
  포인터 갱신은 **각 서비스 저장소에서 사용자 지시가 있을 때만** 수행한다.

## 검증

문서 저장소이므로 빌드·테스트 명령이 **없다.** 변경 시 아래만 확인한다.

```bash
grep -rn '{{' docs/ *.md          # 미치환 플레이스홀더 0건
git diff --check                  # 공백 오류
```
