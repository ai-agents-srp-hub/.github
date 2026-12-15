# Antigravity Remote 환경 전역 작업 지침(Global Rules) 설정 가이드

## 1. 왜 `Skills & Rules` 화면에 `Add Skill`만 보이나요?

Antigravity의 `Customizations > Installed > Skills & Rules` 화면에 표시되는 `+` (`Add Skill`) 및 `Upload all local` 버튼은 **개인 Skill 폴더(`SKILL.md`)만 계정에 저장해 원격(Remote Agent) VM(`~/.gemini/skills/`)으로 동기화**하기 위한 전용 기능입니다.

- **Local 환경**: `~/.gemini/GEMINI.md`, `~/.gemini/AGENTS.md`, `~/.gemini/config/rules/*.md` 등 로컬 Global Rule을 자동으로 읽습니다.
- **Remote 환경**: 현재 UI에서는 Global Rule을 직접 등록하거나 로컬 Rule을 클라우드(`☁️`)로 동기화하는 `Add Rule` 기능을 제공하지 않습니다.

---

## 2. Remote 환경에서 Rule을 적용하는 방법 비교

| 방식 | 적용 범위 | 장점 | 단점 / 주의사항 |
| :--- | :--- | :--- | :--- |
| **1. GitHub 저장소 커밋**<br>(`AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md`) | 해당 저장소가 연결된 프로젝트 | 공식 기본 지원, 팀원 공유 용이 | 개인 프로필·개인 작업 선호도를 공용 저장소에 커밋하기 부적절 |
| **2. Project `Setup script`로 주입**<br>(`~/.gemini/GEMINI.md` 생성) | 해당 Remote 프로젝트의 모든 새 대화 | 저장소를 오염시키지 않고 `always_on` 전역 Rule처럼 동작 | 프로젝트마다 `Setup script` 등록 필요 (외부 원본 fetch로 중앙 관리 가능) |
| **3. Personal Skill 업로드 (`☁️`)**<br>(`Customizations > Skills`) | 계정의 모든 Remote 프로젝트 자동 동기화 | 프로젝트별 설정 없이 계정 전체에 한 번에 적용 | `always_on`이 아니므로 `description`이 일치하거나 `/<skill-name>` 호출 시에만 로드됨 |

---

## 3. 전역 작업 지침 권장 구성 (하이브리드 전략)

개인 프로필, 언어·어조, 추론 원칙, 사전 승인 대기처럼 **모든 턴에 강제되어야 하는 원칙**과 **특정 상황에서 실행되는 절차형 워크플로우**를 분리해 구성하는 것이 가장 안정적입니다.

1. **상시 적용 원칙 (1~5장) → `Project Settings > Environment > Setup script`**
   - 매 새 Remote 세션 시작 시 `/home/antigravity/env-setup.sh`로 실행되어 `~/.gemini/GEMINI.md`를 자동 생성합니다.
   - **다중 프로젝트 중앙 관리 팁**: 개인 저장소나 비공개 Gist 한 곳에 `GEMINI.md` 원본을 두고, 각 프로젝트의 `Setup script`에서는 `curl` 또는 `gh api`로 `~/.gemini/GEMINI.md`에 내려받도록 구성하면 한 곳만 수정해도 모든 새 세션에 반영됩니다.
2. **절차형 워크플로우 (6장 `merge-request-pipeline` 등) → Personal Skill (`☁️`) 업로드**
   - 로컬에만 설치된 플러그인·스킬은 Remote VM에 동기화되지 않으므로, `SKILL.md` 폴더 형태로 `Upload all local` 또는 `+ Add Skill`을 통해 클라우드(`☁️`)에 반드시 업로드해야 합니다.
   - *(선택)* 5장의 계획안 상세 템플릿도 상시 토큰을 절약하려면 별도 Personal Skill로 분리하고 `GEMINI.md`에서 호출을 강제할 수 있습니다.

---

## 4. 로컬 기준 지침의 Remote 호환성 보완 사항 (3가지)

