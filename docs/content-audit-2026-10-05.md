# 콘텐츠 감사 — 2026-10-05

> 이 문서는 2026년 10월 5일 원고의 검토 기록입니다. 당시의 기능, 장과 문항 수, 검증 결과 및 배포 상태는 이후에 변경되었을 수 있습니다. 현재 구성은 [README](../README.md)와 [학습 자료](../src/content/docs/)를 참고하세요.

## 범위와 결정

58개 챕터의 본문·예시·메타데이터, 홈, 11개 퀴즈, README, TERMS, Astro 설정을 읽고 현재 공식 문서와 교차 확인했습니다. 11개 학습 단계와 58개 챕터를 유지합니다. 현재 학습 범위에서 설치 → 설정 → 기능 → 실습 → 검증 순서가 유효합니다. 08단계 표시 이름은 실제 Remote·SSH 내용에 맞춰 “데스크톱과 원격 작업”으로 바꿨습니다. 새 챕터를 추가할 필요 없이 Cloud/Legacy와 호스트별 실행 경계를 기존 챕터에 반영했습니다.

Rules를 팀 자동화 설정으로 설명하던 내용을 `.rules`의 `prefix_rule` 명령 정책으로 수정했습니다. 승인 정책과 샌드박스, Claude auto와 Codex never, 훅 활성화와 정의 신뢰, 대화 분기와 Git 워크트리를 각각 구분했습니다. GPT-6.1 Sol·GPT-6 계열의 현재 가용성을 확인하도록 하고 GPT-5.5의 10월 14일 제품 종료 예정이 API에는 적용되지 않음을 반영했습니다. 설치·CLI·설정·하위 에이전트·MCP·SDK의 실행 가능한 문법을 공식 자료와 대조했습니다.

## 페이지별 확인

‘본문 유지’는 재검토 후 현재 내용의 교육 목적과 근거가 여전히 맞아 본문을 유지한 경우입니다. 현재 근거 추가만으로 기존 역사적 참고 자료의 조회 날짜를 새 날짜로 바꾸지 않습니다.

