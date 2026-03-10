# 기술 스택

## 언어와 빌드

- Go `1.25.6`: `go.mod` 기준 단일 모듈 저장소다.
- Makefile 기반 실행 흐름: `make dev-serve`, `make dev-tars`, `make build-bins` 같은 개발 커맨드를 제공한다.

## CLI와 UI

- `spf13/cobra`: `cmd/tars/*.go`에서 CLI 명령 트리를 만든다.
- `charmbracelet/bubbletea`, `bubbles`, `lipgloss`: `internal/tarsclient` TUI를 구성한다.

## HTTP와 스트리밍

- `net/http`: 서버와 SDK가 모두 표준 라이브러리 위에 있다.
- SSE: `pkg/tarsclient/client.go`의 `StreamSSE`와 `StreamChat`이 스트리밍 채팅과 이벤트 구독을 담당한다.

## 인증과 보안 경계

- SHA-256 + constant-time compare: `internal/serverauth/middleware.go`에서 bearer token 비교에 사용한다.
- 경로 기반 권한 분기: admin path, skip path, loopback 판정을 별도 matcher로 관리한다.

## LLM 계층

- 공통 인터페이스: `internal/llm/provider.go`
- 공급자 지원: OpenAI 호환, Gemini OpenAI 호환, Gemini Native, Anthropic, OpenAI Codex OAuth
- 인증 보조: `internal/auth/*`

## 자동화와 스케줄링

- `robfig/cron/v3`: cron 표현식 파싱과 스케줄 실행
- 자체 heartbeat, schedule, ops, gateway 런타임이 Go 루프로 구현되어 있다.
- 자연어 일정 해석: `internal/scheduleexpr/*`

## 확장 시스템

- skill 로딩: `internal/skill/*`
- plugin 로딩: `internal/plugin/*`
- 파일 감시: `fsnotify`
- MCP 서버 통신: `internal/mcp/client.go`
- plugin manifest: JSON 기반 `tars.plugin.json`

## 브라우저 자동화

- Playwright 기반 런타임: `internal/browser/service.go`
- Node subprocess bridge: `internal/browser/playwright_exec.go`가 `scripts/playwright_browser_runner.mjs`를 호출한다.
- Node.js는 브라우저 런타임 설치 시에만 추가로 필요하다.

## 로깅과 설정

- `rs/zerolog`: 구조화 로그
- `gopkg.in/yaml.v3`: 설정 파일 로딩
- `.env` + `.env.secret` + YAML + 환경 변수 병합

## 저장 방식

- 세션 transcript: JSONL
- 프로젝트 문서: Markdown frontmatter 스타일 문서
- 사용량/제한: JSON
- 연구 보고서: Markdown + `summary.jsonl`

## 이 저장소의 기술적 성격

TARS는 프레임워크 중심 앱이라기보다 "Go 표준 라이브러리 + 작은 라이브러리 조합"에 가깝다. 핵심 복잡도는 프레임워크가 아니라 로컬 워크스페이스 파일, 프롬프트 조립, 툴 주입, 백그라운드 런타임 관리에서 나온다.
