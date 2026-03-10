# 용어집

## Workspace

TARS가 상태를 저장하는 루트 디렉터리다. `internal/memory/workspace.go`가 기본 구조를 보장한다.

## Session

대화 단위 메타데이터다. `internal/session/session.go`에서 생성하고, 최신 사용 시간과 프로젝트 연결 정보를 함께 관리한다.

## Transcript

세션별 대화 로그 JSONL 파일이다. `internal/session/transcript.go`가 append/read를 담당한다.

## Compaction Summary

길어진 transcript를 줄일 때 넣는 시스템 메시지다. `internal/session/compaction.go`가 오래된 메시지를 요약해 최근 문맥만 남긴다.

## Project

프로젝트별 목적, 허용 skill/tool, Git 저장소 정보, 추가 지침을 담는 문서 단위다. `internal/project/store.go`가 저장한다.

## Skill

사용자나 에이전트가 호출할 수 있는 작업 지침 문서다. `internal/skill/loader.go`가 `SKILL.md`를 읽어 메타데이터와 본문을 로드한다.

## Plugin

skill 디렉터리, MCP 서버, 추가 동작을 묶는 확장 단위다. `internal/extensions/manager.go`가 skill과 함께 snapshot으로 관리한다.

## MCP Server

Model Context Protocol 서버다. `internal/mcp/client.go`가 subprocess를 띄워 툴 목록과 호출을 관리한다.

## Tool Registry

LLM에 노출할 툴과 실행 함수를 보관하는 런타임 저장소다. `internal/tool/tool.go`에 있다.

## Agent Loop

LLM 호출과 tool call을 반복 실행하는 코어 루프다. `internal/agent/loop.go`가 반복 횟수, 중복 호출 보호, 상태 훅을 관리한다.

## Gateway Runtime

비동기 agent run, 채널 메시지, 브라우저 연동 상태를 묶는 런타임이다. `internal/gateway/runtime.go`가 기본 생성기다.

## Heartbeat

정해진 시간대에 실행되는 자율 점검 루틴이다. 서버 실행 모드와 automation tool에서 재사용된다.
