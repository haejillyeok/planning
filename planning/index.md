# Planning Index

이 폴더는 실제 기획 산출물을 관리합니다. LLM이 요약한 보조 지식은 `llm-wiki/`에 두고, 여기에는 합의와 실행에 필요한 문서만 둡니다.

## Sections

- [user-flows/](user-flows/index.md): 사용자 흐름, 분기, 예외 상황
- [requirements/](requirements/index.md): 기능 요구사항, 비기능 요구사항, 정책
- [screens/](screens/index.md): 화면 정의, 상태, 컴포넌트 메모
- [decisions/](decisions/index.md): 결정사항과 근거

## Artifact Map

```mermaid
flowchart LR
    A["User Flow"] --> B["Requirements"]
    A --> C["Screens"]
    B --> D["Decisions"]
    C --> D
    D --> A
```

## Working Rules

- 유저플로우를 먼저 작성하고, 요구사항과 화면 정의를 연결한다.
- 확정된 결정은 반드시 `decisions/`에 남긴다.
- 원본 회의 메모나 긴 리서치 자료는 `llm-wiki/raw/`에 둔다.
- 문서가 길어지면 요약은 상단에, 세부 내용은 아래에 둔다.
