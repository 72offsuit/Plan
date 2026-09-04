# Git Workflow Bootstrap — 프로젝트 적응형 공용 지침서

> **이 파일은 워크플로우 지침서가 아니라, 지침서를 만들어내는 절차서다.**
> 코딩 에이전트(Claude Code, Codex 등)가 이 파일을 읽고 **대상 프로젝트를 정찰한 뒤**,
> 그 프로젝트에 맞는 `Issue → Branch → Commit → PR → Merge` 워크플로우 문서를 **생성**한다.
>
> - **버전**: v1.0
> - **사용법**: 대상 프로젝트 루트에 이 파일을 두고 에이전트에게 → `GIT_WORKFLOW_BOOTSTRAP.md 파일을 읽고 이 프로젝트에 맞는 git 워크플로우를 만들어줘`
> - **이 파일 자체는 수정하지 않는다.** 프로젝트별 값은 모두 산출물에만 쓴다.

---

## 0. 에이전트 행동 규약 (먼저 읽을 것)

1. **정찰 전에 쓰지 않는다.** Step 1을 끝내기 전에 어떤 파일도 생성·수정하지 않는다.
2. **추측을 사실로 적지 않는다.** 근거 없는 항목은 `추정` 또는 `미확정`으로 표시하고 Step 3에서 사용자에게 확인한다.
3. **기존 관례를 이긴다고 생각하지 않는다.** 저장소의 실제 커밋 이력이 교과서보다 우선이다. 다만 이력이 **비일관**하면 그 사실을 보고하고 정규화를 제안한다.
4. **파괴적 git 명령을 쓰지 않는다.** `reset --hard`, `push --force`, `rebase`, 브랜치 삭제는 사용자 명시 승인 없이 실행 금지.
5. **산출물은 하나의 문서 + 하나의 진입점 링크**로 끝낸다. 문서를 여러 개로 쪼개지 않는다.
6. **언어**: 산출물 언어는 대상 프로젝트의 기존 문서 언어를 따른다. 문서가 없으면 사용자가 대화에 쓰는 언어를 따른다.

---

## 1. 실행 순서

```text
Step 1  정찰 (읽기 전용, 명령 실행)
Step 2  추론표 작성 (항목 · 근거 · 추론값 · 신뢰도)
Step 3  사용자 확정 (신뢰도 낮은 항목만 질문)
Step 4  산출물 생성 + 진입점 연결
Step 5  역방향 검증 (생성한 문서가 실제로 성립하는지)
```

---

## 2. Step 1 — 정찰 (읽기 전용)

아래 A~J를 **실제로 실행**해서 확인한다. 실행할 수 없으면 그 사실을 기록한다(생략하고 넘어가지 않는다).

### A. 원격 호스트와 인증

```bash
git remote -v
git config --get remote.origin.url
gh auth status 2>/dev/null || glab auth status 2>/dev/null || echo "CLI 없음 — 수동 링크 방식"
```

확인 목표: GitHub / GitLab / Bitbucket / 사내 호스트 / 원격 없음. CLI 사용 가능 여부.
→ **원격이 없거나 CLI가 없으면** Issue·PR 절은 "수동 절차 + 커밋 메시지 규약"으로 축소한다.

### B. 브랜치 모델

```bash
git branch -a
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null
git log --oneline --merges -15
```

확인 목표: 기본 브랜치 이름(`main`/`master`/`develop`), 장기 브랜치 존재 여부(`dev`, `staging`, `release/*`),
merge 방식(merge commit / squash / rebase — merge 커밋 유무로 추정).
→ **`dev` 같은 통합 브랜치가 있으면** `feature → dev → main` 2단 흐름으로, 없으면 `feature → main` 1단으로 쓴다.

### C. 커밋 컨벤션 실측

```bash
git log --format='%s' -100 > /tmp/_subjects.txt
# type 분포
sed -E 's/^([a-z]+)(\(.*\))?:.*/\1/' /tmp/_subjects.txt | sort | uniq -c | sort -rn
# scope 분포
git log --format='%s' -200 | grep -oE '^[a-z]+\(([^)]+)\)' | sed -E 's/.*\((.*)\)/\1/' | sort | uniq -c | sort -rn
# 규약 이탈률
grep -cvE '^[a-z]+(\([a-z0-9._/-]+\))?!?: .+' /tmp/_subjects.txt
```

