# LLM Wiki Index

LLM Wiki는 기획 산출물이 아니라 기획을 돕는 보조 지식 레이어입니다. 원본 자료를 보존하고, LLM이 요약과 연결을 누적해 다음 기획 작업에서 재사용할 수 있게 합니다.

## Layers

- [raw/](raw/README.md): 회의 메모, 리서치, 원문, 외부 자료 등 원본 자료
- [wiki/](wiki/index.md): LLM이 유지하는 요약, 개념, 엔티티, 결정, 질문
- [templates/](templates/): source note, wiki page, decision note 템플릿
- [log.md](log.md): ingest, query, lint 작업 이력

```mermaid
flowchart TD
    A["raw sources"] --> B["source summaries"]
    B --> C["concept pages"]
    B --> D["entity pages"]
    C --> E["planning artifacts"]
    D --> E
    F["open questions"] --> E
```

## Wiki Catalog

- [wiki/index.md](wiki/index.md): wiki 내부 인덱스
- [wiki/concepts/](wiki/concepts/README.md): 반복 등장하는 개념
- [wiki/entities/](wiki/entities/README.md): 사용자, 조직, 제품, 기능, 화면 같은 주요 대상
- [wiki/decisions/](wiki/decisions/README.md): LLM Wiki 관점의 결정 요약
- [wiki/open-questions.md](wiki/open-questions.md): 아직 닫히지 않은 질문

## Operating Rule

답변은 가능한 한 `llm-wiki/index.md`와 관련 wiki 문서를 먼저 읽고 작성합니다. 새 정보가 가치 있으면 wiki에 남기고 `log.md`에 기록합니다.
