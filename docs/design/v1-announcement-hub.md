# v1 Announcement Hub

## 목적
- 모임 운영자가 웹 UI에서 공지를 작성하고 원하는 카카오톡 방 여러 곳에 전송할 수 있게 한다.

## v1 범위
### 포함
- 방 관리
- 공지 작성
- 대상 방 다중 선택
- 텍스트 전송
- 전송 결과 기록

### 제외
- 카카오톡 방 읽기
- 대화 요약 자동 전달
- 블로그 글 자동작성
- 고급 AI 공지 자동생성

## 핵심 사용자 흐름
1. 운영자가 공지를 작성한다.
2. 전송 대상 방을 하나 이상 선택한다.
3. 전송 버튼을 누른다.
4. 시스템이 각 방에 순차 전송한다.
5. 성공/실패 결과를 기록하고 보여준다.

## 화면 초안
### 1. 방 관리
- 방 이름
- 방 설명
- 전송 식별값
- 활성/비활성

### 2. 공지 작성/전송
- 제목
- 본문
- 첨부
- 대상 방 행 추가
- 미리보기
- 전송

### 3. 전송 기록
- 전송 시각
- 공지 제목
- 대상 방
- 성공/실패
- 실패 사유

## 구조 원칙
- UI, 서비스, 전송 어댑터, 저장 로직을 분리한다.
- 카카오 전송 오픈소스는 `adapter` 뒤에 감춘다.
- 방 정보와 전송 로그를 공지 원문과 분리한다.
- 첨부는 v1에서 텍스트 우선, 첨부는 검증 후 단계적으로 넣는다.

## 초기 데이터 모델
- `rooms`
  - id
  - name
  - description
  - target_key
  - is_active
- `announcements`
  - id
  - title
  - body
  - created_at
- `announcement_targets`
  - id
  - announcement_id
  - room_id
- `delivery_logs`
  - id
  - announcement_id
  - room_id
  - status
  - error_message
  - sent_at

## 초기 내부 구조
```text
app/
  api/
  services/
  repositories/
  adapters/
    kakao/
  ui/
```

## 가장 큰 리스크
1. 카카오 전송 오픈소스의 안정성
2. 첨부 전송 가능 범위
3. 맥프로 로컬 환경 의존성

## 바로 다음 결정
1. 카카오 전송 검증 결과
2. Python 기반으로 갈지 Node 기반으로 갈지
3. 저장소를 파일 기반으로 시작할지 DB로 시작할지
