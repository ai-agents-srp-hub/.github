# Antigravity Remote 환경 가이드: 커스텀 규칙·스킬 운영 및 Local vs Remote 선택 전략

> 작성일: 2026-12-05  
> 목적: 개발 원격저장소(Git)에 AI Agent 설정을 포함시키지 않으면서 Antigravity의 Local/Remote 환경을 이해하고, 다중 언어 규칙·스킬·플러그인을 가장 효율적으로 운영하는 방법을 정리합니다.

---

## 1. Antigravity Remote 환경의 구조

* Remote 대화방은 사용자의 로컬 PC가 아니라 **대화방 1개당 생성되는 격리된 클라우드 Linux 가상머신(Ubuntu 24.04)**에서 실행됩니다.
* VM 내부의 기본 사용자 계정은 `antigravity`이며 홈 디렉토리는 `/home/antigravity`입니다.
* 연결된 GitHub 레포지토리는 VM 시작 시 `/home/antigravity/<owner>/<repo>` 경로에 자동으로 클론됩니다.
* **기본 적용 규칙(시스템)**:
  * 기존 코드의 무관한 주석·docstring 보존
  * 보안/접근 제어/CAPTCHA 우회 금지
  * 연결된 공식 플러그인 CLI만 사용 및 인증 토큰 보호
  * 작업에 맞는 스킬이 있을 경우 `lookup_skill` 선행 조회

---

## 2. 커스텀 플러그인, 스킬, 규칙의 Remote 지원 현황

### 2.1 커스텀 플러그인 (`Plugins`의 `+ Create` 번들)
* **직접 Remote 등록 불가**: Remote VM의 `/opt/antigravity/plugins` 영역은 공식 Marketplace 플러그인만 클라우드 이미지에 사전 탑재되는 구조입니다.
* 로컬에서 직접 생성한 커스텀 플러그인(예: `Bash Scripting & Canonical Toolkit`, `Merge Request Pipeline`)은 구름 아이콘(`☁️`) 및 업로드 메뉴가 없으며, Remote 세션에 자동 동기화되지 않습니다.
* **우회 활용 방법**:
  1. 플러그인 내부의 `SKILL.md`와 규칙 문서를 **`Skills & Rules`의 Global 항목으로 분리**한 뒤 `Upload to remote`로 업로드
  2. 커스텀 서브에이전트(`agents/`)는 스킬 본문 내에서 `define_subagent` 도구를 호출하도록 지침화
  3. 실행 스크립트가 많은 경우, 개발 레포와 별개인 **개인 Private 설정 레포지토리**를 프로젝트에 함께 연결하여 참조

### 2.2 `Skills & Rules`의 `Upload to remote`
* 개발 소스를 전혀 오염시키지 않고 로컬의 Global 스킬·규칙을 Remote에 등록하는 **공식 방법**입니다.
* UI 아이콘 의미:
  * **모니터(`💻`)만 표시**: Local 환경에만 존재
  * **모니터(`💻`) + 구름(`☁️`) 함께 표시**: Local과 Remote 양쪽에 업로드 완료
  * **`↑ Upload all local`**: 로컬에만 있는 Global 항목을 일괄 업로드
* **주의**: `Upload to remote`는 **새로 생성하는 Remote 대화방**부터 반영됩니다. (이미 실행 중인 기존 세션에는 즉시 반영되지 않음)

### 2.3 프로젝트 전용 초기 스크립트 (`/home/antigravity/env-setup.sh`)
* 사용자의 로컬 PC가 아닌 **클라우드 VM 내부의 약속된 경로**입니다.
* 사용자가 직접 원격 접속해 작성할 필요 없이, Remote 채팅창에서 에이전트에게 필요한 CLI 도구·패키지 설치 및 환경 저장(`env-setup`)을 요청하면 에이전트가 작성합니다.
* 턴 종료 시 Antigravity 서버가 `/home/antigravity/env-setup.sh`를 클라우드 프로젝트 설정에 저장하며, 이후 해당 프로젝트에서 **새 Remote 대화방을 열 때마다 자동 실행**합니다. (개발 레포 외부 경로이므로 소스 오염 없음)

---

## 3. 다중 언어 규칙 운영 전략: `always_on` 라우터 + 언어별 `Skill` 패턴

### 3.1 기존 방식의 한계
* **모든 언어 규칙에 `trigger: always_on` 사용 시**:
  * Global로 `Upload to remote`하면 모든 Remote 세션에 일괄 포함되므로, Java만 작업하는 세션에서도 Python·Bash·JS 규칙 전체가 매번 로딩되어 컨텍스트(토큰)를 낭비하고 주의력을 분산시킵니다.
* **언어별 Rule에 `trigger: model_decision` 사용 시**:
  * Rule은 **사용자의 첫 질문 텍스트만 보고** 로딩 여부를 결정합니다. 질문에 `"Python"`이나 `"Bash"` 같은 키워드가 없으면 누락되며, 이후 에이전트가 파일 내부(`#!/usr/bin/env python3` 등)를 확인하더라도 Rule을 뒤늦게 다시 불러올 도구가 없습니다.

### 3.2 권장 아키텍처 (공식 플러그인 표준 패턴)

