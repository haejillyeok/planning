# Decisions

확정된 기획 결정과 그 근거를 기록합니다.

## Decision Log

| Date | Decision | Status | Related |
| --- | --- | --- | --- |
| 2026-06-05 | [BE-Agent gRPC 통신 방식](2026-06-05-be-agent-grpc.md) | approved | [AI 끝말잇기 MVP](../requirements/ai-word-chain-mvp.md) |
| 2026-06-05 | [Agent callback 통신 방식](2026-06-05-agent-callback-integration.md) | superseded | [BE-Agent gRPC 통신 방식](2026-06-05-be-agent-grpc.md) |
| 2026-06-05 | [MVP 서버 책임 분리](2026-06-05-mvp-server-boundaries.md) | approved | [AI 끝말잇기 MVP](../requirements/ai-word-chain-mvp.md) |
| 2026-06-04 | `planning/`과 `llm-wiki/`를 분리한다. | approved | [LLM Wiki](../../llm-wiki/index.md) |

## Decision Template

```markdown
# Decision: Title

## Status

approved | changed | superseded

## Context

결정이 필요했던 배경을 적습니다.

## Decision

무엇을 선택했는지 명확히 적습니다.

## Rationale

왜 이 선택을 했는지 적습니다.

## Consequences

- Positive:
- Negative:
- Follow-up:
```
