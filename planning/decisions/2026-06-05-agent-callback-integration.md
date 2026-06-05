# Decision: Agent callback 통신 방식

## Status

superseded

Superseded by: [BE-Agent gRPC 통신 방식](2026-06-05-be-agent-grpc.md)

## Context

끝말잇기 단어 판정과 AI 단어 생성은 LLM 처리 지연이 발생할 수 있다. BE 서버가 Agent 서버의 HTTP 응답을 동기적으로 기다리는 방식만 사용하면, 게임 진행 중 판정 대기 상태와 타임아웃 처리가 모호해질 수 있다.

## Decision

BE 서버와 Agent 서버의 AI 처리 통신은 비동기 callback 방식으로 설계한다.

이 결정은 이후 BE-Agent 통신을 gRPC로 확정하면서 대체되었다. 이 문서는 의사결정 이력을 남기기 위해 보존한다.

1. BE 서버는 사용자의 단어 제출 또는 AI 턴 발생 시 Agent 서버에 작업 요청을 보낸다.
2. BE 서버는 Agent 작업 요청 상태를 저장하고 클라이언트에 판정 중 상태를 소켓으로 알린다.
3. Agent 서버는 판정 또는 생성 처리를 완료한 뒤 BE 서버의 내부 callback API를 호출한다.
4. BE 서버는 callback payload를 검증하고 DB에 저장한 뒤, 해당 방에 소켓 이벤트로 결과를 브로드캐스트한다.
5. BE 서버는 Agent 서버에 callback 수신 여부만 HTTP 응답으로 돌려준다.

## Rationale

이 방식은 Agent 서버의 처리 시간이 길어져도 BE 서버가 게임 상태의 최종 권한을 유지하게 한다. 또한 클라이언트는 BE 서버의 소켓 이벤트만 구독하면 되므로, Agent 서버가 클라이언트와 직접 연결될 필요가 없다.

## Consequences

- Positive: LLM 처리 지연을 판정 중 상태로 표현하기 쉽고, Agent 서버 장애가 클라이언트 소켓 구조에 직접 영향을 주지 않는다.
- Positive: BE 서버가 DB 저장, 턴 전환, 소켓 브로드캐스트를 한곳에서 통제할 수 있다.
- Negative: 중복 결과 처리, callback 인증, 늦게 도착한 결과 무시 정책이 필요하다.
- Follow-up: 이 방식은 gRPC 결정으로 대체되었으므로 추가 구체화하지 않는다.