100% 로딩이 보장되는 `trigger: always_on`은 **짧은 `global.md` 1개에만 사용**하고, 각 언어의 상세 규칙은 에이전트가 작업 중 언제든 `lookup_skill`로 불러올 수 있는 **Global `Skill`**로 전환합니다.

#### ① 언어별 규칙을 `Global Skill` (`SKILL.md`)로 등록
```yaml
---
name: python-script-rules
description: Python 파일(*.py) 또는 #!/usr/bin/env python3 기반 확장자 없는 CLI 스크립트를 작성·수정·리팩토링할 때 반드시 먼저 조회해야 하는 규칙
---

# Python 스크립트 작성 및 리팩토링 규칙
(기존 규칙 본문 그대로 유지)
```
> [!TIP]
> `description`에는 규칙 내용을 요약하지 말고 **"언제 이 스킬을 조회해야 하는지(발동 조건)"**만 명시해야 에이전트가 요약만 보고 본문 조회를 건너뛰지 않습니다.

#### ② 유일한 `always_on` Rule (`global.md`)에 라우팅 테이블 작성
```markdown
---
trigger: always_on
---

# 전역 공통 규칙 (Global Rules)
(모든 언어에 공통 적용되는 원칙...)

## 언어별 규칙 스킬 필수 조회 (Mandatory Skill Routing)
코드를 신규 작성, 수정, 리팩토링하기 전에 대상 파일의 확장자 또는 첫 줄(shebang)을 확인하고, 반드시 `lookup_skill` 도구로 아래 해당 스킬을 먼저 읽어온 뒤 작업하십시오. 스킬을 조회하기 전에 코드를 먼저 수정하는 것을 금지합니다.

- **Bash / Shell** (`*.sh`, `*.completion`, `#!/usr/bin/env bash`, `#!/bin/sh`) → `bash-script-rules` 조회 필수
- **Python** (`*.py`, `#!/usr/bin/env python3` 확장자 없는 스크립트) → `python-script-rules` 조회 필수
- **JavaScript / TypeScript** (`*.js`, `*.mjs`, `*.cjs`, `*.ts`, `*.tsx`) → `javascript-rules` 조회 필수
- **Java** (`*.java`, `pom.xml`, `build.gradle*`) → `java-rules` 조회 필수
```

#### ③ 기대 효과
* **누락 0%**: 확장자 없는 CLI 스크립트라도 에이전트가 파일을 열어 shebang을 확인하는 즉시 `lookup_skill`로 해당 언어 규칙을 로딩합니다.
* **토큰 절약**: Java 세션에서는 `global.md`와 `java-rules`만 읽고 나머지 언어 본문은 로딩하지 않습니다.
* **Local/Remote 일원화**: 로컬에서도 프로젝트마다 규칙 경로를 수동 지정할 필요 없이 `Upload to remote` 한 번으로 양쪽 환경에서 동일하게 동작합니다.

---

## 4. 원론적 비교: 굳이 Antigravity Remote 환경을 써야 하는가?

### 4.1 설계 목적의 차이
* **기대하는 연속 원격 환경**: 회사·집·노트북 어디서 접속해도 미커밋 파일, 브랜치, 커스텀 플러그인이 그대로 유지되는 **단일 고정 개발 서버**.
* **Antigravity Remote의 실제 구조**: 대화방 1개마다 새로 `git clone`하여 띄우는 **일회성 클라우드 샌드박스**. 세션 간 디스크가 공유되지 않아 결국 `commit & push`(또는 PR)가 유일한 상태 전달 수단입니다.

### 4.2 환경별 역할 분담 가이드

| 작업 유형 | 권장 환경 | 이유 |
| :--- | :--- | :--- |
| **직접 주도하는 주력 개발** | **Local 환경** | 직접 구축한 커스텀 플러그인과 규칙이 100% 제약 없이 동작 |
| **회사·집·노트북 간 미커밋 포함 완전 연속 작업** | **고정 Linux 서버 + SSH 원격 워크스페이스** | 서버 1곳에 코드·플러그인·규칙을 유지하면 기기가 바뀌어도 즉시 이어서 작업 가능 |
| **퇴근·이동 중 장시간 무인 작업 (`/goal`)** | **Antigravity Remote** | 노트북을 덮거나 PC 전원을 꺼도 클라우드에서 작업 완료 후 PR 생성 |
| **메인 브랜치를 건드리지 않는 병렬 작업** | **Antigravity Remote** | 자잘한 이슈·문서화·리팩토링을 별도 Remote 세션 여러 개에 동시 위임 |
| **PC가 꺼진 시간대 정기 자동화 (`/schedule`)** | **Antigravity Remote** | 클라우드 스케줄러로 주기적 점검 및 자동화 수행 |

### 결론
* 주력 개발을 위해 로컬 커스텀 플러그인을 억지로 해체하며 **Antigravity Remote로 전면 이주할 필요는 없습니다.**
* 주력 작업은 **Local(또는 고정 SSH 서버)**에서 유지하시고, Antigravity Remote는 **PC를 끄고 맡기는 백그라운드 작업·병렬 PR 생성·정기 스케줄링 보조 수단**으로 활용하는 것이 가장 합리적입니다.
