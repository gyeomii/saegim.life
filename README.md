# saegim.life

> 백엔드 개발자 김성겸의 개인 포트폴리오: 직접 만든 개인 프로젝트를 바탕 화면의 앱 창처럼 보여 줌

## 주요 기능

- 첫 화면: 아래 독에서 프로젝트를 고르면 그 프로젝트의 창이 열림 (스크립트가 꺼져 있으면 일곱 개가 차례로 놓임)
- 프로젝트 일곱 개: CodeMetro, BlogAutoMate, 로뎀 POS, career, 암송왕 퀴즈, 출석 관리, 모든성도
- 블로그, 노션(이력서, 포트폴리오 상세), GitHub 연결
- 콩차장 챗봇(`index.html` 오른쪽 아래): career 서버의 `POST /api/portfolio/chat`이 개인 프로젝트 자료(`server/app/portfolio.md`)만 보고 답함. 프로젝트 내용을 고치면 그 자료도 함께 고치기
- 문의하기(`contact.html`): career 서버의 문의 API로 보내 운영자 화면 「받은 문의」에 쌓임
- 첫 화면은 밝은 화면 하나, 문의하기는 시스템의 밝게/어둡게 설정을 따름

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| Frontend | 정적 HTML, CSS (빌드 도구 없음) |
| 글꼴 | 첫 화면 Pretendard(가변 글꼴), 문의하기 Noto Serif KR 400, 700 (모두 `fonts/`에 직접 담음, OFL 1.1) |
| Infra | GitHub Pages, 사용자 지정 도메인 `saegim.life` |

## 시작하기

빌드 없이 `index.html`을 브라우저로 열면 됨

- 문의 보내기는 `https://saegim.life`에서만 동작 (career 서버가 이 출처만 허용, 로컬 파일로 열면 거절)

## 프로젝트 구조

```text
.
├── index.html     # 포트폴리오 (첫 화면)
├── home.css       # 첫 화면 스타일
├── contact.html   # 문의하기
├── style.css      # 문의하기 스타일
├── fonts/         # Pretendard, Noto Serif KR (글자 범위별 woff2와 @font-face, 라이선스)
├── logo.svg       # 로고, 파비콘
├── logo-512.png   # 홈 화면 아이콘, 링크 미리보기 그림
└── CNAME          # GitHub Pages 사용자 지정 도메인
```

## 프로젝트 추가

- `index.html`의 `<section class="stage">`에서 `<article>` 하나 복사해 id, 색(`--tint`), 창 틀, 내용 수정
- 맨 아래 `.dock`에 같은 id를 가리키는 링크 추가 (로고가 없으면 표식 모음에 선 아이콘 추가)
- 설명과 수치는 노션 포트폴리오나 저장소에서 확인된 것만
- 문의 대상(`contact.html`의 `<select>`)을 늘리면 career 서버 `ContactIn.topic` 허용 값도 함께 추가 (gyeomii/career.saegim.life)

## 개발 규칙

- 공통 지침: [AGENTS.md](AGENTS.md)
- 브랜치: `<conventional commit prefix>/<영문 소문자 작업 요약>` (예: `feat/user-search`)
- 커밋: conventional commit 형식, 설명은 한국어 개조식

## 배포

- `main`에 push하면 GitHub Pages가 그대로 배포
- DNS(Gabia): `saegim.life` A 레코드 4개를 GitHub Pages IP로, `www` CNAME을 `gyeomii.github.io`로
