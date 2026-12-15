# AI Agent SRP(Skill, Rule, Plugin) GitHub Organization 확정 아키텍처 가이드 (v2)

> **대상 GitHub Organization:** `https://github.com/ai-agents-srp-hub`  
> **문서 목적:** 원격(Remote) 개발 환경(클라우드 샌드박스, 웹 에이전트 세션, Codespaces 등)에서 기술 스택과 기능별로 격리된 **SRP(Skill, Rule, Plugin)**를 선택적으로 연결하기 위한 **순수 독립 저장소 아키텍처 및 단수형 타입(`rule`, `skill`, `plugin`) 네이밍 표준**을 정의한 최종 가이드입니다.

---

## 1. 핵심 설계 원칙 및 네이밍 체계

### 1.1 3대 핵심 설계 원칙
1. **다중 플러그인 통합(Marketplace/모노레포) 배제:**
   * 하나의 저장소(`.agents/skills/`)에 Java, Python 등 여러 도메인의 스킬을 함께 두면 원격 참조 시 불필요한 스킬까지 일괄 로딩됩니다.
   * 따라서 통합 카탈로그(`marketplace`) 저장소는 사용하지 않으며, **필요한 단위별로 독립된 GitHub Repository**를 구성합니다.
2. **에이전트별 저장소 트랙 분리:**
   * Google Antigravity(`agy`), Anthropic Claude Code(`claude`), OpenAI Codex(`codex`)는 각기 다른 프론트매터(Frontmatter), 매니페스트 경로, 훅(Hooks), 도구 권한 스펙을 가지므로 **에이전트 단위로 저장소를 분리**합니다.
3. **SRP 성격에 따른 단수형 타입 네이밍 (`<agent>-<type>-<specific-name>`):**
   * **Rule (`<agent>-rule-<purpose>`):** 플러그인과 무관하게 **단 1개의 룰 파일**만 작성·유지하므로 복수형(`rules`)이 아닌 단수형 `rule`과 목적을 명시합니다.
   * **Skill 묶음 (`<agent>-skill-<domain>`):** 언어·기술 스택·도메인(`java`, `python`, `docker` 등) 단위의 관련 스킬들을 묶은 저장소입니다. 원격 플러그인 형태로 로드되더라도 도메인 스킬 세트임이 명확히 드러납니다.
   * **Plugin (`<agent>-plugin-<feature>`):** 광범위한 언어명이 아니라 **특정 단일 기능·워크플로우(`openapi-gen`, `pr-review`, `test-gen` 등)**를 수행하는 플러그인 저장소입니다.

### 1.2 SRP 타입별 네이밍 표준 요약

| SRP 구분 | 저장소 네이밍 규칙 | 의미 및 포함 단위 | 올바른 예시 |
| :--- | :--- | :--- | :--- |
| **Rule (단일)** | `<agent>-rule-<purpose>` | 플러그인과 무관하게 **단 1개의 룰 파일**만 유지하는 목적별 핵심 규칙 | `agy-rule-base`<br>`claude-rule-base`<br>`codex-rule-base` |
| **Skill 묶음** | `<agent>-skill-<domain>` | 특정 언어·기술 스택·도메인 관련 스킬들을 모아둔 패키지 | `agy-skill-java`<br>`claude-skill-python`<br>`codex-skill-docker` |
| **Plugin (기능)** | `<agent>-plugin-<feature>` | 언어 전체가 아닌 **특정 단일 기능·워크플로우**를 수행하는 플러그인 | `agy-plugin-openapi-gen`<br>`claude-plugin-pr-review`<br>`codex-plugin-test-gen` |

---

## 2. `ai-agents-srp-hub` 전체 저장소 구조

Organization(`https://github.com/ai-agents-srp-hub`) 내부는 에이전트별 `rule`, `skill`, `plugin` 저장소와 복제용 `*-template` 저장소로 구성됩니다.

