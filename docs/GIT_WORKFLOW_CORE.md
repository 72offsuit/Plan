# 72offsuit Git Workflow — 공통 코어

> 이 문서는 **조직 전체에 공통으로 적용되는 불변 규약**만 담는다.
> 프로젝트별 실측값(scope 목록, 검증 명령, CI job 이름, 브랜치 모델)은 **여기에 쓰지 않는다.**
> 그 값들은 각 서비스 저장소의 `docs/GIT_WORKFLOW.md`가 갖는다.
>
> - **근거**: `GIT_WORKFLOW_BOOTSTRAP.md` v1.0 §8 (프로젝트별로 바꾸지 않는 것)
> - **배치일**: 2026-09-04
> - **적용 대상**: `72offsuit/Ecommerce_Service`, `72offsuit/AI_ROI`

---

## 0. 문서 구조

이 저장소(`Plan`)는 두 서비스 저장소에 **서브모듈로 연결**되어 있다.
따라서 이 문서는 각 서비스 저장소에서 `Plan/docs/GIT_WORKFLOW_CORE.md` 경로로 그대로 읽힌다.

```text
Plan/
├── GIT_WORKFLOW_BOOTSTRAP.md   ← 절차서 원본. 수정 금지.
└── docs/GIT_WORKFLOW_CORE.md   ← 이 문서. 조직 공통 불변 규약.

Ecommerce_Service/
├── Plan/                       ← submodule
└── docs/GIT_WORKFLOW.md        ← 이 프로젝트의 실측값. 이 문서를 참조.

AI_ROI/
├── Plan/                       ← submodule
└── docs/GIT_WORKFLOW.md        ← 이 프로젝트의 실측값. 이 문서를 참조.
```

**중복 정의 금지**: 각 저장소의 `docs/GIT_WORKFLOW.md`는 아래 §1~§4를 다시 쓰지 않는다.
상단에서 이 문서를 참조하고, 자기 프로젝트의 실측값만 정의한다.

---

## 1. 코어 규약 (협상 대상 아님)

사용자가 명시적으로 반대하지 않는 한 어떤 프로젝트에서도 유지한다.

1. **기본 브랜치에 직접 커밋하지 않는다.**
2. **한 커밋 = 한 논리 변경.**
3. **비밀값·생성물을 커밋하지 않는다.** 커밋 전 스캔한다.
4. **결함을 조용히 고치지 않는다.** 발견 → 기록 → 수정 → 재시험.
5. **에이전트 기본 권한은 L1.** 승격은 사용자의 명시 승인으로만.
6. **merge · Issue close · `push --force` · history rewrite는 항상 개별 승인.**
7. **미실행 검증을 통과로 표시하지 않는다.**
8. **Issue를 merge 전에 닫지 않는다.**

---

## 2. 에이전트 git 권한 등급

**기본 등급은 L1(제안만).** 승격은 사용자의 명시 지시로만 이뤄지며,
한 번의 승격은 **그 작업 범위에서만** 유효하다. 에이전트가 스스로 승격을 추론하지 않는다.

| 등급 | 허용 | 승격 조건 |
|---|---|---|
| **L1 (기본)** | 읽기, `status`/`diff`/`log`, 브랜치·커밋·PR **메시지 초안 제안** | — |
| **L2** | 브랜치 생성, commit, push | 사용자가 "커밋해" / "푸시해"를 명시 |
| **L3** | Issue 생성, PR 생성 | 사용자가 "이슈 만들어" / "PR 올려"를 명시 |
| **금지 (항상)** | merge, Issue close, 브랜치 삭제, `push --force`, `reset --hard`, `rebase`, release/deploy | 매번 개별 승인 |

L2 이상 수행 시 반드시:

1. 현재 브랜치가 기본 브랜치면 새 브랜치 생성 여부를 **먼저 확인**한다.
2. `git status`로 의도하지 않은 파일이 섞이지 않았는지 확인하고, **경로를 명시해** 스테이징한다 (`git add -A` 지양).
3. `git diff --check`와 프로젝트 검증 명령 결과를 확인한다.
4. 원격 작업 전 CLI 인증 상태를 확인하고, 결과 URL을 보고한다.

---

## 3. 서브모듈 정책

`Ecommerce_Service`와 `AI_ROI`는 `Plan/` 경로에 이 저장소를 서브모듈로 갖는다.

- **에이전트는 서브모듈 포인터를 커밋하지 않는다.** 작업용 체크아웃까지만 허용하고, 스테이징·커밋에서 항상 제외한다.
- 포인터 갱신(`git add Plan`)은 **사용자가 명시적으로 지시할 때만** 수행한다.
- 기획 문서(PRD/SRS) 수정은 `Plan` 저장소에서 직접 한다. 서비스 저장소의 `Plan/` 안에서 커밋하지 않는다.
- 서비스 저장소 클론 시: `git clone --recurse-submodules`, 또는 클론 후 `git submodule update --init`.

---

## 4. 결함 수명주기

발견한 오류를 **조용히 고치지 않는다.**

```text
오류 발견
→ 동일 원인 기존 Issue 검색
→ 없으면 Issue 생성
→ 수정
→ fix commit에 Issue 연결
→ 동일 재현 시험
→ 게이트 재실행
→ merge 후 해결 근거 기록 → 승인 후 close
```

커밋 연결:

```text
fix(<scope>): <summary>

Fixes #<defect>
Refs #<parent>
```

원칙:

- 같은 근본 원인의 반복 실패는 **Issue 하나에 증거를 누적**한다.
- 서로 다른 근본 원인은 **각각 Issue**로 만든다.
- 보안·데이터 유실·권한 상승은 다른 오류와 묶지 않는다.
- Issue를 merge 전에 닫지 않는다.

심각도 체계와 라벨 매핑은 각 저장소의 `docs/GIT_WORKFLOW.md`에서 정의한다
(저장소마다 기존 라벨이 다를 수 있으므로 여기서 강제하지 않는다).

---

## 5. 각 저장소가 정의해야 하는 것 (여기 없는 것)

아래는 **실측값**이므로 이 문서에 없다. 각 저장소의 `docs/GIT_WORKFLOW.md`가 갖는다.

| 항목 | 근거가 되는 정찰 |
|---|---|
| 기본 브랜치 · 통합 브랜치 유무 | `git branch -a`, `origin/HEAD` |
| 커밋 규약 · type 집합 | 커밋 이력 실측 |
| **scope 집합** | 디렉터리 구조 · 변경 빈도 (발명 금지) |
| **검증 명령** | `package.json` scripts / Makefile / pyproject 등 실존 명령만 |
| **CI job 이름** | `.github/workflows/` |
| Issue / PR 템플릿 | `.github/` (있으면 그것이 정본) |
| 출하 게이트 정의 | 위 검증 명령 조합 |
| merge 방식 | 사용자 확정 사항 |
| 심각도 라벨 | `gh label list` |

생성 절차는 `Plan/GIT_WORKFLOW_BOOTSTRAP.md`를 따른다.
**정찰 전에 쓰지 않는다** — 스택과 디렉터리 구조가 잡힌 뒤 Step 1부터 실행한다.
