# gemini-kakao-hub

Gemini CLI 전용으로 작게 구현하는 카카오톡 모임 운영 허브 프로젝트.

## 목표
- 모임 운영용 공지 작성/전송 허브를 먼저 만든다.
- 작성 -> 대상 방 선택 -> 전송 -> 기록 흐름을 v1 범위로 둔다.
- 방 읽기, 대화 요약, 블로그 자동작성은 후속 단계로 미룬다.

## 현재 우선순위
1. 카카오 전송 방식 검증
2. 문서 구조 고정
3. 방 관리
4. 공지 작성/전송
5. 전송 로그

## 문서 구조
- `docs/ops`: 현재 상태, 실행 기준, handoff
- `docs/ops/GIT_WORKFLOW.md`: 브랜치, 커밋, 동기화 규칙
- `docs/design`: 합의된 설계와 구조
- `docs/reviews`: Gemini/Claude/GPT 판단 기록
- `docs/tasks`: pending/active/done 작업 단위
- `docs/daily`: 세션 기록

## 현재 상태
- 개발 머신 전제: macOS, Mac Pro, Intel i7
- 구현 주체: Gemini CLI
- 패키지 매니저, Python/Node 버전: 미확정
- 카카오 전송 오픈소스: 아직 검증 전

## 다음 시작점
- `docs/ops/GIT_WORKFLOW.md`
- `docs/tasks/pending/T001_validate-kakao-sender.md`
- `docs/design/v1-announcement-hub.md`
- `docs/ops/00_PROJECT_STATUS.md`
