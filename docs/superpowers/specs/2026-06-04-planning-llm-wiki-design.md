# Planning and LLM Wiki Structure Design

## Context

저장소는 `README.md`만 있는 초기 상태다. 사용자는 루트에 기획 문서를 쌓기보다 폴더 기반으로 유저플로우와 기획 자료를 관리하고 싶어 한다. 또한 Karpathy 4원칙과 LLM Wiki 패턴을 적용해 LLM이 문서를 일관되게 정리할 수 있기를 원한다.

## Decision

기획 산출물과 LLM 관리형 지식 레이어를 분리한다.

- `planning/`: 사람이 읽고 합의하는 실제 기획 산출물
- `llm-wiki/`: 원본 자료와 LLM이 유지하는 요약, 개념, 질문, 연결 지식
- `AGENTS.md`: 저장소 전체 인덱스, LLM 작업 규칙, Karpathy 4원칙, Mermaid 사용 규칙

## Rationale

LLM Wiki는 기획 산출물이 아니라 기획을 돕는 작업 기억이다. 원본 자료를 보존하고, LLM이 별도의 wiki 레이어에서 요약과 연결을 누적하도록 두면 유저플로우와 요구사항 문서는 더 깔끔하게 유지된다.

이 구조는 Karpathy의 LLM Wiki 아이디어에서 말하는 세 레이어를 따른다: 원본 자료, 유지되는 wiki, LLM이 따르는 schema 문서. 여기서는 `llm-wiki/raw/`, `llm-wiki/wiki/`, `AGENTS.md`가 그 역할을 맡는다.

## Architecture

```mermaid
flowchart TD
    R["llm-wiki/raw: immutable sources"] --> W["llm-wiki/wiki: maintained synthesis"]
    W --> P["planning: agreed planning artifacts"]
    A["AGENTS.md: schema and operating rules"] --> R
    A --> W
    A --> P
```

## Success Criteria

- 루트는 `README.md`, `AGENTS.md`, 주요 폴더 중심으로 단순하게 유지된다.
- 새 유저플로우를 바로 작성할 수 있는 템플릿이 있다.
- LLM Wiki의 목적이 기획 산출물이 아니라 보조 지식 레이어임을 명확히 설명한다.
- Mermaid 예시가 포함되어 유저플로우를 시각화할 수 있다.
- 새 문서를 만들 때 업데이트해야 할 인덱스와 로그가 분명하다.

## References

- Karpathy LLM Wiki gist: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- Karpathy-inspired Claude Code guidelines: https://github.com/multica-ai/andrej-karpathy-skills
