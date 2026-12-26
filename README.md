# 양산영락교회 홈페이지

`youngnak.asia` 연결용 정적 홈페이지입니다. 외부 라이브러리 없이 `index.html` 한 파일(HTML + CSS + 소량의 JS)로 동작하며, Google Fonts(Noto Serif KR · Noto Sans KR)만 불러옵니다.

## 2026-12-26 스타일 리뉴얼 (서울 영락교회 `youngnak.net` 참고)

- **주제**: 2027년 교회 주제 「하나님의 이끄심, 그 즐거운 여행」 / 주제 성구 잠언 16:9(개역개정). 연혁 섹션에 시편 23:1-3을 함께 두었습니다.
- **구성**: 흰 헤더(교회안내 · 예배/찬양 · 교회소식 · 주보 · 새가족 등록 · 오시는길) → 풀폭 수채화 캘리그래피 배너 → 2단 퀵 배너(유튜브 · 바이블 프레이즈) → 4열 포토 카드 → 라인 아이콘 퀵 메뉴(11칸 · 넓은 화면 6열, 900px 이하 4열) → 교회소식 3단 → 주보 4건 → 담임목사 인사 → 연혁 → 예배 안내 → 새가족·교인 등록(`#register`) → 말씀과 찬양 → 온라인 헌금 → 교회 풍경 → 오시는 길 → 푸터(방문자 수) → 하단 고정 퀵 바(예배안내 · 주보 · 유튜브 설교 · 새가족 등록 · 오시는 길).
- **배너 이미지**: `assets/hero-banner-2027.jpg`(데스크톱 2400×1000), `assets/hero-banner-2027-mobile.jpg`(모바일 1240×1420). `<picture>`로 760px 이하에서 모바일 배너로 바뀌며, 글자는 이미지에 함께 그려져 있어 폭이 줄어도 잘리지 않습니다.
- 그대로 유지한 기능: 방문자 수 카운터, 새가족·교인 등록 신청서(구글 설문지 전송), `apple-touch-icon` · `manifest.webmanifest` · `favicon` 헤드 태그.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 본체 (단일 파일) |
| `assets/hero-banner-2027.jpg` | 2027 주제 수채화 캘리그래피 배너 (데스크톱) |
| `assets/hero-banner-2027-mobile.jpg` | 같은 배너의 모바일 세로형 |
| `assets/` | 담임목사 사진, 교단 마크, 교회 사진, 홈 화면 아이콘 |
| `assets/bulletin-YYYYMMDD.jpg` | 주보 원본(2048px 폭, 라이트박스·새 탭용) |
| `assets/bulletin-YYYYMMDD-thumb.jpg` | 주보 목록용 작은 이미지(560px 폭) |
| `CNAME` · `.nojekyll` | GitHub Pages 도메인·빌드 설정 |

> 미리보기 이미지는 저장소에 올리지 않습니다(`.gitignore`). 화면 확인은 <https://youngnak.asia> 에서 합니다.

## 방문자 수 · 새가족 등록 신청서 (2026-12-23 추가)

### 1) 방문자 수 (오늘 · 누적)

- 위치: 푸터 맨 아래 줄(`.footer-visits`), 표시는 `오늘 방문 N명 · 누적 방문 N명`.
- 방식: 무료 카운터 API `https://abacus.jasoncameron.dev` (유지비 0원, 정적 GitHub Pages에서 그대로 동작).
- 키: namespace `youngnak.asia`, 누적 `visit-total`, 오늘 `visit-YYYY-MM-DD`(한국시간 Asia/Seoul 기준).
- 같은 브라우저 세션에서는 1회만 `hit`(증가)하고, 이후 새로고침에는 `get`(조회)만 합니다(`sessionStorage`).
- API가 느리거나 실패하면 숫자 자리에 `—`가 남고 레이아웃은 그대로입니다.
- 숫자를 0으로 되돌리려면 `youngnak.asia` namespace에 관리자 키를 만들어 `/set`으로 값을 지정하거나, index.html의 `visit-total`/`visit-` 부분을 새 키 이름으로 바꾸면 됩니다.

### 2) 새가족 · 교인 등록 신청서

- 위치: `#register` 섹션(상단 메뉴 “새가족 등록”에서 이동).
- 전송처: 구글 설문지 **양산영락교회 새가족·교인 등록 신청서**
  - 설문지 ID `1GWL_X-vm653MlfwXkLiltt4apPlRKSbRyspeHR4cHvg`
  - 응답 주소 `https://docs.google.com/forms/d/e/1FAIpQLSfYuNfkqGQ93vgAXt8VDigebK1UTgjFk73Lw82cujXDwRMrdQ/formResponse`
  - 사이트 폼은 이 주소로 `POST`하고, 결과는 숨은 iframe(`register-sink`)으로 받아 성공 화면을 보여 줍니다.
- 기록: 응답이 구글 시트 **양산영락교회 새가족·교인 등록**에 한 줄씩 쌓입니다.
  - 시트 ID `1P0KfUAU5mP62GXxNajLaFN_PeTyvFi6kL91-gSIKwH0` (탭 `설문지 응답 시트1`)
  - https://docs.google.com/spreadsheets/d/1P0KfUAU5mP62GXxNajLaFN_PeTyvFi6kL91-gSIKwH0/edit
- 알림: 설문지 **응답 → ⋮ → “새로운 응답에 대한 이메일 알림 받기”** 가 켜져 있어, 새 응답마다 `cghgod@gmail.com`으로 알림 메일이 옵니다.
- 항목 ↔ entry ID (설문지 질문을 지웠다 다시 만들면 ID가 바뀌므로 확인 필요):

