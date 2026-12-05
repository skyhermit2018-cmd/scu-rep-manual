# 세종사이버대 학과대표 업무 매뉴얼

학과대표 업무를 공지·행사·인수인계·서식으로 나눠 정리하는 블로그형/게시판형 웹페이지입니다.
GitHub Pages로 배포되는 정적 사이트이며, **Google Sheets + Google Apps Script**를 연결하면
여러 임원·방문자가 같은 글과 댓글을 함께 쓰는 실시간 게시판이 됩니다.

## 구성

- `index.html` — 화면 전체(디자인·레이아웃·동작)
- `posts.json` — 초기 글 4편과 카테고리 4종 (서버 연결 전 기본값)

## 동작 모드

### 1) 실시간 DB 모드 (Google Sheets)
`index.html` 상단 스크립트의 `const API_URL = "";` 안에 Apps Script 웹앱 주소(`…/exec`)를 넣으면
이 모드로 동작합니다.

- 글·댓글·고정·수정·삭제가 모두 Google Sheets(`Posts`, `Comments` 탭)에 저장됩니다.
- 방문자는 같은 내용을 보고, 누구나 글과 댓글을 남길 수 있습니다.
- 저장은 `Content-Type: text/plain` POST로 보내 CORS preflight를 피합니다.

### 2) 테스트 모드 (API_URL이 비어 있을 때)
- 처음 열면 `posts.json`의 글 4편을 불러옵니다(실패 시 페이지 내장 데이터).
- 새 글·댓글·수정·삭제·고정은 **지금 보는 브라우저(localStorage)에만** 저장됩니다.
- 상단의 **「초기 4편으로 되돌리기」** 로 처음 상태로 되돌릴 수 있습니다.

## Google Sheets 구조

`Posts` 탭: `id | category | title | summary | body | pinned | author | created_at | updated_at`
`Comments` 탭: `id | post_id | author | content | created_at`

## 참고

- 포함된 문구는 업무 예시(기본 틀)입니다. 학사 일정·장학 정보는 학교 공식 공지를 확인하세요.
- 개인정보(전화번호·학번·이메일)는 넣지 않았습니다.
- 실시간 DB 모드에서 웹앱 주소를 아는 사람은 글·댓글을 지울 수도 있으므로, 필요하면
  Apps Script의 `ADMIN_PIN` 설정으로 삭제 암호를 걸 수 있습니다.
