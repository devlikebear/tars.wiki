# TARS 코드베이스 분석

> 세션: `refactor-guide-20260402-131107`
> 생성일: 2026-04-02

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
| [[인증과 플러그인 로딩\|module-auth-plugin-loading]] | 이 모듈은 HTTP 요청이 어떤 권한으로 실행되는지 결정하고, 외부 확장인 plugin과 내장 Go plugin이 어떤 skill/MCP/tool/HTTP route를 노출할 수 있는지 안전하게 정리하는 경계 계층이다. |
| [[자동화, 게이트웨이, 브라우저 실행\|module-automation-gateway-browser]] | 이 모듈은 채팅 요청과 분리된 비동기 실행 계층이다. 자연어 일정, 운영 cleanup approval, background agent run, channel surface, report surface, 브라우저 site flow 실행을 각각 파일 기반 상태와 runtime state로 연결한다. |
| [[클라이언트와 TUI\|module-client-tui]] | 이 모듈은 CLI 사용자가 TARS와 상호작용하는 표면이다. 현재 헤드에서는 interactive Bubble Tea TUI가 제거됐고, one-shot 채팅과 로컬 런타임 제어 커맨드, 그리고 다른 Go 코드에서도 재사용할 수 있는 HTTP/SSE SDK가 중심이다. |
| [[설정 로딩과 Doctor 진단\|module-configuration-doctor]] | 이 모듈은 "앱이 어떤 설정으로 실행되는가"와 "그 설정이 실제로 실행 가능한가"를 분리해서 다룬다. `internal/config/*`는 값을 해석하고 정규화하며, `tars doctor`는 starter workspace, BYOK, gateway executor, CLI 의존성까지 진단한다. |
| [[엔트리포인트\|module-entrypoints]] | 이 영역은 입력 플래그와 환경 변수를 런타임 옵션으로 바꾸는 얇은 레이어다. 실제 기능 구현은 대부분 `internal/*`로 내려간다. 현재 헤드에서는 루트 명령의 기본 동작이 더 이상 TUI 실행이 아니라 웹 콘솔 열기라는 점이 중요하다. |
| [[확장과 툴링\|module-extensions-tools]] | 이 모듈은 "TARS가 왜 단순 채팅 앱이 아닌가"를 설명하는 부분이다. skill, plugin, built-in plugin, MCP 서버, 워크스페이스 문서, 툴 레지스트리, HTTP route, LLM 공급자 추상화가 여기서 한데 묶인다. |
| [[호스트 서비스와 외부 경계\|module-external-integrations]] | 이 모듈은 TARS가 로컬 Go 프로세스 바깥 세계와 맞닿는 경계를 정리한다. macOS launchd 서비스 설치, 브라우저 확장과 CDP 클라이언트 사이의 relay, 사람이 입력하는 OTP 대기 흐름, 외부 LLM provider용 credential/transport adapter가 여기 묶인다. |
| [[프로젝트 오토파일럿과 대시보드\|module-project-autopilot-dashboard]] | 이 모듈은 채팅으로 시작한 프로젝트를 workspace 문서 집합으로 바꾸고, backlog planning과 task dispatch/review를 수행하며, heartbeat 후크가 autonomous project를 진전시키고, 서버가 그 상태를 콘솔/대시보드로 노출하는 계층이다. 한마디로 말하면 "문서 기반 PM workflow 엔진"이다. |
| [[Project Swarm Dogfooding\|module-project-swarm-dogfooding]] | 모듈 분석 문서 |
| [[Semantic Memory\|module-semantic-memory]] | 이 모듈은 explicit experience, transcript compaction summary, project 문서를 embedding 기반으로 다시 찾게 만드는 보조 기억 계층이다. 기존 파일 기반 memory를 대체하지 않고, prompt/tool 쪽 retrieval 품질을 높이는 추가 인덱스 역할을 한다. |
| [[서버와 채팅 파이프라인\|module-server-chat-pipeline]] | 이 모듈은 TARS 서버의 중심이다. 설정을 읽고, 워크스페이스를 준비하고, HTTP API와 웹 콘솔을 열고, `/v1/chat` 요청을 실제 agent 실행으로 연결한다. 현재 헤드에서는 chat policy와 SSE streaming이 별도 파일로 분리됐고, built-in plugin HTTP route도 이 레이어를 통해 서버에 붙는다. |
| [[Skill Hub 배포\|module-skillhub-distribution]] | 이 모듈은 원격 registry에서 skill과 plugin을 검색하고, workspace에 설치하고, 설치 상태를 추적하는 배포 계층이다. runtime loader와는 별개로 "무엇을 내려받을지"를 결정한다. |
| [[워크스페이스와 영속 데이터\|module-workspace-data]] | 이 모듈은 로컬 파일 시스템 위에 앱 상태를 저장하고 재사용하는 계층이다. 프롬프트, 세션, 사용량, 프로젝트 정책, background runtime 상태가 모두 여기에서 나온다. |
