# User Flow: AI 끝말잇기 MVP 게임

## Summary

- Goal: 사용자가 익명 끝말잇기 게임을 진행한 뒤, 함께 플레이한 참가자 중 AI가 누구였는지 추리한다.
- Primary actor: 게임 참가자
- Trigger: 방에 필요한 참가자 수가 모이고 호스트 또는 시스템이 게임을 시작한다.
- Success outcome: 끝말잇기 라운드가 완료되고, 참가자들이 AI 정체를 투표한 뒤 결과를 확인한다.
- Related requirements: [AI 끝말잇기 MVP](../requirements/ai-word-chain-mvp.md)
- Related screens: [AI 끝말잇기 MVP 화면](../screens/ai-word-chain-mvp-screens.md)
- Related decisions: [MVP 서버 책임 분리](../decisions/2026-06-05-mvp-server-boundaries.md), [BE-Agent gRPC 통신 방식](../decisions/2026-06-05-be-agent-grpc.md)

## Assumptions

- 첫 사이클은 4명의 실제 사용자와 1명의 AI 참가자가 함께 플레이하는 5인 게임을 기준으로 한다.
- 게임 중 참가자는 익명 닉네임 또는 임시 표시명으로만 노출된다.
- AI 참가자도 다른 사용자와 동일한 턴 규칙을 따른다.
- 단어 정답 여부, 끝말 연결 여부, 금칙어 또는 중복 여부 판단은 Agent 서버의 AI 판정에 위임한다.
- 실시간 게임 진행은 BE 서버의 소켓 통신을 통해 처리한다.

## Preconditions

- 사용자는 게임 방에 입장해 있어야 한다.
- 게임 시작에 필요한 실제 사용자 수가 충족되어야 한다.
- BE 서버는 방 상태와 참가자 상태를 관리할 수 있어야 한다.
- Agent 서버는 BE 서버 전용 내부 통신으로 AI 참가자 응답 생성과 단어 판정을 처리할 수 있어야 한다.

## Main Flow

| Step | User Action | System Response | Notes |
| --- | --- | --- | --- |
| 1 | 사용자가 게임 방에 입장한다. | BE 서버가 방 참가자 목록과 대기 상태를 갱신한다. | 사용자는 익명 표시명으로 보인다. |
| 2 | 필요한 사용자 수가 모이면 게임을 시작한다. | BE 서버가 AI 참가자 1명을 추가하고 턴 순서를 생성한다. | AI 여부는 게임 중 숨긴다. |
| 3 | 현재 턴 참가자가 제한 시간 안에 단어를 입력한다. | BE 서버가 입력을 저장하고 Agent 서버에 단어 판정을 요청한다. | 판정 중 상태를 먼저 보여준다. |
| 4 | Agent 서버가 단어를 판정한다. | Agent 서버가 판정 결과를 BE 서버에 반환한다. | 판정 대상: 끝말 연결, 유효 단어, 중복 여부. |
| 5 | BE 서버가 판정 결과를 처리한다. | BE 서버가 결과를 저장하고 방 참가자에게 소켓으로 브로드캐스트한다. | 유효하면 다음 턴으로 이동한다. |
| 6 | AI 참가자 턴이 되면 시스템이 단어 생성을 요청한다. | BE 서버가 Agent 서버에 AI 단어 생성을 요청한다. | 사용자는 AI 턴인지 알 수 없다. |
| 7 | Agent 서버가 AI 단어를 생성한다. | Agent 서버가 생성 단어를 BE 서버에 반환한다. | BE 서버는 AI 단어를 AI 참가자의 입력처럼 저장하고 다시 판정한다. |
| 8 | 정해진 종료 조건에 도달한다. | BE 서버가 게임 진행을 종료하고 AI 정체 투표 단계로 전환한다. | 종료 조건은 MVP에서 단순화한다. |
| 9 | 각 사용자가 AI로 의심되는 참가자를 선택한다. | BE 서버가 투표를 수집하고 결과 공개를 준비한다. | 자기 자신 투표 가능 여부는 미정이다. |
| 10 | 투표가 끝난다. | 시스템이 실제 AI, 사용자별 추리 결과, 전체 정답률을 공개한다. | MVP에서는 점수화는 선택 사항이다. |

## Alternate Flows