확인 목표:
- Conventional Commits를 쓰는지, 이탈률이 얼마인지
- 실제 사용 중인 `type` 집합과 `scope` 집합
- 제목 언어(영문/한글), 명령형 여부, 마침표 관습, 길이 분포

→ **이탈률이 30% 이상이면** "지금부터 규약 적용, 과거 이력은 손대지 않음"을 산출물에 명시한다.

### D. scope 후보 도출 (가장 중요)

scope는 발명하지 않고 **저장소 구조에서 뽑는다.**

```bash
# 최상위 소스 디렉터리
ls -d */ | grep -vE '^(node_modules|dist|build|target|\.git|vendor|\.venv|__pycache__)/'
# 변경 빈도 상위 디렉터리 = 실질 작업 단위
git log --name-only --format='' -400 | grep -E '/' | cut -d/ -f1-2 | sort | uniq -c | sort -rn | head -20
# 모노레포 패키지
cat package.json 2>/dev/null | grep -A5 workspaces
ls packages/ apps/ services/ modules/ 2>/dev/null
```

확인 목표: 도메인/모듈 경계. 모노레포면 패키지명이 곧 scope다.
→ scope 목록은 **8~16개**로 제한한다. 그보다 많으면 상위로 묶는다.

### E. 검증 명령 (커밋 전 게이트의 재료)

```bash
cat package.json 2>/dev/null | grep -A25 '"scripts"'
ls Makefile justfile Taskfile.yml pyproject.toml Cargo.toml go.mod build.gradle pom.xml 2>/dev/null
cat Makefile 2>/dev/null | grep -E '^[a-z][a-z-]*:'
```

확인 목표: 실제로 존재하는 test / lint / typecheck / build / format 명령.
→ **존재하지 않는 명령을 산출물에 쓰지 않는다.** 하나도 없으면 "검증 명령 미정의"를 리스크로 적는다.

### F. CI

```bash
ls .github/workflows/ .gitlab-ci.yml .circleci/ Jenkinsfile 2>/dev/null
grep -hE '^\s*(name|on|branches):' .github/workflows/*.y*ml 2>/dev/null | head -30
```

확인 목표: CI job 이름, 트리거 브랜치, 필수 통과 여부(branch protection과 연동되는지).
→ CI가 있으면 PR 절에 "CI 통과 확인 → merge"를, 없으면 "로컬 검증 결과 첨부"를 쓴다.

### G. Issue / PR 템플릿

```bash
ls .github/ISSUE_TEMPLATE/ .github/PULL_REQUEST_TEMPLATE* .gitlab/ 2>/dev/null
gh label list --limit 40 2>/dev/null
```

→ 템플릿이 이미 있으면 **그것을 정본으로 삼고** 산출물은 그것을 참조한다. 중복 정의하지 않는다.
→ 라벨이 있으면 심각도/유형 분류를 기존 라벨에 매핑한다. 새 라벨 체계를 강요하지 않는다.

### H. 서브모듈 · 생성물 · 비밀값

```bash
cat .gitmodules 2>/dev/null
cat .gitignore | head -40
git ls-files | grep -iE '\.env|secret|credential|\.pem|\.key$' || echo "추적된 비밀값 후보 없음"
```

확인 목표: 서브모듈(포인터 커밋 정책 필요), lock 파일 추적 여부, 비밀값 위생.
→ 서브모듈이 있으면 **"에이전트는 서브모듈 포인터를 커밋하지 않는다"** 규칙을 기본 포함한다.
→ 스캔 결과의 `*.example`, `*.sample`, `*.template`은 **정상 오탐**이다. 실제 값이 들어간 파일과 구분해 보고하고, 오탐을 근거로 규칙을 완화하지 않는다.

### I. 기존 품질/게이트 문서

```bash
ls docs/ 2>/dev/null
grep -rliE 'quality.?gate|definition of done|merge.?ready|checklist' docs/ *.md 2>/dev/null | head
```

확인 목표: 정식 게이트 문서 존재 여부. → §4의 `출하 게이트` 바인딩에 사용.

### J. 에이전트 진입점

```bash
ls CLAUDE.md AGENTS.md .cursorrules .github/copilot-instructions.md 2>/dev/null
```

