# LLM Wiki Log

작업 이력을 시간순으로 기록합니다. 새 항목은 아래 형식을 따릅니다.

```markdown
## [YYYY-MM-DD] type | title

- Source:
- Changed:
- Notes:
```

## [2026-06-04] setup | planning workspace and llm-wiki scaffold

- Source: 사용자 요청
- Changed: `planning/`, `llm-wiki/`, `AGENTS.md` 구조를 정의했다.
- Notes: `llm-wiki`는 기획 산출물이 아니라 기획 보조 지식 레이어로 분리했다.

## [2026-06-05] synthesize | BE-Agent gRPC sequence details

- Source: `planning/user-flows/ai-word-chain-mvp-game.md`, `planning/requirements/ai-word-chain-mvp.md`, `planning/decisions/2026-06-05-be-agent-grpc.md`
- Changed: `llm-wiki/wiki/concepts/be-agent-grpc-sequences.md`를 추가하고, wiki 인덱스와 concepts 인덱스에 연결했다.
- Notes: 실제 사용자 턴과 AI 턴을 분리해 Agent 처리 요청, DB 저장, 소켓 브로드캐스트 책임을 기획 수준에서 정리했다.

## [2026-06-05] rule | planning-level documentation scope

- Source: 사용자 요청
- Changed: `llm-wiki/wiki/index.md`의 Maintenance Rules에 기획 프로젝트 범위 원칙을 추가했다.
- Notes: DTO, DB 필드, API 세부 스키마를 확정하지 않고 사용자/시스템 플로우 합의에 필요한 수준까지만 정리한다.