| Case | Condition | Flow | Result |
| --- | --- | --- | --- |
| A1 | 사용자가 제한 시간 안에 단어를 입력하지 않음 | BE 서버가 시간 초과를 기록하고 실패 처리 또는 턴 스킵을 수행한다. | 다음 턴으로 진행하거나 게임 종료 조건을 평가한다. |
| A2 | Agent 서버가 단어를 무효로 판정 | BE 서버가 무효 사유를 표시하고 해당 턴을 실패 처리한다. | MVP에서는 재입력 없이 다음 턴 처리로 단순화한다. |
| A3 | Agent 서버 처리가 지연됨 | BE 서버가 대기 상태를 유지하거나 해당 턴을 실패 또는 스킵 처리한다. | 게임 전체가 멈추지 않아야 한다. |
| A4 | Agent 서버 결과가 현재 게임 상태와 맞지 않음 | BE 서버가 현재 턴과 게임 진행 상태를 확인한다. | 이미 지나간 턴이나 종료된 게임에는 반영하지 않는다. |
| A5 | Agent 서버 호출 실패 | BE 서버가 재시도 가능 여부를 판단하고 실패 상태를 소켓으로 알린다. | 재시도와 실패 안내 정책이 필요하다. |
| A6 | 사용자가 게임 중 이탈 | BE 서버가 이탈 상태를 반영하고 게임 지속 가능 여부를 판단한다. | MVP에서는 이탈자를 실패 처리하고 진행 지속을 우선한다. |

## Edge Cases

- 동음이의어, 두음법칙, 외래어, 사투리, 고유명사 허용 범위는 MVP 정책으로 별도 확정이 필요하다.
- Agent 서버 응답이 지연되면 클라이언트에는 판정 중 상태가 보여야 한다.
- Agent 서버는 BE 서버와만 소통하는 내부 서버로 다룬다.
- 같은 단어가 다른 띄어쓰기나 표기로 들어온 경우 중복 판단 기준이 필요하다.
- AI가 지나치게 완벽하거나 부자연스럽게 행동하면 게임의 추리 재미가 떨어질 수 있다.

## Flowchart

```mermaid
flowchart TD
    A["방 입장"] --> B{"실제 사용자 4명 충족"}
    B -->|아니오| C["대기"]
    C --> B
    B -->|예| D["AI 참가자 1명 추가"]
    D --> E["익명 턴 순서 생성"]
    E --> F{"현재 턴 주체"}
    F -->|사용자| G["사용자 단어 입력"]
    F -->|AI| H["Agent 서버에 AI 단어 생성 요청"]
    H --> R["AI 단어를 AI 참가자 입력으로 저장"]
    G --> P["BE 서버가 판정 중 상태 브로드캐스트"]
    R --> P
    P --> I["Agent 서버에 단어 판정 요청"]
    I --> Q["Agent 서버가 판정 결과 반환"]
    Q --> J{"유효한 단어"}
    J -->|예| K["다음 턴 진행"]
    J -->|아니오| L["실패 처리"]
    K --> M{"종료 조건 충족"}
    L --> M
    M -->|아니오| F
    M -->|예| N["AI 정체 투표"]
    N --> O["AI 정체와 투표 결과 공개"]
```

## Sequence: 게임 시작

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

## Completion Criteria

- 4명의 실제 사용자와 1명의 AI가 같은 방에서 끝말잇기 턴을 주고받을 수 있다.
- 게임 중에는 AI 정체가 노출되지 않는다.
- Agent 서버가 반환한 단어 유효/무효 판정 결과가 모든 참가자에게 동기화된다.
- 게임 종료 후 참가자는 AI 후보를 투표할 수 있다.
- 투표 완료 후 실제 AI와 추리 결과가 공개된다.

## Open Questions

- MVP 종료 조건은 턴 수 고정, 실패 횟수, 제한 시간 중 무엇으로 할 것인가?
- 끝말잇기 판정 정책에서 두음법칙, 고유명사, 외래어, 사전 등재 여부를 어디까지 허용할 것인가?
- 사용자별 점수와 랭킹을 첫 사이클에 포함할 것인가?
- AI는 매 게임마다 같은 성격으로 행동할 것인가, 참가자처럼 랜덤 스타일을 가질 것인가?
- AI 정체 투표에서 자기 자신 투표를 허용할 것인가?
