# HANDOFF

## 현재 작업 맥락
- 이 프로젝트는 Gemini CLI 전용으로 작게 구현한다.
- 토큰 절약을 위해 문서는 짧고 역할별로 분리한다.
- 후속 검증/리팩토링은 Claude, GPT, Codex에 넘길 수 있어야 한다.

## 지금까지 확정된 것
- 프로젝트 루트: `/Users/yoon/gemini-projects/gemini-kakao-hub`
- v1 우선순위: 모임 운영용 공지 작성/전송
- 초기 범위: 작성, 대상 방 선택, 전송, 전송 기록
- 후속 범위: 방 읽기, 요약 중계, 블로그 자동작성

## 다음 세션 시작 순서
1. `README.md`
2. `docs/ops/00_PROJECT_STATUS.md`
3. `docs/ops/GIT_WORKFLOW.md`
4. `docs/design/v1-announcement-hub.md`
5. `docs/tasks/pending/T001_validate-kakao-sender.md`

## 다음 세션에서 바로 할 일
1. 카카오 전송 오픈소스 후보 확인
2. 맥프로 런타임 버전 확인
3. 전송 검증 결과에 따라 adapter 방향 확정
4. git remote 전략 결정

## 주의
- 운영 상태는 이 문서와 `00_PROJECT_STATUS.md` 기준으로 본다.
- 설계 변경은 `docs/design/`에 새 문서로 추가한다.
- 리뷰 의견은 `docs/reviews/`에 남기고 source of truth로 쓰지 않는다.
