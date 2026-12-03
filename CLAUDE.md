@AGENTS.md

## 이 저장소

- 김성겸 개인 포트폴리오(index.html, home.css)와 문의하기(contact.html, style.css). 정적 HTML, 빌드 없음
- 보는 사람은 채용 담당자. 개인 프로젝트만 싣고 회사 프로젝트는 노션으로 연결
- 첫 화면은 밝은 바탕 화면 하나(home.css의 --ink, --muted, --accent와 프로젝트별 --tint), 글꼴은 Pretendard
- 문의 화면 색은 로고의 먹 #141416, 종이 #f0eee9, 주황 #f4511e와 그 둘(먹, 종이)의 명암 단계만 (style.css의 --plate, --muted, --rule). 글꼴은 명조(Noto Serif KR) 하나
- 프로젝트 설명과 수치는 노션 포트폴리오와 각 저장소에서 확인된 것만, 지어내지 않기
- 공개하는 연락처는 이메일만 (전화번호, 출생 연도 등은 넣지 않기)
- 기관사 챗봇 API는 career 서버의 POST /api/portfolio/chat, 근거 자료는 그쪽 server/app/portfolio.md (첫 화면 프로젝트 내용과 맞춰 두기). API 키는 서버에만
- 문의 API는 career 서버(gyeomii/career.saegim.life)의 POST /api/contact, 허용 출처와 문의 대상 값은 그쪽 main.HUB_ORIGINS, models.ContactIn.topic