| 파일 | 제목 | 결정 | 주된 공식 근거 |
| --- | --- | --- | --- |
| [01-01-overview.mdx](../src/content/docs/01-getting-started/01-01-overview.mdx) | 이 가이드가 다루는 것 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [01-02-codex-lineup.mdx](../src/content/docs/01-getting-started/01-02-codex-lineup.mdx) | Codex 제품 라인업 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [01-03-evolution-2025-2026.mdx](../src/content/docs/01-getting-started/01-03-evolution-2025-2026.mdx) | 2025-2026 Codex의 진화 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [01-04-first-impression.mdx](../src/content/docs/01-getting-started/01-04-first-impression.mdx) | Claude Code 사용자가 마주할 첫 인상 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [01-05-migration-roadmap.mdx](../src/content/docs/01-getting-started/01-05-migration-roadmap.mdx) | 마이그레이션 로드맵 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [02-01-philosophy.mdx](../src/content/docs/02-comparison/02-01-philosophy.mdx) | 철학 차이 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [02-02-mapping-table.mdx](../src/content/docs/02-comparison/02-02-mapping-table.mdx) | 명령어·파일·디렉토리 대응 표 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [02-03-clean-mappings.mdx](../src/content/docs/02-comparison/02-03-clean-mappings.mdx) | 1:1 매핑이 가능한 영역 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [02-04-tricky-mappings.mdx](../src/content/docs/02-comparison/02-04-tricky-mappings.mdx) | 1:1 매핑이 어려운 영역 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [02-05-ui-comparison.mdx](../src/content/docs/02-comparison/02-05-ui-comparison.mdx) | UI 비교 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [03-01-cli-install.mdx](../src/content/docs/03-install/03-01-cli-install.mdx) | Codex CLI 설치 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [03-02-auth-chatgpt-vs-api.mdx](../src/content/docs/03-install/03-02-auth-chatgpt-vs-api.mdx) | ChatGPT 인증 vs API 키 인증 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [03-03-ide-extension.mdx](../src/content/docs/03-install/03-03-ide-extension.mdx) | IDE 확장 설치 및 설정 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [03-04-desktop-app-setup.mdx](../src/content/docs/03-install/03-04-desktop-app-setup.mdx) | Desktop App 설치 및 첫 실행 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/codex/cli) |
| [04-01-settings-to-toml.mdx](../src/content/docs/04-config-migration/04-01-settings-to-toml.mdx) | settings.json에서 config.toml로 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [04-02-claudemd-to-agentsmd.mdx](../src/content/docs/04-config-migration/04-02-claudemd-to-agentsmd.mdx) | CLAUDE.md에서 AGENTS.md로 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| [04-03-permissions-to-approval-sandbox.mdx](../src/content/docs/04-config-migration/04-03-permissions-to-approval-sandbox.mdx) | permissions에서 approval_policy + sandbox_mode로 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [04-04-codex-rules.mdx](../src/content/docs/04-config-migration/04-04-codex-rules.mdx) | Codex Rules 소개 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/agent-approvals-security) |
| [04-05-env-and-defaults.mdx](../src/content/docs/04-config-migration/04-05-env-and-defaults.mdx) | 환경 변수와 기본값 설정 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [05-01-models-and-effort.mdx](../src/content/docs/05-feature-mapping/05-01-models-and-effort.mdx) | 모델 선택과 추론 수준 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [05-02-slash-commands.mdx](../src/content/docs/05-feature-mapping/05-02-slash-commands.mdx) | 슬래시 커맨드 매핑 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [05-03-mcp-migration.mdx](../src/content/docs/05-feature-mapping/05-03-mcp-migration.mdx) | MCP 서버 마이그레이션 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/extend/mcp) |
| [05-04-subagents.mdx](../src/content/docs/05-feature-mapping/05-04-subagents.mdx) | Subagents 마이그레이션 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| [05-05-hooks.mdx](../src/content/docs/05-feature-mapping/05-05-hooks.mdx) | Hooks 마이그레이션 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/hooks) |
| [05-06-web-search.mdx](../src/content/docs/05-feature-mapping/05-06-web-search.mdx) | Web Search 차이 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [05-07-goal-mode.mdx](../src/content/docs/05-feature-mapping/05-07-goal-mode.mdx) | /goal 목표 모드 | 본문 갱신·단계 마지막 퀴즈 배치 | [공식 근거](https://learn.chatgpt.com/docs/developer-commands) |
| [06-01-agent-skills-spec.mdx](../src/content/docs/06-skills/06-01-agent-skills-spec.mdx) | Agent Skills 표준이란 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/build-skills) |
| [06-02-claude-to-codex-skill.mdx](../src/content/docs/06-skills/06-02-claude-to-codex-skill.mdx) | Claude Code 스킬을 Codex 스킬로 변환하기 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/build-skills) |
| [06-03-curated-skill-library.mdx](../src/content/docs/06-skills/06-03-curated-skill-library.mdx) | 큐레이트 스킬 라이브러리 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/build-skills) |
| [06-04-team-sharing.mdx](../src/content/docs/06-skills/06-04-team-sharing.mdx) | 팀 단위 스킬 공유 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/build-skills) |
| [06-05-record-and-replay.mdx](../src/content/docs/06-skills/06-05-record-and-replay.mdx) | Record & Replay로 스킬 초안 만들기 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/build-skills) |
| [07-01-coding-flow.mdx](../src/content/docs/07-daily-workflow/07-01-coding-flow.mdx) | 코드 작성 흐름 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/non-interactive-mode) |
| [07-02-debugging-flow.mdx](../src/content/docs/07-daily-workflow/07-02-debugging-flow.mdx) | 디버깅 흐름 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/non-interactive-mode) |
| [07-03-code-review.mdx](../src/content/docs/07-daily-workflow/07-03-code-review.mdx) | 코드 리뷰 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/non-interactive-mode) |
| [07-04-noninteractive-ci.mdx](../src/content/docs/07-daily-workflow/07-04-noninteractive-ci.mdx) | CI/비대화형 실행 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/non-interactive-mode) |
| [07-05-personality.mdx](../src/content/docs/07-daily-workflow/07-05-personality.mdx) | 협업 스타일 전환 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/non-interactive-mode) |
| [07-06-prompting-codex.mdx](../src/content/docs/07-daily-workflow/07-06-prompting-codex.mdx) | Codex 프롬프트 가이드 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/non-interactive-mode) |
| [07-07-best-practices.mdx](../src/content/docs/07-daily-workflow/07-07-best-practices.mdx) | Codex 공식 베스트 프랙티스 정리 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/non-interactive-mode) |
| [08-01-command-center.mdx](../src/content/docs/08-desktop-app/08-01-command-center.mdx) | ChatGPT Desktop App — 명령 센터 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/remote-connections) |
| [08-02-worktree-multi-agent.mdx](../src/content/docs/08-desktop-app/08-02-worktree-multi-agent.mdx) | 워크트리와 멀티 에이전트 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/remote-connections) |
| [08-03-auto-tasks.mdx](../src/content/docs/08-desktop-app/08-03-auto-tasks.mdx) | 예약 작업 — 반복 업무 자동화 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/automations) |
| [08-04-thread-context.mdx](../src/content/docs/08-desktop-app/08-04-thread-context.mdx) | 스레드 기반 컨텍스트 관리 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/remote-connections) |
| [08-05-cli-ide-app-sync.mdx](../src/content/docs/08-desktop-app/08-05-cli-ide-app-sync.mdx) | CLI · IDE · Desktop App 동기화 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/remote-connections) |
| [09-01-profiles.mdx](../src/content/docs/09-advanced/09-01-profiles.mdx) | Profiles — 설정 프리셋 전환 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [09-02-resume-fork.mdx](../src/content/docs/09-advanced/09-02-resume-fork.mdx) | 세션 재개와 포크 — resume & fork | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [09-03-codex-cloud.mdx](../src/content/docs/09-advanced/09-03-codex-cloud.mdx) | Codex Cloud — 백그라운드 클라우드 작업 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/environments/cloud-environments) |
| [09-04-multi-agent-orchestration.mdx](../src/content/docs/09-advanced/09-04-multi-agent-orchestration.mdx) | 멀티 에이전트 오케스트레이션 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [09-05-codex-as-mcp-server.mdx](../src/content/docs/09-advanced/09-05-codex-as-mcp-server.mdx) | Codex를 MCP 서버로 노출하기 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/extend/mcp) |
| [09-06-plugins-and-sdk.mdx](../src/content/docs/09-advanced/09-06-plugins-and-sdk.mdx) | 플러그인과 Agents SDK | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/plugins) |
| [09-06-webmcp-site-tools.mdx](../src/content/docs/09-advanced/09-06-webmcp-site-tools.mdx) | WebMCP — 사이트 도구와 MCP의 차이 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/webmcp) |
| [09-07-github-action.mdx](../src/content/docs/09-advanced/09-07-github-action.mdx) | Codex GitHub Action으로 CI에 연결하기 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [10-01-personal-project.mdx](../src/content/docs/10-scenarios/10-01-personal-project.mdx) | 개인 사이드 프로젝트 마이그레이션 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| [10-02-team-project.mdx](../src/content/docs/10-scenarios/10-02-team-project.mdx) | 팀 프로젝트 마이그레이션 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| [10-03-coexistence.mdx](../src/content/docs/10-scenarios/10-03-coexistence.mdx) | Claude Code와 Codex 병용 전략 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| [10-04-antipatterns.mdx](../src/content/docs/10-scenarios/10-04-antipatterns.mdx) | 자주 저지르는 안티패턴 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| [11-01-common-issues.mdx](../src/content/docs/11-troubleshooting/11-01-common-issues.mdx) | 자주 발생하는 문제와 해결책 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [11-02-resources.mdx](../src/content/docs/11-troubleshooting/11-02-resources.mdx) | 공식 리소스 및 커뮤니티 | 본문 유지·현재 공식 출처 보강 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [11-03-final-checklist.mdx](../src/content/docs/11-troubleshooting/11-03-final-checklist.mdx) | 최종 마이그레이션 체크리스트 | 본문 갱신 | [공식 근거](https://learn.chatgpt.com/docs/config-file/config-reference) |
| [index.mdx](../src/content/docs/index.mdx) | 홈 | 기준 날짜·현재 범위·08단계 이름 갱신 | [CLI](https://learn.chatgpt.com/docs/codex/cli), [Remote connections](https://learn.chatgpt.com/docs/remote-connections) |

## 퀴즈

기존 ID와 정답 인덱스를 유지하면서 질문·보기·해설의 오래된 기술 주장을 수정했습니다. TOML의 dotted key와 테이블 표현처럼 같은 의미인 보기, `/plan`과 계획 모드처럼 둘 다 맞는 보기를 제거했습니다. 사용자 스킬의 권장 공유 경로와 시스템 installer의 실제 경로를 혼동하지 않도록 수정했습니다.

| 파일 | 문항 수 | 검토 |
| --- | --- | --- |
| public/data/quiz/01.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/02.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/03.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/04.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/05.json | 12 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/06.json | 12 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/07.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/08.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/09.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/10.json | 11 | 갱신·구조/정답 범위/중복 보기 확인 |
| public/data/quiz/11.json | 12 | 갱신·구조/정답 범위/중복 보기 확인 |

총 124문항입니다. 05·07단계 퀴즈는 각 단계의 마지막 챕터인 목표 모드·베스트 프랙티스 끝으로 옮겼으며 기존 section ID를 유지했습니다.

## 실제 조회한 1차 자료

조회일은 모두 2026-10-05입니다. OpenAI 문서 검색 도구로 CLI·권한·모델 문서를 검색하고 원문을 읽은 뒤 아래 공식 페이지들을 직접 가져와 비교했습니다. 검색 결과나 이전 날짜의 문서만으로 최신이라고 판정하지 않았습니다.

- [https://agentskills.io/specification](https://agentskills.io/specification)
- [https://developers.openai.com/codex/sdk](https://developers.openai.com/codex/sdk)
- [https://developers.openai.com/plugins/build-plugins](https://developers.openai.com/plugins/build-plugins)
- [https://learn.chatgpt.com/docs/agent-approvals-security](https://learn.chatgpt.com/docs/agent-approvals-security)
- [https://learn.chatgpt.com/docs/agent-configuration/agents-md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [https://learn.chatgpt.com/docs/agent-configuration/subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [https://learn.chatgpt.com/docs/auth](https://learn.chatgpt.com/docs/auth)
- [https://learn.chatgpt.com/docs/automations](https://learn.chatgpt.com/docs/automations)
- [https://learn.chatgpt.com/docs/build-skills](https://learn.chatgpt.com/docs/build-skills)
- [https://learn.chatgpt.com/docs/cloud](https://learn.chatgpt.com/docs/cloud)
- [https://learn.chatgpt.com/docs/codex/cli](https://learn.chatgpt.com/docs/codex/cli)
- [https://learn.chatgpt.com/docs/config-file/config-advanced](https://learn.chatgpt.com/docs/config-file/config-advanced)
- [https://learn.chatgpt.com/docs/config-file/config-reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- [https://learn.chatgpt.com/docs/developer-commands](https://learn.chatgpt.com/docs/developer-commands)
- [https://learn.chatgpt.com/docs/environments/cloud-environment](https://learn.chatgpt.com/docs/environments/cloud-environment)
- [https://learn.chatgpt.com/docs/environments/cloud-environments](https://learn.chatgpt.com/docs/environments/cloud-environments)
- [https://learn.chatgpt.com/docs/environments/git-worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees)
- [https://learn.chatgpt.com/docs/extend/mcp](https://learn.chatgpt.com/docs/extend/mcp)
- [https://learn.chatgpt.com/docs/extend/record-and-replay](https://learn.chatgpt.com/docs/extend/record-and-replay)
- [https://learn.chatgpt.com/docs/github-action](https://learn.chatgpt.com/docs/github-action)
- [https://learn.chatgpt.com/docs/hooks](https://learn.chatgpt.com/docs/hooks)
- [https://learn.chatgpt.com/docs/long-running-work](https://learn.chatgpt.com/docs/long-running-work)
- [https://learn.chatgpt.com/docs/models](https://learn.chatgpt.com/docs/models)
- [https://learn.chatgpt.com/docs/non-interactive-mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- [https://learn.chatgpt.com/docs/plugins](https://learn.chatgpt.com/docs/plugins)
- [https://learn.chatgpt.com/docs/remote](https://learn.chatgpt.com/docs/remote)
- [https://learn.chatgpt.com/docs/remote-connections](https://learn.chatgpt.com/docs/remote-connections)
- [https://learn.chatgpt.com/docs/web-search](https://learn.chatgpt.com/docs/web-search)
- [https://learn.chatgpt.com/docs/webmcp](https://learn.chatgpt.com/docs/webmcp)
- [https://learn.chatgpt.com/docs/whats-new](https://learn.chatgpt.com/docs/whats-new)
- [https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)
- [https://raw.githubusercontent.com/openai/skills/main/skills/.system/skill-installer/SKILL.md](https://raw.githubusercontent.com/openai/skills/main/skills/.system/skill-installer/SKILL.md)

Claude Code 2.1.289 공식 변경 기록에서 AGENTS.md 직접 지원, 현재 auto 모드의 안전 분류, MCP 서버와 세션 분기를 확인했습니다. Anthropic 문서 일부는 직접 요청에 403을 반환해 공식 변경 기록을 사용했습니다. 임의의 모델 성능·가격 비교나 1:1 대응표는 제거했습니다. `/personality`는 현재 명령 문서와 CLI 변경 기록이 일치하지 않아 설치 버전의 명령 목록 확인과 지속 가능한 AGENTS.md 지침으로 안내합니다.

## 용어

요청된 `https://poc.terms.kr/llms.txt`는 404여서 현재 용어집의 `https://terms.kr/llms.txt`를 사용했습니다. 23개 JSON·263개 항목의 영어 표제, 약어, 한국어 뜻과 동의어를 확인했습니다. 문맥/컨텍스트와 에이전트 등 기존 표기를 존중하고 제품·프로토콜 고유명은 유지했습니다. 이미 수록된 MCP를 누락 용어 표에서 제거했고 재사용 환경·네트워크 비밀값·훅 신뢰 검토를 TERMS에 추가했습니다.

## 검증과 한계

- `pnpm build`: 성공, 60개 HTML(홈·58개 챕터·404).
- `git diff --check`: 성공.
- 11개 퀴즈 JSON: ID 유일성, 보기 4개, 보기 중복 없음, 정답 인덱스·해설·배포 파일 일치 확인.
- 렌더된 내부 링크와 앵커: 전체 검사에서 누락 없음. 기존 5개 잘못된 섹션 링크 수정.
- 마크다운 표는 실제 `<table>`로 출력됨을 확인. 기존 `markdown.gfm = true` 수정 유지.
- 브라우저에서 퀴즈 로드·라디오 선택·채점·해설·제출 후 비활성화 동작 확인(부모 작업의 검증).
- CLI/설치/Cloud 예시는 공식 문법을 대조했으며 설치 프로그램, 유료 모델 호출, 계정 권한 변경, Cloud 게시나 외부 서비스 요청을 실제 실행하지 않았습니다. 계정별 모델/기능 가용성은 실습 때 확인해야 합니다.
- 설치된 Starlight 0.38.5는 `items` 안의 `autogenerate`를 허용하지 않아 기존의 직접 `autogenerate` 형식을 유지했습니다. 플랫폼·의존성 업그레이드는 하지 않았습니다.

## 총괄 렌더링 검증

최종 빌드의 HTML 60개와 내부 링크 5,004개를 검사했다. 누락된 경로·앵커, Markdown 표의 텍스트 출력, KaTeX 오류가 없었다. 기존 섹션 루트로 향하던 링크 5개가 실제 장 경로로 교정됐다. Astro 6의 MDX 표 처리에 필요한 `markdown.gfm: true`를 명시했다. 이 호환 설정은 현재 버전에서 동작하며 향후 Astro 주요 버전 업그레이드 때 재검토한다.

실제 브라우저에서 기능 대응 섹션의 12문항과 채점을 확인했다. `codex mcp`를 선택한 뒤 정답 해설·점수·선택지 비활성화가 표시됐다. 같은 검토에서 동치인 TOML 표기 두 개가 정답이 되는 문항을 찾아 교정했고, 다른 동치 선택지도 다시 점검했다.

GitHub topics에는 기존 항목을 보존하면서 `codex-cli`, `education`을 추가하고 원격 조회로 반영을 확인했다. 본문 변경은 로컬 작업 트리에 있다.