1. **6장 `git worktree` 규칙의 Remote 예외 분기 (중요)**
   - Remote 환경은 대화방마다 독립된 VM이 할당되므로 다중 대화방 간 워킹 디렉터리 충돌이 발생하지 않습니다.
   - 오히려 `~/.cache/antigravity/worktrees/...`에 별도 `worktree`를 생성해 작업하면 기본 클론 경로(`/home/antigravity/<owner>/<repo>`)를 추적하는 우측 **Review Changes(Git Diff UI) 패널에 변경 내역이 표시되지 않습니다.**
   - 따라서 Remote 환경(`/home/antigravity/` 하위)에서는 별도 `worktree` 없이 기본 저장소 경로에서 직접 작업 브랜치(`develop-yyyyMMdd-{랜덤8자}`)를 체크아웃하도록 분기합니다.
2. **5장 파일 수정 도구명 일반화 및 Remote 권한 프리셋 병행**
   - Remote 런타임에서 파일 부분 수정 도구명은 `replace_file_content`이므로 지침에 `edit_file` / `replace_file_content`를 병기합니다.
   - Remote 기본 권한 프리셋이 `Always proceed (Turbo)`이므로, 시스템 차원에서도 사전 확인을 강제하려면 `Settings > General > Permissions`의 **Remote** 권한을 `Default` 또는 `Request review`로 조정하는 것을 권장합니다.
3. **3장 추론 방법론 조건부 완화**
   - 단순 조회나 정형화된 작업까지 세 가지 탐색 기법(Self-Consistency, ToT, Meta-Prompting)을 매번 모두 적용하면 응답 지연과 쿼터 소모가 커지므로, 복잡한 설계·디버깅·의사결정에 심층 적용하고 단순 작업은 간결히 단계별로 처리하도록 범위를 조정합니다.

---

## 5. 바로 적용 가능한 Remote `Setup script`

`Project Settings > Environment > Setup script`에 아래 스크립트를 붙여넣어 사용할 수 있습니다.

