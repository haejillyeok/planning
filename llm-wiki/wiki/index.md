# Wiki Index

이 폴더는 LLM이 유지하는 요약과 연결 지식을 보관합니다.

## Areas

- [concepts/](concepts/README.md): 개념과 용어
- [entities/](entities/README.md): 사용자, 제품, 기능, 화면, 이해관계자
- [decisions/](decisions/README.md): 결정사항의 지식화된 요약
- [open-questions.md](open-questions.md): 확인이 필요한 질문

## Current Pages

- [BE-Agent gRPC 시퀀스](concepts/be-agent-grpc-sequences.md): Client-BE 소켓과 BE-Agent gRPC를 분리한 게임 시작, 실제 사용자 턴, AI 턴, 투표 시퀀스 상세.

## Maintenance Rules

- 원본을 그대로 복사하지 말고, 결정과 재사용에 필요한 형태로 요약한다.
- 출처가 되는 raw 문서를 링크한다.
- 모순이나 불확실성은 숨기지 말고 `open-questions.md`에 남긴다.
- planning 산출물로 확정된 내용은 `planning/`의 관련 문서에 연결한다.
- 이 저장소는 기획 프로젝트이므로 DTO, DB 필드, API 세부 스키마를 확정하지 않고, 기획 범위와 사용자/시스템 플로우 합의에 필요한 수준까지만 정리한다.
