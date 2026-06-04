# Planning Workspace

이 저장소는 제품/서비스 기획 내용을 정리하는 문서 작업 공간입니다.

## Structure

- [AGENTS.md](AGENTS.md): LLM 작업 규칙, 인덱스, Karpathy 4원칙 적용 기준
- [planning/](planning/index.md): 실제 기획 산출물
- [llm-wiki/](llm-wiki/index.md): 기획을 돕는 LLM 관리형 지식 레이어

```mermaid
flowchart TD
    A["raw notes, meetings, research"] --> B["llm-wiki/raw"]
    B --> C["llm-wiki/wiki"]
    C --> D["planning"]
    D --> E["user flows, requirements, screens, decisions"]
    C --> F["open questions and concept links"]
```

## Start Here

1. 새 유저플로우는 [planning/user-flows/_template.md](planning/user-flows/_template.md)를 복사해 작성합니다.
2. 결정사항은 [planning/decisions/index.md](planning/decisions/index.md)에 기록합니다.
3. 회의 메모, 리서치, 긴 원문은 [llm-wiki/raw/README.md](llm-wiki/raw/README.md)의 규칙에 따라 보관합니다.
4. LLM에게 정리를 맡길 때는 [AGENTS.md](AGENTS.md)를 먼저 읽게 합니다.