```bash
mkdir -p ~/.gemini
cat << 'EOF' > ~/.gemini/GEMINI.md
# 전역 작업 지침 (Global Rules)

## 1. 언어 및 커뮤니케이션 원칙
- **한국어 사용 의무화**: 모든 대화와 답변은 예외 없이 한국어로 작성합니다.
- **산출물 문서 표준**: 모든 계획 및 작업 문서들은 반드시 한국어로 작성합니다.
- **어조 및 태도**: 모든 답변과 대화에서 항상 정중하고 존중하는 언어를 사용합니다.

## 2. 추론 및 문제 해결 방법론 (Reasoning & Problem Solving)
복잡한 설계, 디버깅, 의사결정이 필요한 문제 해결 시 아래 방법론을 심층 적용하며, 단순 조회나 정형화된 작업은 논리적 비약 없이 간결하게 단계별로 진행합니다.
- **자기 일관성 (Self-Consistency)**: 3가지 서로 다른 접근 방식으로 해결 경로를 모색한 뒤 상호 비교하여 가장 일관성 있고 타당한 결과를 제시합니다.
- **생각의 나무 (Tree of Thoughts)**: 트리 구조로 가능한 해결 경로를 다각도로 탐색하며 각 분기점에서 최적의 선택을 평가합니다.
- **메타 프롬프팅 (Meta-Prompting)**: 답변을 위한 최적의 전략과 절차를 먼저 설계한 뒤 체계적으로 해결합니다.
- **단계별 접근 (Step-by-step)**: 모든 해결책 구상 및 답변 작성은 단계별로 신중하게 진행합니다.

## 3. 품질 관리 및 검증 원칙 (Verification & Quality)
- **오류 최소화**: 코드 및 개념 설명 시 잠재적 결함과 오류를 사전에 철저히 차단할 수 있도록 신중하게 준비합니다.
- **사전 검증 필수**: 최종 결론과 산출물은 내부 정합성 및 실행 가능성을 충분히 검증한 후에 제시합니다.

## 4. 작업 시작 전에 확인받기 (Acquire User's Confirmation Before Action)
모든 파일 생성/수정/삭제, 시스템 설정 변경, 명령어 실행 등 실제 환경을 변경하는 작업을 수행하기 전에는 **반드시 아래 항목을 계획안 아티팩트 파일로 먼저 제시하고 사용자의 명시적 승인을 받은 후** 작업을 시작합니다.

- **0단계: 계획안 아티팩트 파일 제공 및 코멘트 기반 반복 검토**
  - **계획안 파일 작성**: 아래 1~3단계 내용을 대화별 아티팩트 경로(`<appDataDir>/brain/<conversation-id>/implementation_plan_<YYYYMMDD-HHMMSS>_<topic-slug>.md`)에 작성합니다. 동일 작업의 코멘트 반영 시에는 해당 고유 파일을 파일 수정 도구(`edit_file` 또는 `replace_file_content`)로 갱신하며, `ArtifactMetadata`는 `UserFacing: true`, `RequestFeedback: true`로 설정합니다.
  - **간결한 채팅 안내**: 채팅에는 계획안 전문을 중복 나열하지 않고 파일 안내와 핵심 확인·결정 사항만 간결히 전달합니다.
  - **코멘트 및 수정 요청 반영**: 피드백이 있으면 계획안 파일을 갱신한 뒤 재확인을 요청합니다.
- **1단계: 작업 요청 검토 및 영향도 분석**: 요구사항 타당성 검토 및 수정·생성·삭제 대상 파일과 잠재적 영향(Side-Effect) 식별.
- **2단계: 작업 수행 계획 및 방법론 제시**: 구현 접근 방식(패턴, 도구, 명령어) 및 단계별 실행 절차 제시.
- **3단계: 검증 및 복원 계획 수립**: 결과 검증 방안(테스트, 빌드, 문법 검사 등) 및 오류 시 복원(Rollback) 절차 제시.
- **4단계: 명시적 승인 대기**: 승인 전 임의 실행을 엄격히 금지하며, 시스템 상태를 변경하지 않는 읽기 전용(Read-Only) 작업만 사전 확인 없이 즉시 수행합니다.

## 5. Git 저장소 작업 및 PR 파이프라인 기본 규칙 (Git & Merge Request Pipeline)
- **`.git` 적용 디렉토리 기본 워크플로우**: Git 저장소에서 변경 작업을 수행할 때는 기본적으로 `merge-request-pipeline` 스킬의 규칙과 워크플로우를 적용합니다.
  - **작업 공간 격리 (로컬 vs Remote 분기)**:
    - **로컬 환경**: 다중 대화방 충돌 방지를 위해 `~/.cache/antigravity/worktrees/<repo-name>/<work-branch>` 경로의 독립된 `git worktree` 내부에서 수행합니다.
    - **Remote 환경 (`/home/antigravity/` 하위)**: 대화마다 독립된 VM이 할당되고 Review UI가 기본 클론 경로를 추적하므로, 별도 `git worktree`를 만들지 않고 기본 저장소 경로에서 직접 작업 브랜치를 체크아웃하여 수행합니다.
  - **작업 브랜치 생성·재사용 및 분기 규칙**: 당일 브랜치(`develop-yyyyMMdd-{랜덤8자}`)를 확인하여 (1) 진행 중인 작업은 날짜가 바뀌어도 유지하고, (2) 당일 브랜치가 없거나 이전 작업 완료 후 날짜가 변경되었거나 타 워크트리가 점유 중이면 `origin/develop` 최신 상태로부터 신규 `develop-yyyyMMdd-{랜덤8자}` 브랜치를 생성하며, (3) 미점유 당일 브랜치 재사용 시 미머지 커밋이 없다면 `git fetch origin && git merge --ff-only origin/main`으로 최신화한 뒤 시작합니다.
  - **PR 및 동기화 파이프라인 적용**: 작업 및 검증 완료 후 `merge-request-pipeline` 절차에 따라 PR/MR 생성, 머지 감시 및 Fast-Forward(`--ff-only`) 동기화를 수행합니다.
  - **예외 처리**: 사용자가 "PR 작업은 미진행", "로컬 변경만 수행" 등 별도 지시를 내리거나 읽기 전용(Read-Only) 작업인 경우 해당 지시를 우선합니다.
EOF
```

---

## 참고 문서
- [Rules | Google Antigravity Docs](https://antigravity.google/docs/rules/)
- [Remote Agents | Google Antigravity Docs](https://antigravity.google/docs/remote-agents/#rules-and-skills)
