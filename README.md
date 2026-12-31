# Claude Code → Codex 마이그레이션 가이드

Claude Code에 익숙한 사용자가 OpenAI Codex CLI, IDE 확장, ChatGPT 데스크톱 앱, Agent Skills, MCP, Codex Cloud 워크플로로 자연스럽게 이동할 수 있도록 정리한 한국어 학습 사이트입니다.

## 대상

- Claude Code의 slash commands, `CLAUDE.md`, hooks, subagents, skills, MCP를 이미 사용 중인 개발자
- Codex의 모델/추론 수준, approval/sandbox, AGENTS.md, ChatGPT 데스크톱 앱, 예약 작업을 비교 학습하려는 사용자
- 개인 또는 팀 단위로 Claude Code와 Codex의 병용 또는 전환 전략을 세우려는 리더

## 구성

- 11개 섹션
- 59개 학습 챕터 + 홈 문서 1개
- 11개 섹션별 퀴즈 JSON 데이터
- Astro 7 + Starlight + React 기반
- Mermaid 다이어그램과 전환 흐름 컴포넌트 포함

## 커리큘럼

1. 시작하기: 가이드 사용법, Codex 라인업, 진화 흐름, 마이그레이션 로드맵
2. 한눈에 보는 비교: 철학, 명령어, 파일, UI, 기능 매핑
3. 설치와 인증: CLI, IDE 확장, ChatGPT 데스크톱 앱, ChatGPT 인증과 API 키 차이
4. 설정 파일 마이그레이션: `settings.json`, `CLAUDE.md`, permissions, 환경 변수 전환
5. 핵심 기능 매핑: 모델, slash commands, MCP, subagents, hooks, web search, 목표 모드와 지속 모드, 사용량·요금·속도
6. Skills 마이그레이션: Claude Code Skills를 Codex Agent Skills로 변환
7. 일상 워크플로우: 코드 작성, 디버깅, 리뷰, CI, 프롬프팅 습관, best practices
8. 데스크톱과 원격 작업: 프로젝트, 워크트리, 예약 작업, 대화 이력과 Remote, SSH, Work의 실행 위치
9. 고급 기능: profiles, resume/fork, Codex Cloud의 재사용 환경과 기존 통합, orchestration, SDK·app-server 이전, WebMCP, GitHub Action
10. 실전 시나리오: 개인/팀 전환, 병용 전략, 안티패턴
11. 트러블슈팅 & 참고: 흔한 문제, 공식 리소스, 최종 점검표

## 로컬 개발

Node.js 22.23.4 이상과 pnpm 10을 사용합니다.

```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

## 검증

변경 후에는 다음 명령으로 Starlight 콘텐츠, MDX, React 컴포넌트, Mermaid 다이어그램, 정적 자산 경로를 확인합니다.

```bash
pnpm build
```

## 콘텐츠 품질 기준

- Claude Code와 Codex의 기능 비교는 1:1 매핑이 어려운 항목을 별도로 설명하고, 억지 등가 비교를 피합니다.
- 설치, 인증, 모델 가용성, approval/sandbox, ChatGPT 데스크톱 앱처럼 변경 가능성이 큰 내용은 확인 가능한 명령과 점검 절차를 함께 둡니다.
- 마이그레이션 안내는 개인 워크플로와 팀 운영 워크플로를 구분해 작성합니다.

## 주요 경로

- 문서 본문: `src/content/docs/`
- 퀴즈 데이터: `public/data/quiz/`
- 학습 컴포넌트: `src/components/learning/`
- 이미지 자산: `src/assets/`, `public/images/`
- 사이트 설정: `astro.config.mjs`

## 콘텐츠 점검 기록

2026-12-31에 본문을 다시 읽고 Codex CLI 0.180.0과 현재 공식 문서를 기준으로 갱신했습니다. 현재 59개 챕터와 퀴즈 144문항입니다. 사용량과 속도 장을 추가하고 권한 프로필, 관리 설정, skill 초기 목록, 훅 입력, 코드 리뷰와 워크트리 비교를 고쳤습니다.

2026-12-26에는 모델 전환, 지속 모드, 기억 기능과 사이트 도구 권한을 갱신하고 원격 호스트와 Cloud에서의 실행 위치, 환경 게시와 훅 신뢰 절차를 보완했습니다.

[10월 원고 검토 기록](docs/content-audit-2026-10-05.md)에는 당시의 장별 판단과 확인한 출처가 있습니다. 현재 용어 표기는 [TERMS.md](TERMS.md)를 참고하세요.

## 라이선스

이 저장소의 문서와 코드는 [MIT 라이선스](LICENSE)를 따릅니다. 인용하거나 링크한 외부 자료의 권리는 각 저작권자에게 있습니다.