→ 존재하는 진입점에 산출물 링크를 **1행 추가**한다. 없으면 진입점 생성을 사용자에게 제안한다.

---

## 3. Step 2 — 추론표

정찰 결과를 아래 표로 정리해 사용자에게 **먼저 보여준다.** 표 없이 문서를 쓰지 않는다.

| # | 항목 | 근거(정찰 명령/파일) | 추론값 | 신뢰도 |
|---|---|---|---|---|
| 1 | 기본 브랜치 | `origin/HEAD` | | 高/中/低 |
| 2 | 통합 브랜치 유무 | `git branch -a` | | |
| 3 | 커밋 규약 | type 분포·이탈률 | | |
| 4 | type 집합 | 실측 | | |
| 5 | scope 집합 | 디렉터리·변경빈도 | | |
| 6 | 제목 언어·시제 | 이력 표본 | | |
| 7 | 검증 명령 | scripts/Makefile | | |
| 8 | CI 필수 job | workflows | | |
| 9 | 출하 게이트 | 게이트 문서 | | |
| 10 | 서브모듈 정책 | `.gitmodules` | | |
| 11 | Issue/PR 템플릿 | `.github/` | | |
| 12 | 심각도 체계 | 라벨 | | |

**신뢰도 `低`인 항목만** Step 3에서 질문한다.

---

## 4. Step 3 — 사용자 확정

### 반드시 물어야 하는 것 (추론 불가)

1. **에이전트 git 권한 수준** — §5.6의 3단계 중 어디까지 허용할지
2. **merge 방식** — merge commit / squash / rebase (이력만으로는 정책인지 우연인지 불명)
3. **Issue 필수화 여부** — 모든 변경에 Issue를 요구할지, 일정 규모 이상만 요구할지
4. **출하 게이트 정의** — 정식 게이트 문서가 없을 때 "무엇이 통과면 커밋 가능인지"

### 물어서는 안 되는 것 (정찰로 답이 나오는 것)

- 기본 브랜치 이름, 테스트 명령, CI job 이름, scope 후보, 기존 템플릿 유무

> 질문은 **최대 4개**로 묶는다. 4개를 넘기면 정찰이 부족했다는 뜻이다.

---

## 5. Step 4 — 산출물 템플릿

아래를 대상 프로젝트의 `docs/GIT_WORKFLOW.md`(또는 프로젝트 문서 관례 경로)로 생성한다.
`{{...}}`는 정찰·확정값으로 **전부** 치환한다. **치환하지 못한 플레이스홀더를 남기지 않는다.**

<details>
<summary><b>산출물 템플릿 (여기서부터 복사)</b></summary>

````markdown
# {{프로젝트명}} Git Workflow

> 생성: `GIT_WORKFLOW_BOOTSTRAP.md` v1.0 기반 · 대상 저장소 정찰일 {{YYYY-MM-DD}}
> 목적: 어떤 에이전트·기여자가 작업하더라도 Issue → Branch → Commit → PR 흐름을 일관되게 유지한다.

## 1. 기본 원칙

