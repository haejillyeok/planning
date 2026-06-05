# BE-Agent gRPC 시퀀스

---
type: concept
status: draft
updated: 2026-06-05
sources:
  - ../../../planning/user-flows/ai-word-chain-mvp-game.md
  - ../../../planning/requirements/ai-word-chain-mvp.md
  - ../../../planning/decisions/2026-06-05-be-agent-grpc.md
---

## Summary

해질녘 MVP의 실시간 게임 진행은 Client-BE 사이의 소켓과 BE-Agent 사이의 gRPC를 분리해서 본다. Agent 서버는 클라이언트와 직접 소통하지 않는 내부 AI worker이며, BE 서버만 Agent 서버의 gRPC를 호출한다.

핵심 원칙은 다음과 같다.

- BE 서버가 게임 상태의 유일한 주인이다.
- Agent 서버는 AI 프로필 생성, AI 단어 생성, 단어 판정 역할을 맡는다.
- Agent 서버의 응답은 곧바로 클라이언트에 가지 않고, BE 서버가 검증/저장한 뒤 소켓 이벤트로 브로드캐스트한다.
- 실제 사용자 턴과 AI 턴 모두 최종 단어 판정 단계를 통과한다.

## Responsibilities

| Area | Responsibility |
| --- | --- |
| Client | 방 입장, 단어 제출, 현재 턴/판정 중/결과/투표 상태 수신 |
| BE 서버 | 클라이언트 소켓, 방/턴/투표 상태 관리, PostgreSQL 저장, Agent 서버 호출, 결과 브로드캐스트 |
| Agent 서버 | LLM 호출, AI 프로필 생성, AI 단어 생성, 단어 유효성 판정 |
| PostgreSQL | 세션, 참가자, 턴, Agent RPC 호출 이력, 판정 결과, 투표 저장 |

## Sequence: 게임 시작

게임 시작 시점에는 실제 사용자 4명이 모인 뒤 BE 서버가 Agent 서버에 AI 참가자 프로필 생성을 요청한다. AI 여부는 클라이언트에 노출하지 않고, BE 서버는 익명 참가자 목록과 턴 순서를 저장한다.

```mermaid
sequenceDiagram
    actor User as 참가자
    participant Client as 클라이언트
    participant BE as BE 서버
    participant Agent as Agent 서버
    participant DB as PostgreSQL

    User->>Client: 방 입장
    Client->>BE: joinRoom
    BE->>DB: 방/참가자 상태 저장
    BE-->>Client: 참가자 상태 브로드캐스트
    BE->>Agent: AI 참가자 프로필 생성 요청
    Agent-->>BE: AI 참가자 프로필 응답
    BE->>DB: 게임 세션과 턴 순서 저장
    BE-->>Client: 게임 시작 브로드캐스트
```

## Sequence: 실제 사용자 턴

실제 사용자가 단어를 제출하면 BE 서버가 먼저 제출 상태를 저장한다. 이후 Agent 서버에 판정을 요청하고, 결과가 현재 게임 상태와 맞는지 확인한 뒤 저장하고 소켓으로 브로드캐스트한다.

```mermaid
sequenceDiagram
    actor User as 실제 사용자
    participant Client as 클라이언트
    participant BE as BE 서버
    participant Agent as Agent 서버
    participant DB as PostgreSQL

    BE-->>Client: 현재 턴 브로드캐스트
    User->>Client: 단어 입력
    Client->>BE: submitWord
    BE->>DB: 단어 제출 상태 저장
    BE-->>Client: 판정 중 상태 브로드캐스트
    BE->>Agent: 단어 판정 요청
    Agent-->>BE: 단어 판정 결과 반환
    BE->>BE: 현재 턴과 게임 상태 확인
    BE->>DB: 턴 결과 저장
    BE-->>Client: 턴 결과 브로드캐스트
    BE->>DB: 다음 턴 계산
    BE-->>Client: 다음 턴 브로드캐스트
```

## Sequence: AI 턴

