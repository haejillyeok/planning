# Decision: BE-Agent gRPC 통신 방식

## Status

approved

## Context

Agent 서버는 클라이언트와 직접 소통하지 않고 BE 서버와만 통신하는 내부 AI worker 서버다. Agent 서버의 핵심 책임은 끝말잇기 단어 유효성 판정과 AI 참가자 단어 생성이며, 이는 이벤트 브로드캐스트보다 내부 서버 간 작업 호출에 가깝다.

## Decision

BE 서버와 Agent 서버의 내부 통신은 gRPC로 설계한다.

- Client와 BE 서버는 게임 진행을 위해 Socket.IO 또는 WebSocket을 사용한다.
- BE 서버와 Agent 서버는 gRPC를 기본 통신 방식으로 사용한다.
- BE 서버는 Agent 서버에 AI 프로필 생성, AI 단어 생성, 단어 판정을 요청한다.
- Agent 서버는 gRPC 응답으로 판정 결과 또는 AI 생성 단어를 반환한다.
- BE 서버는 gRPC 응답을 검증하고 DB에 저장한 뒤, 클라이언트 방에 소켓 이벤트로 브로드캐스트한다.

## Rationale

gRPC는 BE-Agent 사이의 내부 작업 요청과 결과 반환을 명확하게 나누기 좋다. Agent 서버가 클라이언트용 실시간 서버가 아니라 AI 작업 처리기라면, 소켓 이벤트보다 책임 경계가 단순하다.

## Consequences

- Positive: BE 서버와 Agent 서버의 책임을 분리해 기획 흐름을 설명하기 쉽다.
- Positive: BE 서버가 Agent 처리 지연, 실패, 결과 반영 여부를 기준으로 게임 상태를 통제하기 쉽다.
- Positive: Agent 서버 구현 언어가 BE 서버와 달라도 통신 계약을 유지하기 쉽다.
- Negative: 구현 단계에서는 gRPC 운영과 장애 처리 기준을 별도로 정해야 한다.
- Follow-up: 구현 계획에서 Agent 서버에 요청할 작업 종류와 실패 시 사용자 경험을 구체화한다.