```text
https://github.com/ai-agents-srp-hub/
├── .github/                          # [공용] Organization 프로필(README.md) 및 공용 CI 워크플로우
│
├── ── [ Track 1: Google Antigravity ] ──
├── agy-rule-base                     # [단일 Rule] 전역 기본 규칙 (단 1개 유지)
├── agy-skill-java                    # [Skill 묶음] Java 관련 스킬 모음 (플러그인 호환 구조)
├── agy-skill-python                  # [Skill 묶음] Python 관련 스킬 모음
├── agy-plugin-openapi-gen            # [기능 Plugin] OpenAPI 명세 기반 코드 생성 기능
├── agy-plugin-template               # [템플릿] 새 Antigravity Skill/Plugin 저장소 생성용 Template Repo
│
├── ── [ Track 2: Anthropic Claude Code ] ──
├── claude-rule-base                  # [단일 Rule] 전역 기본 규칙 (단 1개 유지)
├── claude-skill-java                 # [Skill 묶음] Java 관련 스킬 모음 (플러그인 호환 구조)
├── claude-skill-python               # [Skill 묶음] Python 관련 스킬 모음
├── claude-plugin-pr-review           # [기능 Plugin] PR 자동 리뷰 워크플로우 기능
├── claude-plugin-template            # [템플릿] 새 Claude Skill/Plugin 저장소 생성용 Template Repo
│
└── ── [ Track 3: OpenAI Codex ] ──
    ├── codex-rule-base               # [단일 Rule] 전역 기본 규칙 (단 1개 유지)
    ├── codex-skill-java              # [Skill 묶음] Java 관련 스킬 모음 (플러그인 호환 구조)
    ├── codex-skill-python            # [Skill 묶음] Python 관련 스킬 모음
    ├── codex-plugin-test-gen         # [기능 Plugin] 단위 테스트 자동 생성 기능
    └── codex-plugin-template         # [템플릿] 새 Codex Skill/Plugin 저장소 생성용 Template Repo
```

### 2.1 저장소 운영 공통 규칙
* **소문자 `kebab-case` 통일:** 모든 저장소 이름, 매니페스트 `name`, 스킬 디렉토리명은 `^[a-z0-9]+(-[a-z0-9]+)*$` 규칙을 준수합니다.
* **GitHub Topics 태깅:** 저장소 설정의 Topics에 에이전트(`antigravity`, `claude-code`, `codex`)와 타입(`srp-rule`, `srp-skill`, `srp-plugin`) 태그를 부여해 Organization 메인 화면에서 즉시 필터링합니다.
* **Template Repository 활용:** `*-plugin-template` 3종을 GitHub Settings에서 **Template repository**로 지정해 두고, 새 도메인 스킬 묶음(`*-skill-<domain>`)이나 기능 플러그인(`*-plugin-<feature>`) 생성 시 1클릭 복제하여 사용합니다.

---

## 3. 단일 Rule 저장소 (`<agent>-rule-<purpose>`) 구조

플러그인(`plugin.json`)과 무관하게 **저장소당 단 1개의 핵심 룰 파일만 작성·유지**하는 저장소입니다. 원격 작업 공간에서 클론하거나 전역 설정 경로에 연결해 사용합니다.

### 3.1 Antigravity (`https://github.com/ai-agents-srp-hub/agy-rule-base`)
```text
agy-rule-base/
├── AGENTS.md                         # Antigravity 상시 로드 기본 규칙 (단 1개 유지)
├── LICENSE
└── README.md
```

### 3.2 Claude Code (`https://github.com/ai-agents-srp-hub/claude-rule-base`)
```text
claude-rule-base/
├── CLAUDE.md                         # Claude Code 전역/프로젝트 기본 규칙 (단 1개 유지)
├── LICENSE
└── README.md
```

### 3.3 OpenAI Codex (`https://github.com/ai-agents-srp-hub/codex-rule-base`)
```text
codex-rule-base/
├── AGENTS.md                         # Codex 전역/프로젝트 기본 규칙 (단 1개 유지)
├── LICENSE
└── README.md
```

---

## 4. Skill 묶음(`*-skill-<domain>`) 및 기능 Plugin(`*-plugin-<feature>`) 구조

도메인 스킬 묶음(`*-skill-<domain>`)과 단일 기능 플러그인(`*-plugin-<feature>`) 모두 **`.agents/skills/` 하위에 해당 범위의 스킬만 격리 보관**하고, 최상위 디렉토리에 각 에이전트 규격에 맞는 `plugin.json`을 두어 원격 환경에서 즉시 플러그인 단위로 로드할 수 있게 구성합니다.

### 4.1 3대 에이전트 디렉토리 스펙 비교

| 구분 | Google Antigravity (`agy-*`) | Anthropic Claude Code (`claude-*`) | OpenAI Codex (`codex-*`) |
| :--- | :--- | :--- | :--- |
| **매니페스트 경로** | 루트 `plugin.json` (또는 `.antigravity-plugin/plugin.json`) | `.claude-plugin/plugin.json` | `.codex-plugin/plugin.json` (폴더 내 타 파일 금지) |
| **스킬 원본 경로** | `.agents/skills/<skill-name>/SKILL.md` | `.agents/skills/<skill-name>/SKILL.md` | `.agents/skills/<skill-name>/SKILL.md` |
| **MCP 설정 파일** | `mcp_config.json` (선택) | `.mcp.json` (선택) | `.mcp.json` (선택) |
| **훅(Hooks) 설정** | `hooks.json` (선택) | `hooks/hooks.json` (선택) | `hooks.json` (선택) |
| **정적 리소스** | `assets/` (로고, 템플릿) | `assets/` (로고, 템플릿) | `assets/` (로고, 템플릿) |

