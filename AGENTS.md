# AGENTS.md

이 파일은 이 저장소에서 LLM이 기획 문서를 읽고, 만들고, 정리할 때 따르는 루트 인덱스이자 운영 규칙입니다.

## Repository Map

- `README.md`: 사람이 처음 읽는 저장소 안내
- `planning/`: 실제 기획 산출물
- `planning/user-flows/`: 사용자 행동 흐름, 진입점, 분기, 예외 흐름
- `planning/requirements/`: 기능 요구사항, 비기능 요구사항, 정책
- `planning/screens/`: 화면 단위 정의, 상태, 컴포넌트 메모
- `planning/decisions/`: 확정된 의사결정과 근거
- `llm-wiki/`: LLM이 관리하는 기획 보조 지식 레이어
- `llm-wiki/raw/`: 원본 자료. LLM은 원칙적으로 수정하지 않는다.
- `llm-wiki/wiki/`: 원본을 바탕으로 LLM이 유지하는 요약, 개념, 연결, 질문
- `llm-wiki/index.md`: LLM Wiki 콘텐츠 카탈로그
- `llm-wiki/log.md`: LLM Wiki 작업 이력
- `docs/superpowers/`: 설계/실행 계획 기록

## Purpose

`planning/`은 사람이 읽고 합의하는 산출물입니다. 유저플로우, 요구사항, 화면정의, 정책, 결정사항은 여기에 둡니다.

`llm-wiki/`는 산출물이 아니라 작업 기억입니다. 회의 메모, 리서치, 질문 답변, 모순, 용어를 LLM이 지속적으로 연결하고 정리해 기획 품질을 높이기 위한 보조 레이어입니다.

## Karpathy 4 Principles

1. Think Before Writing
   - 불명확한 요구는 조용히 추측하지 말고 가정을 명시한다.
   - 가능한 해석이 2개 이상이면 선택지를 제시한다.
   - 기획 충돌, 빠진 전제, 애매한 용어를 발견하면 먼저 드러낸다.

2. Simplicity First
   - 지금 필요한 문서만 만든다.
   - 한 번만 쓰는 분류나 과한 템플릿을 만들지 않는다.
   - 문서는 결정과 다음 행동에 도움이 되는 수준으로만 자세히 쓴다.

3. Surgical Changes
   - 요청과 직접 관련된 파일만 수정한다.
   - 기존 문서의 톤, 제목 구조, 링크 방식을 따른다.
   - 관련 없는 문서 정리, 대규모 재작성, 이름 변경은 요청 없이는 하지 않는다.

4. Goal-Driven Execution
   - 작업 전 성공 기준을 짧게 정한다.
   - 작업 후 링크, 인덱스, Mermaid 렌더 가능성, 변경 범위를 확인한다.
   - 새 산출물이 생기면 관련 인덱스와 로그를 업데이트한다.

## Planning Workflow

새 기획 문서를 만들 때:

1. `planning/index.md`를 읽고 현재 문서 위치를 파악한다.
2. 유저플로우는 `planning/user-flows/_template.md`를 따른다.
3. 요구사항은 `planning/requirements/index.md`에 연결한다.
4. 화면 관련 메모는 `planning/screens/index.md`에 연결한다.
5. 확정된 선택은 `planning/decisions/index.md`에 기록한다.

## LLM Wiki Workflow

Ingest:

1. 새 원본 자료를 `llm-wiki/raw/`에 둔다.
2. 원본은 수정하지 않는다.
3. 핵심 내용을 `llm-wiki/wiki/`의 적절한 문서에 통합한다.
4. 새 개념, 엔티티, 결정, 열린 질문이 생기면 해당 폴더에 문서를 만들거나 업데이트한다.
5. `llm-wiki/index.md`와 `llm-wiki/log.md`를 업데이트한다.

Query:

1. 답변 전 `llm-wiki/index.md`를 먼저 본다.
2. 관련 wiki 문서를 읽고 답한다.
3. 가치 있는 답변은 `llm-wiki/wiki/`에 보존 가능한 형태로 정리한다.

Lint:

1. 깨진 링크, 고아 문서, 오래된 주장, 중복 개념을 찾는다.
2. 새 원본과 충돌하는 내용을 표시한다.
3. 불확실한 내용은 확정하지 말고 열린 질문으로 이동한다.

## Mermaid Rules

- 유저플로우는 기본적으로 `flowchart TD` 또는 `flowchart LR`를 사용한다.
- 시간 순서가 중요한 상호작용은 `sequenceDiagram`을 사용한다.
- 상태 전이가 핵심이면 `stateDiagram-v2`를 사용한다.
- Mermaid 안의 노드 라벨은 따옴표로 감싸 한국어와 괄호가 깨지지 않게 한다.

```mermaid
flowchart TD
    A["진입"] --> B{"사용자 조건 확인"}
    B -->|충족| C["핵심 행동"]
    B -->|미충족| D["예외 안내"]
    C --> E["완료"]
```

## File Naming

- 폴더와 파일명은 소문자 kebab-case를 사용한다.
- 날짜가 중요한 문서는 `YYYY-MM-DD-title.md`를 사용한다.
- 템플릿은 `_template.md`로 둔다.
- 아직 확정되지 않은 내용은 문서 제목이나 본문에 `draft`를 표시한다.

## Update Checklist

- 새 문서를 만들었는가?
- 관련 인덱스에 링크를 추가했는가?
- 관련 결정사항이 있으면 `planning/decisions/index.md`에 기록했는가?
- LLM Wiki를 건드렸다면 `llm-wiki/log.md`에 이력을 남겼는가?
- Mermaid 블록이 닫혀 있고 문법상 눈에 띄는 오류가 없는가?
