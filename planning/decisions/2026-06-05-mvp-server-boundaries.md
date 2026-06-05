# Decision: MVP 서버 책임 분리

## Status

approved

## Context

해질녘 MVP는 AI가 섞인 실시간 끝말잇기 게임이다. 게임 진행에는 방 상태, 소켓 동기화, 턴 관리, DB 저장이 필요하고, AI 참가자 응답 생성과 단어 유효성 판정에는 LLM 호출이 필요하다.

## Decision

MVP 백엔드는 BE 서버와 Agent 서버로 역할을 분리한다.

- BE 서버는 PostgreSQL 연결, 방/참가자/턴/투표 상태 관리, 클라이언트 소켓 통신, Agent 서버 gRPC 호출을 담당한다.
- Agent 서버는 LLM 모델과 연결해 AI 참가자 단어 생성과 끝말잇기 유효성 판정을 수행한 뒤, gRPC 응답으로 결과를 반환한다.

## Rationale

게임 상태 관리와 LLM 처리를 분리하면 첫 사이클에서 각 서버의 책임이 명확해진다. BE 서버는 실시간 게임의 일관성과 저장을 책임지고, Agent 서버는 AI 품질과 판정 정책을 독립적으로 조정할 수 있다.

## Consequences

- Positive: 게임 진행 로직과 AI 처리 로직을 독립적으로 개발하고 디버깅할 수 있다.
- Negative: 서버 간 API 계약, 타임아웃, 재시도, 장애 처리 기준이 필요하다.
- Follow-up: [BE-Agent gRPC 통신 방식](2026-06-05-be-agent-grpc.md)에 따라 Agent 처리 지연/실패 시 BE 서버 처리 정책을 구체화한다.