---

### 4.2 Google Antigravity (`agy-skill-<domain>` / `agy-plugin-<feature>`)

```text
agy-skill-java/ (또는 agy-plugin-openapi-gen/)
├── plugin.json                       # [필수] Antigravity 플러그인 매니페스트
├── .agents/
│   └── skills/
│       ├── spring-boot-api/          # 폴더명 == SKILL.md frontmatter의 name 필드
│       │   ├── SKILL.md              # Antigravity 전용 스킬 정의
│       │   ├── scripts/              # 실행 스크립트 (chmod +x 0755 권장)
│       │   └── references/           # 참조 문서
│       └── jpa-query-tuning/
│           └── SKILL.md
├── .agent/                           # [선택] 구형 로컬 워크스페이스 호환용 심볼릭 링크
│   └── skills -> ../.agents/skills
├── assets/
│   └── logo.svg
├── mcp_config.json                   # [선택] 해당 기능/도메인에 필요한 MCP 서버만 정의
├── LICENSE
└── README.md
```

* **`plugin.json` 표준 템플릿:**
  ```json
  {
    "name": "agy-skill-java",
    "version": "1.0.0",
    "description": "Java 및 Spring Boot 개발 전용 스킬 세트",
    "author": {
      "name": "ai-agents-srp-hub"
    },
    "license": "Apache-2.0",
    "icon": "./assets/logo.svg",
    "skills": "./.agents/skills"
  }
  ```

---

### 4.3 Anthropic Claude Code (`claude-skill-<domain>` / `claude-plugin-<feature>`)

```text
claude-skill-java/ (또는 claude-plugin-pr-review/)
├── .claude-plugin/
│   └── plugin.json                   # [필수] Claude Code 플러그인 매니페스트
├── .agents/
│   └── skills/
│       └── <skill-name>/
│           ├── SKILL.md              # Claude 특화 frontmatter (allowed-tools 등)
│           ├── scripts/
│           └── references/
├── hooks/
│   └── hooks.json                    # [선택] Claude Code 전용 라이프사이클 훅
├── .mcp.json                         # [선택] 해당 기능/도메인 전용 MCP 설정
├── assets/
│   └── logo.svg
├── LICENSE
└── README.md
```

* **`.claude-plugin/plugin.json` 표준 템플릿:**
  ```json
  {
    "name": "claude-plugin-pr-review",
    "version": "1.0.0",
    "description": "Claude Code용 Pull Request 자동 리뷰 워크플로우 플러그인",
    "author": {
      "name": "ai-agents-srp-hub"
    },
    "license": "Apache-2.0",
    "skills": "./.agents/skills/"
  }
  ```

---

### 4.4 OpenAI Codex (`codex-skill-<domain>` / `codex-plugin-<feature>`)

```text
codex-skill-java/ (또는 codex-plugin-test-gen/)
├── .codex-plugin/
│   └── plugin.json                   # [필수] 오직 plugin.json 파일 1개만 존재해야 함
├── .agents/
│   └── skills/
│       └── <skill-name>/
│           ├── SKILL.md              # Codex 전용 스킬 지침
│           ├── scripts/
│           └── references/
├── .mcp.json                         # [선택] 해당 기능/도메인 전용 MCP 설정
├── assets/
│   └── logo.svg
├── LICENSE
└── README.md
```

* **`.codex-plugin/plugin.json` 표준 템플릿:**
  ```json
  {
    "name": "codex-plugin-test-gen",
    "version": "1.0.0",
    "description": "Codex용 단위 테스트 자동 생성 플러그인",
    "author": {
      "name": "ai-agents-srp-hub"
    },
    "license": "Apache-2.0",
    "skills": "./.agents/skills/",
    "interface": {
      "displayName": "Unit Test Generator",
      "category": "Development",
      "logo": "./assets/logo.svg"
    }
  }
  ```
* **주의사항:** `.codex-plugin/` 디렉토리 내부에는 `plugin.json` 외에 다른 파일이나 폴더가 존재하면 검증 오류가 발생합니다.

---

## 5. 디렉토리 내 보조 폴더 및 라이선스 기준

### 5.1 스킬 내부 보조 디렉토리 구분
* **`assets/`:** 실행 코드나 지침서가 아닌 정적 리소스 보관소 (플러그인 로고 `logo.svg`, 결과물 생성용 빈 문서 템플릿 `.docx`/`.pptx`, 샘플 JSON/SQL 스키마 등).
* **`scripts/`:** 에이전트가 셸/런타임으로 직접 실행하는 스크립트 (`*.py`, `*.sh` 등).
* **`references/`:** 에이전트가 컨텍스트로 읽고 따르는 기준 명세서 (`*.md`, API 규약 등).

