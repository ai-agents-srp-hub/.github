# AI Agents SRP Hub (`ai-agents-srp-hub`)

원격(Remote) 및 로컬 개발 환경에서 기술 스택과 기능별로 격리된 **SRP(Skill, Rule, Plugin)**를 선택적으로 연결하기 위한 순수 독립 저장소 허브입니다.

## 핵심 설계 원칙

1. **다중 플러그인 통합(Marketplace/모노레포) 배제**: 필요한 단위별로 독립 GitHub Repository를 운영하여 불필요한 컨텍스트 로딩을 차단합니다.
2. **에이전트별 저장소 트랙 분리**: Google Antigravity(`agy-*`), Anthropic Claude Code(`claude-*`), OpenAI Codex(`codex-*`) 규격별로 트랙을 분리합니다.
3. **단수형 타입 네이밍 (`<agent>-<type>-<name>`)**:
   - `<agent>-rule-<purpose>`: 단일 핵심 룰 파일 유지
   - `<agent>-skill-<domain>`: 특정 언어·도메인·커스터마이징 스킬 묶음
   - `<agent>-plugin-<feature>`: 특정 단일 기능·워크플로우 플러그인

---

## 저장소 카탈로그

### Track 1: Google Antigravity (`agy-*`)
| 유형 | 저장소 | 설명 |
| :--- | :--- | :--- |
| Rule | [`agy-rule-base`](https://github.com/ai-agents-srp-hub/agy-rule-base) | 전역 작업 지침 (한국어, 추론·검증, 사전 승인, Git 워크플로우) |
| Rule | [`agy-rule-bash`](https://github.com/ai-agents-srp-hub/agy-rule-bash) | Bash 스크립트 작성·리팩토링 표준 규칙 및 헤더 템플릿 |
| Rule | [`agy-rule-go`](https://github.com/ai-agents-srp-hub/agy-rule-go) | Go 언어 개발·리팩토링 표준 규칙 및 헤더 템플릿 |
| Rule | [`agy-rule-java`](https://github.com/ai-agents-srp-hub/agy-rule-java) | JDK 25 / JSpecify Javadoc 작성 규칙 |
| Rule | [`agy-rule-javascript`](https://github.com/ai-agents-srp-hub/agy-rule-javascript) | ECMAScript 코딩 및 JSDoc 작성 규칙 |
| Rule | [`agy-rule-python`](https://github.com/ai-agents-srp-hub/agy-rule-python) | Python CLI 스크립트 작성·리팩토링 표준 규칙 |
| Skill | [`agy-skill-bash`](https://github.com/ai-agents-srp-hub/agy-skill-bash) | Bash Canonical 재편·man 페이지·카탈로그 관리 스킬 |
| Skill | [`agy-skill-java`](https://github.com/ai-agents-srp-hub/agy-skill-java) | Java `package-info.java` 생성 스킬 |
| Skill | [`agy-skill-git`](https://github.com/ai-agents-srp-hub/agy-skill-git) | `git-ff-sync`, `git-mrq`, `git-pull` Git 운영 스킬 |
| Skill | [`agy-skill-custom`](https://github.com/ai-agents-srp-hub/agy-skill-custom) | Antigravity Skill/Rule 자동 생성 메타 스킬 |
| Plugin | [`agy-plugin-merge-request-pipeline`](https://github.com/ai-agents-srp-hub/agy-plugin-merge-request-pipeline) | `git worktree` 기반 순차 PR/MR 생성·머지 감시·FF 동기화 플러그인 |
| Template | [`agy-plugin-template`](https://github.com/ai-agents-srp-hub/agy-plugin-template) | 신규 Antigravity Skill/Plugin 저장소 생성용 템플릿 |

### Track 2: Anthropic Claude Code (`claude-*`)
| 유형 | 저장소 | 설명 |
| :--- | :--- | :--- |
| Skill | [`claude-skill-custom`](https://github.com/ai-agents-srp-hub/claude-skill-custom) | Claude Code Skill/Rule 자동 생성 메타 스킬 |
| Plugin | [`claude-plugin-merge-request-pipeline`](https://github.com/ai-agents-srp-hub/claude-plugin-merge-request-pipeline) | `git worktree` 기반 순차 PR/MR 생성·머지 감시·FF 동기화 플러그인 |
| Template | [`claude-plugin-template`](https://github.com/ai-agents-srp-hub/claude-plugin-template) | 신규 Claude Code Skill/Plugin 저장소 생성용 템플릿 |

### Track 3: OpenAI Codex (`codex-*`)
| 유형 | 저장소 | 설명 |
| :--- | :--- | :--- |
| Skill | [`codex-skill-bash`](https://github.com/ai-agents-srp-hub/codex-skill-bash) | Bash Canonical 재편 및 man 페이지 생성 스킬 |
| Skill | [`codex-skill-custom`](https://github.com/ai-agents-srp-hub/codex-skill-custom) | Codex Skill/Rule 자동 생성 메타 스킬 |
| Plugin | [`codex-plugin-merge-request-pipeline`](https://github.com/ai-agents-srp-hub/codex-plugin-merge-request-pipeline) | PR/MR 순차 생성·머지 감시·FF 동기화 플러그인 |
| Template | [`codex-plugin-template`](https://github.com/ai-agents-srp-hub/codex-plugin-template) | 신규 Codex Skill/Plugin 저장소 생성용 템플릿 |

---

## 아키텍처 및 운영 문서

- [아키텍처 가이드 v2](./docs/ai-agents-srp-hub-architecture-v2.md)
- [Antigravity Remote 전역 규칙 설정 가이드](./docs/antigravity/antigravity_remote_global_rules_guide.md)
- [Antigravity Remote 환경 운영 가이드](./docs/antigravity/antigravity_remote_guide.md)
