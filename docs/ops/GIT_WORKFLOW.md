# Git Workflow

## 기본 전제
- 개발은 맥에어와 맥프로 어디서든 가능하다.
- 실제 실행 가능성 판단은 맥프로 기준으로 한다.
- 두 머신은 이 저장소를 통해 동기화한다.

## 브랜치 규칙
- 기본 브랜치: `main`
- 작은 초기 단계에서는 `main` 직작업도 가능하다.
- 영향이 큰 작업은 `feature/<short-name>` 브랜치를 쓴다.

## 커밋 규칙
- 커밋은 논리적으로 묶인 단위로 나눈다.
- 문서 변경과 코드 변경이 성격상 다르면 가능하면 분리한다.
- 실행 전제나 의존성 변경은 커밋 메시지에 드러나게 적는다.

## 시작 전 체크
1. `git status --short --branch`
2. 현재 브랜치 확인
3. 미커밋 변경 확인
4. 병렬 세션 흔적이 있으면 먼저 정리

## 종료 전 체크
1. 변경 파일 목록 확인
2. 실행 또는 검증 결과를 문서에 반영
3. handoff 갱신
4. 필요한 경우 커밋
5. push 는 명시 요청이 있을 때만

## 커밋 메시지 예시
- `docs(ops): initialize project structure and workflow`
- `docs(task): expand T001 kakao sender validation plan`
- `feat(delivery): add initial kakao sender adapter`

## 제외 대상
- `.env`
- 로컬 업로드 파일
- 임시 로그
- 머신별 비밀값

## 문서 반영 규칙
- 운영 상태 변경: `docs/ops/`
- 합의 설계 변경: `docs/design/`
- 검토 의견: `docs/reviews/`
- 작업 상태 이동: `docs/tasks/`
- 세션 기록: `docs/daily/`

## 주의
- 맥에어에서 작성했더라도 "실행 완료" 표시는 맥프로 검증 전에는 하지 않는다.
- 리뷰 문서를 source of truth로 쓰지 않는다.