AI 턴은 두 단계로 본다. 먼저 BE 서버가 Agent 서버에 AI 단어 생성을 요청하고, 그 단어를 AI 참가자의 제출처럼 저장한다. 이후 같은 단어를 다시 판정해 실제 사용자 턴과 동일한 판정/저장/브로드캐스트 경로를 탄다.

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant BE as BE 서버
    participant Agent as Agent 서버
    participant DB as PostgreSQL

    BE->>DB: 현재 턴이 AI 참가자인지 확인
    BE-->>Client: AI 참가자 턴 시작 브로드캐스트
    BE->>DB: AI 단어 생성 대기 상태 저장
    BE-->>Client: AI 입력 대기 상태 브로드캐스트
    BE->>Agent: AI 단어 생성 요청
    Agent-->>BE: AI 단어 생성 결과 반환
    BE->>BE: 현재 턴과 게임 상태 확인
    BE->>DB: AI 제출 단어 저장
    BE-->>Client: AI 단어 제출 브로드캐스트
    BE->>DB: AI 단어 판정 대기 상태 저장
    BE-->>Client: AI 단어 판정 중 상태 브로드캐스트
    BE->>Agent: 단어 판정 요청
    Agent-->>BE: 단어 판정 결과 반환
    BE->>BE: 현재 턴과 게임 상태 확인
    BE->>DB: AI 턴 결과 저장
    BE-->>Client: AI 단어와 턴 결과 브로드캐스트
    BE->>DB: 다음 턴 계산
    BE-->>Client: 다음 턴 브로드캐스트
```

## Sequence: AI 정체 투표

게임 종료 조건이 충족되면 BE 서버가 투표 단계로 전환한다. 투표는 Agent 서버를 거치지 않는다.

```mermaid
sequenceDiagram
    actor User as 참가자
    participant Client as 클라이언트
    participant BE as BE 서버
    participant DB as PostgreSQL

    BE-->>Client: AI 정체 투표 시작
    User->>Client: AI 후보 선택
    Client->>BE: voteAiIdentity
    BE->>DB: 투표 저장
    BE-->>Client: 결과 공개
```

## Planning Notes

기획 단계에서 합의할 Agent 역할은 세 가지다.

- AI 참가자 프로필 또는 플레이 스타일을 준비한다.
- AI 턴에 사용할 단어를 생성한다.
- 실제 사용자와 AI가 제출한 단어를 같은 기준으로 판정한다.

기획 단계에서 BE 역할은 네 가지다.

- 사용자에게 현재 턴과 판정 중 상태를 보여준다.
- Agent 서버에 필요한 AI 처리를 요청한다.
- Agent 처리 결과가 현재 게임 흐름에 반영 가능한지 판단한다.
- 결과를 저장하고 방 참가자에게 소켓으로 공개한다.

## Failure Handling Notes

- Agent 서버 처리가 오래 걸리면 BE 서버가 해당 턴을 실패 또는 스킵 처리한다.
- Agent 서버 결과가 현재 게임 흐름과 맞지 않으면 반영하지 않는다.
- Agent 서버 장애는 클라이언트 소켓 연결을 끊지 않는다. 클라이언트에는 판정 실패 또는 재시도 가능 상태를 소켓 이벤트로 알린다.
- AI 단어 생성에는 성공했지만 단어 판정이 무효라면, BE 서버는 AI 턴 실패로 처리하거나 재생성 정책을 적용해야 한다.

## Links

- Planning artifacts:
  - [AI 끝말잇기 MVP 게임](../../../planning/user-flows/ai-word-chain-mvp-game.md)
  - [AI 끝말잇기 MVP 요구사항](../../../planning/requirements/ai-word-chain-mvp.md)
  - [BE-Agent gRPC 통신 방식](../../../planning/decisions/2026-06-05-be-agent-grpc.md)
- Related wiki pages:
  - [열린 질문](../open-questions.md)

## Open Questions

- Agent 서버 처리 대기 시간은 어느 정도까지 허용할 것인가?
- AI 단어 생성 실패 시 재시도할 것인가, AI 턴 실패로 처리할 것인가?
- AI 단어 생성 후 단어 판정이 무효라면 재생성 기회를 줄 것인가?
- 단어 판정 정책에서 두음법칙, 고유명사, 외래어, 사전 등재 여부는 어디까지 허용할 것인가?
