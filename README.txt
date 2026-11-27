사이ON 모바일 웹 화면 시안

시작 파일: index.html
화면 파일:
- index.html          기억 묶음 만들기 (메인)
- memory-detail.html  기억 묶음 보기
- select-records.html 묶을 기록 고르기
- records-list.html   우리의 이야기 목록
- story-detail.html   우리의 이야기 상세

스타일: css/style.css
이미지: assets/

수정 방법
1. 문구/버튼/화면 구성: 각 HTML 파일을 편집하세요.
2. 색상/크기/공통 레이아웃: css/style.css의 :root 변수와 주석별 영역을 편집하세요.
3. 그림 교체: HTML의 assets/파일명.jpg 경로를 바꾸세요.
   이미지가 .image-frame 안에 들어가는 경우 가로세로 비율을 유지하며 자동으로 채워집니다(object-fit: cover).
4. 모바일 화면 전체 길이: 페이지는 콘텐츠 높이에 따라 세로로 스크롤되며, 하단 메뉴는 화면 아래에 고정됩니다.

이 결과물은 업로드한 시안을 참고해 HTML/CSS로 재구성한 편집 가능한 프론트엔드 시안입니다. 실제 로그인, 서버 저장, 녹음 재생 및 데이터 연동은 포함하지 않았습니다.

[코드 수정 안내]
- 메인 화면: index.html
- 나머지 화면: memory-detail.html, select-records.html, records-list.html, story-detail.html
- 공통 디자인/색상/간격: css/style.css
- 이미지 파일: assets 폴더
- 이미지 교체: 각 HTML에서 assets/파일명 부분의 src 값을 새 이미지 파일명으로 변경
- 이미지 표시 크기와 비율: css/style.css의 .image-frame, .hero-art, .memory-art 등의 규칙을 수정
- 텍스트는 HTML 안의 해당 문구를 직접 바꾸면 됩니다.

기존 화면 구성, 문구, 링크, 클래스명, CSS 속성값은 유지하고 읽기 쉽도록 줄바꿈과 들여쓰기만 정리했습니다.
