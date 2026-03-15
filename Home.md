# TARS 코드베이스 분석

> 세션: `analyze-20260310-140305`
> 생성일: 2026-03-15

이 위키는 `.analysis/outputs` 산출물을 GitHub Wiki 형식으로 게시한 결과입니다.

## 문서 목록

| 문서 | 설명 |
|------|------|
| [[01 프로젝트 개요\|01-overview]] | 프로젝트 목적, 핵심 흐름, 상태 저장 구조 |
| [[02 아키텍처\|02-architecture]] | 레이어 구조와 요청/실행 흐름 |
| [[03 사용 기술\|03-technologies]] | 언어, 라이브러리, 런타임 의존성 |
| [[04 용어 사전\|04-glossary]] | 주요 런타임 개념과 용어 |
| [[05 튜토리얼\|05-tutorial]] | 신규 기여자용 따라 읽기 가이드 |
| [[06 클론 코딩\|06-clone-coding]] | 최소 버전 구현 순서와 참고 파일 |
| [[07 구현 체크리스트\|07-implementation-checklist]] | 기능 개발 및 검증 체크리스트 |

## 모듈 분석

| 모듈 | 설명 |
|------|------|
| [[인증과 플러그인 로딩\|module-auth-plugin-loading]] | 이 모듈은 HTTP 요청이 어떤 권한으로 실행되는지 결정하고, 외부 확장인 plugin이 어떤 skill/MCP를 노출할 수 있는지 안전하게 정리하는 경계 계층이다. |
| [[자동화, 게이트웨이, 브라우저 실행\|module-automation-gateway-browser]] | 이 모듈은 채팅 요청과 분리된 비동기 실행 계층이다. 자연어 일정, 운영 cleanup approval, background agent run, 브라우저 site flow 실행을 각각 파일 기반 상태와 runtime state로 연결한다. |
| [[클라이언트와 TUI\|module-client-tui]] | 이 모듈은 터미널 사용자가 TARS와 상호작용하는 표면이다. 하나는 Bubble Tea 기반 TUI이고, 다른 하나는 다른 Go 코드에서도 재사용할 수 있는 HTTP/SSE SDK다. |
| [[설정 로딩과 Doctor 진단\|module-configuration-doctor]] | 이 모듈은 "앱이 어떤 설정으로 실행되는가"와 "그 설정이 실제로 실행 가능한가"를 분리해서 다룬다. `internal/config/*`는 값을 해석하고 정규화하며, `tars doctor`는 스타터 workspace, BYOK, gateway executor, CLI 의존성까지 진단한다. |
| [[엔트리포인트\|module-entrypoints]] | 이 영역은 입력 플래그와 환경 변수를 런타임 옵션으로 바꾸는 얇은 레이어다. 실제 기능 구현은 대부분 `internal/*`로 내려간다. |
| [[확장과 툴링\|module-extensions-tools]] | 이 모듈은 "TARS가 왜 단순 채팅 앱이 아닌가"를 설명하는 부분이다. 스킬, 플러그인, MCP 서버, 워크스페이스 문서, 툴 레지스트리, LLM 공급자 추상화가 여기서 한데 묶인다. |
| [[호스트 서비스와 외부 경계\|module-external-integrations]] | 이 모듈은 TARS가 로컬 Go 프로세스 바깥 세계와 맞닿는 경계를 정리한다. macOS launchd 서비스 설치, 브라우저 확장과 CDP 클라이언트 사이의 relay, 사람이 입력하는 OTP 대기 흐름, 외부 LLM provider용 OAuth credential과 transport adapter가 여기 묶인다. |
| [[프로젝트 오토파일럿과 대시보드\|module-project-autopilot-dashboard]] | 이 모듈은 채팅으로 시작한 프로젝트를 workspace 문서 집합으로 바꾸고, background supervisor가 task를 dispatch/recover 하며, 서버가 그 상태를 dashboard로 노출하는 계층이다. 한마디로 말하면 "문서 기반 PM workflow 엔진"이다. |
| [[Project Swarm Dogfooding\|module-project-swarm-dogfooding]] | 모듈 분석 문서 |
| [[서버와 채팅 파이프라인\|module-server-chat-pipeline]] | 이 모듈은 TARS 서버의 중심이다. 설정을 읽고, 워크스페이스를 준비하고, HTTP API를 열고, `/v1/chat` 요청을 실제 agent 실행으로 연결한다. |
| [[워크스페이스와 영속 데이터\|module-workspace-data]] | 이 모듈은 로컬 파일 시스템 위에 앱 상태를 저장하고 재사용하는 계층이다. 저장소를 읽다 보면 HTTP 핸들러보다 이 계층이 더 중요한 경우가 많다. 왜냐하면 프롬프트, 세션, 사용량, 프로젝트 정책이 모두 여기에서 나온다. |
