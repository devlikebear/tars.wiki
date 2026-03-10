# TARS 저장소 개요

TARS는 Go로 작성된 local-first 자동화 런타임이다. 하나의 저장소 안에 터미널 클라이언트, 로컬 HTTP 서버, 에이전트 루프, 워크스페이스 저장소, 스킬/플러그인/MCP 확장, 브라우저 자동화, macOS 보조 런타임이 함께 들어 있다.

가장 먼저 봐야 할 진입점은 네 곳이다.

- `cmd/tars/main.go`: 루트 Cobra 명령이다. 기본 동작은 클라이언트 실행이고 `serve`, `assistant`, `version` 서브커맨드를 붙인다.
- `cmd/tars/client_main.go`: CLI 플래그를 `internal/tarsclient.Run` 옵션으로 변환한다.
- `cmd/tars/server_main.go`: 서버 플래그를 `internal/tarsserver.Serve`에 넘긴다.
- `cmd/tars/assistant_main.go`: 음성 보조 기능과 LaunchAgent 설치를 위한 보조 진입점이다.

코어 사용자 흐름은 "입력 -> 프롬프트 조립 -> 툴 주입 -> LLM 호출 -> 결과 저장"이다.

1. 클라이언트 또는 SDK가 `/v1/chat`으로 메시지를 보낸다.
2. 서버가 세션과 프로젝트 문맥을 해석하고 transcript를 읽는다.
3. `internal/prompt/builder.go`가 워크스페이스 문서와 메모리를 읽어 시스템 프롬프트를 만든다.
4. `internal/tarsserver/helpers_build_tools.go`와 `internal/extensions/manager.go`가 툴, skill, plugin, MCP 확장을 준비한다.
5. `internal/agent/loop.go`가 LLM 응답과 tool-calling을 반복 실행한다.
6. 응답은 `internal/session/transcript.go`를 통해 JSONL transcript에 저장되고, 메모리 훅이 후처리를 수행한다.

HTTP 요청은 채팅 로직에 들어가기 전에 인증 미들웨어를 지난다.

- `internal/tarsserver/middleware.go`: API 미들웨어 조립 지점이다.
- `internal/serverauth/middleware.go`: auth mode, bearer token, admin path, workspace binding, loopback 예외를 판정한다.

확장 계층은 skill만 읽는 단순 구조가 아니다.

- `internal/plugin/loader.go`: plugin manifest를 읽어 skill 디렉터리와 MCP 서버를 추출한다.
- plugin은 경로 탈출을 막기 위해 skill 디렉터리를 plugin root 내부로 제한한다.
- plugin snapshot 결과는 다시 `internal/extensions/manager.go`로 흘러가 skill/plugin/MCP 통합 snapshot이 된다.

저장소를 이해할 때는 코드보다 먼저 "상태가 어디에 쌓이는가"를 같이 봐야 한다.

- `workspace/sessions/*`: 세션 메타데이터와 transcript가 저장된다.
- `workspace/memory/*`, `workspace/MEMORY.md`, `workspace/AGENTS.md`: 프롬프트와 장기 기억 입력원이다.
- `workspace/projects/*`: 프로젝트별 정책, 보고서, 허용 skill/tool 범위를 가진다.
- `workspace/usage/*`: 모델 사용량과 비용 제한이 저장된다.
- `workspace/_shared/*`: gateway, browser, voice 같은 공유 런타임 상태가 저장된다.
- `workspace/ops/*`, `workspace/schedule/*`: cleanup approval 이벤트와 일정 마이그레이션 흔적이 저장된다.

신규 기여자 기준으로 핵심 패키지는 다섯 묶음으로 보면 된다.

- `internal/tarsserver`: 서버 부트스트랩, HTTP 핸들러, 채팅 파이프라인, 백그라운드 매니저.
- `internal/tarsclient` + `pkg/tarsclient`: Bubble Tea TUI와 HTTP/SSE 클라이언트 SDK.
- `internal/agent`, `internal/tool`, `internal/llm`, `internal/prompt`: LLM 호출과 tool-calling 중심부.
- `internal/extensions`, `internal/skill`, `internal/plugin`, `internal/mcp`: 동적 확장 로딩 계층.
- `internal/session`, `internal/memory`, `internal/project`, `internal/usage`, `internal/cron`: 워크스페이스 영속화 계층.
- `internal/serverauth`: API 인증, 역할, workspace 문맥 바인딩 계층.
- `internal/gateway`, `internal/browser`, `internal/schedule`, `internal/ops`: 비동기 실행, 브라우저 자동화, 일정/운영 자동화 계층.