| 항목 | entry | 비고 |
|---|---|---|
| 이름 | `entry.488806292` | 필수 |
| 연락처 | `entry.1087227324` | 필수 |
| 구분 | `entry.722755767` | `새가족 등록` / `기존 교인 등록` / `기도·심방 요청` / `기타 문의` |
| 이메일 | `entry.436014311` | 선택 |
| 기도제목 또는 남기실 말씀 | `entry.919761449` | 선택 |
| 개인정보 수집·이용 동의 | `entry.1495063641` | 필수, 값은 설문지 선택지 문구와 같아야 함 |

- 설문지 편집: https://docs.google.com/forms/d/1GWL_X-vm653MlfwXkLiltt4apPlRKSbRyspeHR4cHvg/edit
- 설문지 응답자용 링크(카톡 등으로 따로 보낼 때): https://docs.google.com/forms/d/e/1FAIpQLSfYuNfkqGQ93vgAXt8VDigebK1UTgjFk73Lw82cujXDwRMrdQ/viewform

## 주보 섹션 (2026-12-26 추가)

- 위치: `#bulletin` 섹션(상단 메뉴·아이콘 메뉴·하단 퀵 바의 `주보`), 교회소식 목록 맨 위 4줄.
- 최근 주보 4건을 카드로 보여 주고, 누르면 어두운 라이트박스에서 크게 읽습니다.
  - 라이트박스: 닫기(✕) · 새 탭에서 열기 · 이전/다음 주보, 확대는 ＋/− 버튼 · 두 손가락 벌리기(핀치) · 더블탭/더블클릭, 데스크톱은 `Ctrl`+휠.
  - 자바스크립트가 없으면 카드 링크가 `assets/bulletin-YYYYMMDD.jpg` 원본을 그대로 엽니다.
- 새 주보를 올리는 방법: `assets/bulletin-YYYYMMDD.jpg`(2048px 폭)와 `-thumb.jpg`(560px 폭)를 넣고, `index.html`에서 카드 하나를 복사해 날짜·제목·본문·`data-bulletin` 번호를 맞춘 뒤 스크립트의 `items` 배열 맨 앞에 한 줄 추가합니다(번호가 바뀌면 카드의 `data-bulletin`도 함께 바꿉니다).

## `[확인 후 입력]` 항목 (2026-12-26 기준 2가지)

`index.html`에서 `class="tbd"` 인 `<span class="tbd">[확인 후 입력]</span>`을 확인된 값으로 바꾸면 됩니다. 각 위치에는 `<!-- [확인 후 입력] … -->` 주석이 함께 있습니다. 화면에는 모두 3곳에 표시됩니다(아래 2가지가 여러 자리에 나옵니다).

1. **새벽기도회 시간** — 예배 안내 카드, 교회소식 ‘예배 시간’ 목록
2. **주차 · 대중교통 안내** — 오시는 길

> 온라인 헌금 계좌는 2026-12-26에 주보 하단의 `(농협) 351-0382-1042-53 (양산영락교회)`로 채워 넣었습니다(온라인 헌금 섹션·푸터).

## 확인된 정보만 사용한 항목

- 교회명: 양산영락교회 / 담임목사: 최광희 목사
- 주소: 경기도 오산시 한신대133번길 48-7
- 도메인: `youngnak.asia` (푸터 링크)
- 유튜브: 양산영락교회 `@eterneljoy1898`, 바이블 프레이즈 `@NeoBiblePraise`, 처음복음 `@firstgospel_kr`
- 최근 설교: 2026-12-25 성탄절 《대면하시기 위해》 (요한이서 1:1–13), 그 전 2026-12-20 대림절 넷째 주일 《천사도 허리 굽혀 들여다보는 소망》 (베드로전서 1:3–12)
- 온라인 헌금 계좌: 농협 `351-0382-1042-53` (예금주 양산영락교회) — 2026-12-26 주보 하단에서 확인
- 주보 4건(2026-12-26 반영)
  - 2026-12-25 성탄절 《대면하시기 위해》 (요한이서 1:1–13)
  - 2026-12-20 대림절 넷째 주일 《천사도 허리 굽혀 들여다보는 소망》 (베드로전서 1:3–12)
  - 2026-12-13 대림절 셋째 주일 《자기 때에》 (디도서 1:1–4)
  - 2026-12-06 대림절 둘째 주일 《은혜와 평강이 오늘 너희에게》 (골로새서 1:1–8)
- 2027년 교회 주제: 「하나님의 이끄심, 그 즐거운 여행」
- 성경 구절(개역개정): 잠언 16:9, 시편 23:1-3, 에베소서 2:8·2:19, 고린도후서 13:13

## 무료 정적 호스팅 배포 순서 (예: GitHub Pages)

1. GitHub에 저장소를 만들고 이 폴더의 `index.html`(과 `README.md` 제외한 미리보기 이미지는 올리지 않아도 됨)을 올립니다.
2. 저장소 Settings → Pages → Source를 `main` 브랜치 루트(`/`)로 지정합니다.
3. Settings → Pages → Custom domain에 `youngnak.asia`를 입력하고 저장합니다.
4. 가비아 DNS 관리에서 `youngnak.asia`의 A 레코드를 GitHub Pages IP(`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)로, `www`는 CNAME을 `<아이디>.github.io`로 설정합니다.
5. 인증서(HTTPS) 발급이 끝나면 "Enforce HTTPS"를 켭니다.

> Cloudflare Pages를 쓰는 경우: 저장소를 연결하고 Build output directory를 `/` (또는 `websites/yangsanyoungnak`을 루트로 올린 경우 `/`)로, Custom domains에 `youngnak.asia`를 추가하면 DNS 레코드를 자동으로 잡아 줍니다.