- `{{기본브랜치}}`에 직접 커밋하지 않는다.{{#통합브랜치}} 통합은 `{{통합브랜치}}`를 경유한다.{{/통합브랜치}}
- 한 Issue는 하나의 명확한 작업 단위를 가진다.
- 한 Branch는 원칙적으로 하나의 Issue를 해결한다.
- 하나의 변경과 그 변경의 테스트는 **같은 PR**에서 검증한다.
- 커밋 전 `git status`, `git diff --check`, 검증 명령 결과, 비밀값 추적 여부를 확인한다.
- 생성물·비밀값을 커밋하지 않는다: {{금지목록: .env / lock 파일 정책 / 빌드 산출물}}
{{#서브모듈}}
- 서브모듈(`{{서브모듈경로}}`) 포인터 변경은 **에이전트가 커밋하지 않는다.** 작업용 체크아웃까지만 허용하고 스테이징·커밋에서 항상 제외한다.
{{/서브모듈}}

## 2. 브랜치 이름

```text
<type>/<short-kebab-description>
```

허용 type:

```text
{{type목록 — 실측 기반. 예: feat fix chore docs test refactor perf security spike}}
```

예시:

```text
{{이 저장소의 실제 도메인으로 만든 예시 3~5개}}
```

## 3. Commit 메시지

{{Conventional Commits 사용 여부}}

```text
<type>({{scope}}): <summary>
```

허용 scope:

```text
{{scope목록 — 디렉터리/패키지 기반 8~16개}}
```

규칙:

- summary는 {{시제·언어 규칙}}으로 작성한다.
- {{대소문자·마침표 규칙}}
- 한 commit에는 한 논리 변경만 담는다.
- {{프로젝트 고유 예외 — 예: migration과 그 테스트는 함께 묶을 수 있다}}

예시:

```text
{{실제 이력에서 뽑은 좋은 예 3개 + 이번 규약대로 고친 예 2개}}
```

본문이 필요하면:

```text
<type>(<scope>): <summary>

- 변경 요점
- 변경 요점

Refs: {{요구사항ID 관례}}, #<issue>
```

## 4. Issue

제목 형식:

```text
{{Issue 제목 형식 — 예: [<Area>] <목적> 또는 기존 템플릿 준수}}
```

{{#기존템플릿있음}}
본문은 `{{템플릿경로}}`를 따른다. 이 문서에서 중복 정의하지 않는다.
{{/기존템플릿있음}}
{{^기존템플릿있음}}
Issue에는 다음을 포함한다.

- 배경·문제
- 작업 범위 / 제외 범위
- 인수 기준
- 테스트 범위
- 의존성·미결정
{{/기존템플릿있음}}

## 5. PR

제목은 Commit 규약을 따르되 PR 전체 목적을 표현한다.

본문 필수 항목:

- 연결 Issue: `Closes #<n>` 또는 `Refs #<n>`
- 변경 요약
- {{프로젝트 고유 영향 축 — 예: DB migration / API 계약 / 설정 / 권한}}
- 테스트 결과 ({{검증명령}} 출력 요약)
- 수동 검증 방법
- 배포·rollback 영향
- 남은 위험·미결정

Merge 기준:

- {{CI job명}} 통과{{^CI}}로컬 검증 명령 전건 통과 결과 첨부{{/CI}}
- 리뷰 승인 {{n}}건
- 출하 게이트(§7) 충족
- 미해결 {{최고심각도}} 결함 0건

## 6. 에이전트 git 권한

**기본 등급: L1(제안만).** 승격은 사용자의 명시 지시로만 이뤄지며, 한 번의 승격은 그 작업 범위에서만 유효하다.

| 등급 | 허용 | 승격 조건 |
|---|---|---|
| **L1 (기본)** | 읽기, `status`/`diff`/`log`, 브랜치·커밋·PR **메시지 초안 제안** | — |
| **L2** | 브랜치 생성, commit, push | 사용자가 "커밋해" / "푸시해"를 명시 |
| **L3** | Issue 생성, PR 생성 | 사용자가 "이슈 만들어" / "PR 올려"를 명시{{#게이트}}, 또는 {{게이트명}} PASS 확인 시(사전 승인된 경우){{/게이트}} |
| **금지(항상)** | merge, Issue close, 브랜치 삭제, `push --force`, `reset --hard`, `rebase`, release/deploy | 매번 개별 승인 |

L2 이상 수행 시 반드시:

1. 현재 브랜치가 `{{기본브랜치}}`면 새 브랜치 생성 여부를 먼저 확인한다.
2. `git status`로 **의도하지 않은 파일**이 섞이지 않았는지 확인하고, 경로를 명시해 스테이징한다(`git add -A` 지양).
3. `git diff --check`와 검증 명령 결과를 확인한다.
4. 원격 작업 전 CLI 인증 상태를 확인하고, 결과 URL을 보고한다.

## 7. 출하 게이트

{{#정식게이트문서}}
`{{게이트문서경로}}`를 따른다.
{{/정식게이트문서}}
{{^정식게이트문서}}
아래를 모두 충족하면 "게이트 통과"다. 하나라도 미실행이면 통과로 표시하지 않는다.

```text
{{검증명령 목록 — 실제 존재하는 것만}}
git diff --check
```

- `확인하지 않음`, `아마 동작함`은 통과가 아니다.
- 실행할 수 없는 검증은 `BLOCKED`로 이유와 함께 기록한다.
{{/정식게이트문서}}

## 8. 결함 수명주기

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
fix({{scope}}): <summary>

Fixes #<defect>
Refs #<parent>
```

심각도 ({{기존 라벨에 매핑}}):

```text
{{S0/S1/S2/S3 또는 critical/major/minor 등 프로젝트 체계}}
```

- 같은 근본 원인의 반복 실패는 Issue 하나에 증거를 누적한다.
- 서로 다른 근본 원인은 각각 Issue로 만든다.
- 보안·데이터 유실·권한 상승은 다른 오류와 묶지 않는다.
- Issue를 merge 전에 닫지 않는다.

## 9. 작업 단위별 권장 메시지

{{저장소의 실제 작업 축 2~4개에 대해 Issue/Branch/Commit/PR 4행 세트를 제시}}
````

</details>

### 진입점 연결

산출물 생성 후, 존재하는 진입점(`CLAUDE.md` / `AGENTS.md` 등)에 **1행만** 추가한다.

```markdown
@docs/GIT_WORKFLOW.md
```

또는 진입점이 산문 형식이면:

```markdown
- git 작업은 `docs/GIT_WORKFLOW.md`를 따른다.
```

---

## 6. Step 5 — 역방향 검증

생성 직후 아래를 **실제로 확인**하고 결과를 보고한다. 하나라도 실패하면 산출물을 고친다.

- [ ] 치환되지 않은 `{{ }}` 플레이스홀더 0건 — `grep -n '{{' docs/GIT_WORKFLOW.md`
- [ ] 문서에 적은 검증 명령이 **실제로 실행되는지** 1회 실행 확인 (또는 미실행 이유 기록)
- [ ] 문서에 적은 CI job 이름이 워크플로우 파일과 일치
- [ ] 문서에 적은 브랜치 이름이 `git branch -a` 결과와 일치
- [ ] scope 목록의 각 항목이 실제 디렉터리/패키지에 대응
- [ ] 기존 Issue/PR 템플릿과 **충돌하는 규칙 0건**
- [ ] 진입점 링크가 실제 경로를 가리킴
- [ ] 이 파일(`GIT_WORKFLOW_BOOTSTRAP.md`) 미변경 — `git status`로 확인

마지막에 사용자에게 보고할 것:

1. 생성 경로
2. 추론표에서 **신뢰도 中/低**였던 항목과 최종 결정 근거
3. 정찰 중 발견한 **기존 관례 위반·비일관** 목록 (고치지 않고 보고만)
4. 미실행·BLOCKED 검증 항목

---

## 7. 자주 나오는 함정

| 함정 | 대응 |
|---|---|
| 존재하지 않는 `npm test`를 문서에 적음 | Step 1-E에서 실측한 명령만 쓴다 |
| scope를 상상으로 만듦 (`core`, `misc`, `etc`) | 디렉터리·변경빈도에서만 뽑는다 |
| 기존 `.github/PULL_REQUEST_TEMPLATE.md`와 이중 정의 | 기존 템플릿을 정본으로 참조 |
| 원격·CLI 없는 저장소에 Issue 절차를 강요 | Issue·PR 절을 축소하고 커밋 규약 중심으로 |
| 과거 이력을 규약에 맞추려 rewrite 제안 | 금지. "지금부터 적용"만 |
| 새 라벨 체계를 강요 | 기존 라벨에 매핑 |
| 첫 커밋만 있는 신규 저장소에서 이력 추론 | 이력 부족을 명시하고 Step 3 질문을 늘린다 |
| 에이전트가 L2/L3을 스스로 승격 | 승격은 사용자 발화로만. 추론 금지 |
| 모노레포에서 여러 패키지를 한 커밋에 섞음 | 패키지별 커밋 분리를 규약에 명시 |

---

## 8. 이 부트스트랩의 코어 (프로젝트별로 바꾸지 않는 것)

아래는 어떤 프로젝트에서도 유지한다. 사용자가 명시적으로 반대하지 않는 한 협상 대상이 아니다.

1. 기본 브랜치 직접 커밋 금지
2. 한 커밋 = 한 논리 변경
3. 비밀값·생성물 커밋 금지, 커밋 전 스캔
4. 결함 무음 수정 금지 (발견 → 기록 → 수정 → 재시험)
5. 에이전트 기본 권한 L1, 승격은 명시 승인
6. merge·close·force·history rewrite는 항상 개별 승인
7. 미실행 검증을 통과로 표시 금지
8. Issue를 merge 전에 닫지 않음