### 5.2 오픈소스 라이선스 기준
* **Apache License 2.0 (기본 권장):** 명시적 특허권 부여, 특허 소송 방어 조항, 수정 내역 고지 의무, 상표권 보호가 포함되어 있어 사내 기술 자산 및 엔터프라이즈 프로젝트 연계 시 가장 안전합니다.
* **MIT License:** 법적 절차 없이 가볍게 공유하는 개인용 유틸리티 저장소에 적합합니다.

---

## 6. 원격(Remote) 개발 환경별 선택적 연결 시나리오

저장소가 목적별(`rule`)·도메인별(`skill`)·기능별(`plugin`)로 완전히 격리되어 있으므로, 원격 작업 환경에서는 **단일 Rule(1개) + 필요한 도메인 Skill + 필요한 기능 Plugin**만 조합해서 연결합니다.

### 시나리오: Java 백엔드 원격 프로젝트 세팅 시
* **Antigravity 환경:**
  * 공통 룰 적용: `https://github.com/ai-agents-srp-hub/agy-rule-base` 연결
  * Java 스킬 세트 설치: `agy plugin install https://github.com/ai-agents-srp-hub/agy-skill-java`
  * OpenAPI 생성 기능 설치: `agy plugin install https://github.com/ai-agents-srp-hub/agy-plugin-openapi-gen`
  * *(Python 스킬이나 무관한 기능은 전혀 로딩되지 않음)*
* **Claude Code 환경:**
  * 공통 룰 적용: `https://github.com/ai-agents-srp-hub/claude-rule-base`의 `CLAUDE.md` 적용
  * Java 스킬 및 PR 리뷰 기능 연결: `claude-skill-java`, `claude-plugin-pr-review` 설치
* **OpenAI Codex 환경:**
  * 공통 룰 적용: `https://github.com/ai-agents-srp-hub/codex-rule-base`의 `AGENTS.md` 적용
  * Java 스킬 및 테스트 생성 기능 연결: `codex-skill-java`, `codex-plugin-test-gen` 설치

---

## 7. GitHub Actions 자동 검증 워크플로우 (`.github/workflows/validate-srp.yml`)

모든 `*-skill-*` 및 `*-plugin-*` 저장소(와 `*-plugin-template`)에 추가하여 구조 오류를 PR/Push 단계에서 자동 차단합니다.

```yaml
name: Validate Standalone SRP Repository

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate JSON Manifests
        run: |
          find . -name "plugin.json" | while read file; do
            echo "Checking $file"
            jq empty "$file"
          done

      - name: Validate Skill Directory & Frontmatter Name Match
        run: |
          python3 -c '
          import glob, os, re, sys
          errors = []
          skills = glob.glob(".agents/skills/*/SKILL.md")
          if not skills:
              errors.append("No SKILL.md found under .agents/skills/<skill-name>/")
          for skill_md in skills:
              dir_name = os.path.basename(os.path.dirname(skill_md))
              if not re.match(r"^[a-z0-9]+(-[a-z0-9]+)*$", dir_name):
                  errors.append(f"Invalid kebab-case directory: {dir_name}")
              with open(skill_md, encoding="utf-8") as f:
                  content = f.read()
              m = re.search(r"^name:\s*(.+)$", content, re.MULTILINE)
              if not m or m.group(1).strip().strip(""'") != dir_name:
                  errors.append(f"Frontmatter name mismatch in {skill_md} (expected {dir_name})")
          if errors:
              print("
".join(errors))
              sys.exit(1)
          print(f"Validated {len(skills)} skill(s) successfully.")
          '

      - name: Check Codex Plugin Directory Isolation
        run: |
          if [ -d ".codex-plugin" ]; then
            extra_files=$(find .codex-plugin -mindepth 1 ! -name "plugin.json")
            if [ -n "$extra_files" ]; then
              echo "Error: .codex-plugin/ must contain ONLY plugin.json. Found: $extra_files"
              exit 1
            fi
          fi
```

### 원격 Private 저장소 운용 체크리스트
1. **원격 인증 토큰:** Organization의 저장소를 **Private**으로 운영할 경우, 원격 샌드박스/컨테이너 환경에 `Contents: Read-only`, `Metadata: Read-only` 권한을 가진 GitHub Fine-grained PAT를 환경 변수(`GITHUB_TOKEN` / `GH_TOKEN`)로 등록해야 원격 설치가 정상 작동합니다.
2. **개행 문자(LF) 통일:** 모든 저장소 루트에 `.gitattributes` 파일(`* text=auto eol=lf`)을 두어 Windows에서 작성한 `scripts/*.sh`가 원격 Linux 환경에서 `CRLF` 오류 없이 실행되도록 보장합니다.
