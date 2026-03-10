# 아키텍처

## 1. 진입 레이어

루트 명령은 `cmd/tars/main.go` 한 파일에 모인다. 여기서 실제 비즈니스 로직을 거의 수행하지 않고, 환경 변수 로딩과 Cobra 명령 연결만 처리한다.

- 클라이언트 경로: `cmd/tars/client_main.go` -> `internal/tarsclient/client_main.go`
- 서버 경로: `cmd/tars/server_main.go` -> `internal/tarsserver/main.go`
- 보조 런타임 경로: `cmd/tars/assistant_main.go` -> `internal/assistant/runtime.go`

## 2. 서버 부트스트랩 레이어

`internal/tarsserver/main.go`의 `Serve`는 서버 실행의 단일 진입점이다. 여기서 로거를 만들고 내부 root command를 실행한다.

실제 의존성 조립은 `internal/tarsserver/main_bootstrap.go`에 있다.

- `internal/config/load.go`: YAML + env + defaults 순서로 설정을 합친다.
- `internal/memory/workspace.go`: 워크스페이스 기본 파일과 디렉터리를 보장한다.
- `internal/session/session.go`: 세션 인덱스 저장소를 만든다.
- `internal/usage/tracker.go`: 비용 추적기와 제한 정책을 만든다.
- `internal/llm/provider.go`: 공급자별 LLM 클라이언트를 생성한다.

서버는 이 단계에서 "로컬 상태 저장소"를 먼저 준비하고, 그다음에야 LLM과 외부 확장을 붙인다.

## 3. HTTP API 레이어

`internal/tarsserver/main_serve_api.go`가 API 서버와 백그라운드 런타임을 묶는다.

- 세션, 프로젝트, 사용량, cron, schedule, gateway, browser, events 같은 핸들러를 하나의 mux 아래 둔다.
- cron manager, watchdog, telegram poller, gateway runtime 같은 백그라운드 작업도 여기서 시작된다.
- API 실행과 heartbeat loop 실행이 같은 저장소 안에 있지만, 옵션에 따라 서로 독립적으로 동작할 수 있다.

이 레이어의 진입 직후에는 인증 미들웨어가 붙는다.

- `internal/tarsserver/middleware.go`: API 공통 미들웨어를 조립한다.
- `internal/serverauth/middleware.go`: 인증 모드와 경로별 권한 요구사항을 계산한다.

권한 판단 규칙은 네 가지 축으로 나뉜다.

- auth mode: `off`, `external-required`, `required`
- path policy: skip path, admin path
- token role: legacy/admin/user bearer token
- workspace scope: 요청 헤더 또는 기본 workspace binding

`external-required` 모드에서는 loopback 요청만 토큰 없이 허용하고, admin path는 항상 admin role을 요구한다.

## 4. 채팅 실행 레이어

채팅 파이프라인은 네 파일로 나눠 읽으면 된다.

- `internal/tarsserver/handler_chat.go`: HTTP 요청 수신, SSE 스트림 시작, 최종 저장.
- `internal/tarsserver/handler_chat_context.go`: 세션/프로젝트/프롬프트/툴 주입 상태 조립.
- `internal/tarsserver/handler_chat_execution.go`: `agent.Loop` 실행과 스트리밍 delta 전달.
- `internal/tarsserver/handlers.go`: 공용 helper, prompt 조립, skill 해석, 상태 이벤트 포맷.

실제 호출 흐름은 다음과 같다.

```text
User or TUI
  -> pkg/tarsclient.Client.StreamChat
  -> POST /v1/chat
  -> prepareChatRunState
     -> session resolve
     -> transcript load
     -> project resolve
     -> prompt.BuildResultFor
     -> buildChatToolRegistry
     -> resolveInjectedToolSchemas
  -> agent.Loop.Run
     -> llm.Client.Chat
     -> tool.Registry.Execute
  -> transcript append + memory hook
  -> SSE done
```

## 5. LLM + Tooling 레이어

에이전트 중심부는 다음 조합이다.

- `internal/agent/loop.go`: LLM 응답과 tool call을 반복 실행한다.
- `internal/tool/tool.go`: 런타임 툴 레지스트리와 schema 변환을 담당한다.
- `internal/tarsserver/helpers_build_tools.go`: cron, heartbeat, gateway, browser, web, apply_patch 같은 툴을 설정값에 맞춰 켠다.
- `internal/llm/provider.go`: OpenAI 계열, Gemini, Anthropic 같은 공급자를 공통 인터페이스로 감싼다.
- `internal/prompt/builder.go`: 워크스페이스 파일과 관련 메모리를 읽어 시스템 프롬프트를 만든다.

핵심 포인트는 "프롬프트와 툴이 모두 워크스페이스 상태에 영향을 받는다"는 점이다. 이 저장소는 단순 챗봇이 아니라, 워크스페이스 문서와 로컬 파일 구조를 운영 인터페이스로 본다.

## 6. 확장 레이어

`internal/extensions/manager.go`가 확장 통합 허브다.

- skill: `internal/skill/loader.go`
- plugin: `internal/plugin/loader.go`
- MCP: `internal/mcp/client.go`

reload 후에는 하나의 `Snapshot`으로 skill 목록, plugin 목록, MCP 서버, 진단 메시지를 제공한다. 서버는 이 snapshot을 채팅 프롬프트와 tool registry에 반영한다.

plugin 로딩은 단순 manifest 수집이 아니라 보안 제약을 포함한다.

- manifest 파일은 `tars.plugin.json`이 우선이고 legacy 이름도 허용된다.
- plugin이 노출하는 skill 경로는 plugin root 밖으로 escape할 수 없다.
- plugin이 선언한 MCP 서버는 이름 기준으로 dedupe된다.

## 7. 상태/영속화 레이어

워크스페이스 저장은 여러 작은 패키지로 쪼개져 있다.

- `internal/session/session.go`: 세션 인덱스
- `internal/session/transcript.go`: JSONL transcript append/read
- `internal/session/compaction.go`: 오래된 대화를 compaction summary로 압축
- `internal/project/store.go`: 프로젝트 문서 저장
- `internal/usage/tracker.go`: 사용량/비용 추적
- `internal/cron/manager.go`: 주기 작업 실행
- `internal/schedule/store.go`: 자연어 일정과 cron job을 연결하는 저장소
- `internal/ops/manager.go`: 상태 조회와 cleanup approval 흐름
- `internal/research/service.go`: 프로젝트 리서치 보고서 저장

이 구조 덕분에 "메타데이터는 파일로 저장하고, 실행 로직은 메모리에서 조립"하는 local-first 패턴이 유지된다.

## 8. 비동기 실행과 브라우저 레이어

`internal/gateway/*`와 `internal/browser/*`는 채팅 API와 별도로 오래 사는 실행 경로를 제공한다.

- `internal/gateway/runtime_run_bootstrap.go`: run을 accepted 상태로 등록하고 worker session을 정한다.
- `internal/gateway/runtime_run_execute.go`: accepted -> running -> completed/failed/canceled 전이를 처리한다.
- `internal/gateway/runtime_persist.go`: run/channel snapshot을 저장하고 재시작 시 복구한다.
- `internal/browser/service.go`: 사이트 flow를 읽고 login/check/run API를 제공한다.
- `internal/browser/playwright_exec.go`: 실제 브라우저 제어는 Node + Playwright 스크립트로 위임한다.

즉, 브라우저 기능은 Go 안에 직접 임베드된 엔진이 아니라 "Go 서비스 레이어 + Node 실행기" 2단 구조다.
