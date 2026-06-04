# User Flow: Title

## Summary

- Goal:
- Primary actor:
- Trigger:
- Success outcome:
- Related requirements:
- Related screens:
- Related decisions:

## Preconditions

- 사용자가 이 흐름에 들어오기 전에 만족해야 하는 조건을 적습니다.

## Main Flow

| Step | User Action | System Response | Notes |
| --- | --- | --- | --- |
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |

## Alternate Flows

| Case | Condition | Flow | Result |
| --- | --- | --- | --- |
| A1 |  |  |  |

## Edge Cases

- 예외 상황과 처리 기준을 적습니다.

## Flowchart

```mermaid
flowchart TD
    A["진입"] --> B{"조건 확인"}
    B -->|가능| C["핵심 행동"]
    B -->|불가| D["예외 안내"]
    C --> E["완료"]
```

## Sequence

```mermaid
sequenceDiagram
    actor User as 사용자
    participant App as 서비스
    User->>App: 행동 요청
    App-->>User: 결과 응답
```

## Completion Criteria

- 사용자가 목표를 완료했다고 판단할 수 있는 기준을 적습니다.

## Open Questions

- 아직 결정되지 않은 질문을 적고, 해결되면 관련 결정 문서로 옮깁니다.
