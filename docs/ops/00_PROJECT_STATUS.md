# Project Status

## Source Of Truth
- 이 문서는 현재 프로젝트 상태의 운영 기준 문서다.
- 설계 판단은 `docs/design/` 문서를 본다.
- 리뷰 의견은 `docs/reviews/` 문서를 본다.

## Current Goal
- v1: 모임 운영용 공지 작성/전송 허브

## Current Scope
- 포함
  - 방 관리
  - 공지 작성
  - 다중 방 선택
  - 전송 실행
  - 전송 기록
- 제외
  - 카톡방 읽기
  - 대화 요약 후 재전송
  - 블로그 자동작성

## Environment Facts
- OS: macOS
- Primary machine: Mac Pro
- CPU: Intel i7
- Shell: zsh
- Home: `/Users/yoon`
- Project root: `/Users/yoon/gemini-projects/gemini-kakao-hub`
- Gemini CLI 직접 사용 예정
- Git repository initialized: yes (`main`)

## Unknowns
- 패키지 매니저
- Python 버전
- Node 버전
- 카카오 전송 오픈소스 후보

## Current Risks
1. 카카오 전송 오픈소스가 맥프로 환경에서 바로 동작하지 않을 수 있음
2. 첨부 전송이 텍스트보다 제약이 클 수 있음
3. 환경 의존성이 재현 불가능한 상태로 흘러갈 수 있음

## Next Actions
1. `T001` 카카오 전송 방식 검증
2. 런타임 버전과 패키지 매니저 확인
3. v1 화면 구조와 데이터 모델 확정
4. `docs/ops/GIT_WORKFLOW.md` 기준으로 첫 커밋 단위 정리
