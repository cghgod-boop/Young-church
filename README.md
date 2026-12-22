# 양산영락교회 홈페이지 (초안)

`youngnak.asia` 연결용 정적 홈페이지입니다. 외부 라이브러리 없이 `index.html` 한 파일(HTML + CSS + 소량의 JS)로 동작하며, Google Fonts(Noto Serif KR · Noto Sans KR)만 불러옵니다.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 본체 (단일 파일) |
| `preview-desktop.png` | 1280px 너비 전체 화면 미리보기 |
| `preview-desktop-top.png` | 1280px 너비 · 첫 화면(히어로) |
| `preview-mobile.png` | 390px 너비 전체 화면 미리보기 |
| `preview-mobile-top.png` | 390px 너비 · 첫 화면 |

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

## `[확인 후 입력]` 항목 (초안 당시 기준 목록)

`index.html`에서 `class="tbd"` 인 `<span class="tbd">[확인 후 입력]</span>`을 확인된 값으로 바꾸면 됩니다. 각 위치에는 `<!-- [확인 후 입력] … -->` 주석이 함께 있습니다.

1. 히어로 하단 — 주일예배 시간
2. 예배 안내 — 주일예배 1부 시간
3. 예배 안내 — 주일예배 2부 시간
4. 예배 안내 — 수요예배 시간
5. 예배 안내 — 새벽기도회 시간
6. 예배 안내 — 금요기도회 시간
7. 오시는 길 — 주차 · 대중교통 안내
8. 푸터 — 대표전화
9. 푸터 — 이메일
10. 푸터 — 소속 교단
11. 푸터 — 설립 연도
12. 푸터 — 온라인 헌금 계좌

## 확인된 정보만 사용한 항목

- 교회명: 양산영락교회 / 담임목사: 최광희 목사
- 주소: 경기도 오산시 한신대133번길 48-7
- 도메인: `youngnak.asia` (푸터 링크)
- 유튜브: 양산영락교회 `@eterneljoy1898`, 바이블 프레이즈 `@NeoBiblePraise`, 처음복음 `@firstgospel_kr`
- 최근 설교: 2026-12-20 대림절 넷째 주일 《천사도 허리 굽혀 들여다보는 소망》 (베드로전서 1:3–12)
- 성경 구절(개역개정): 요한복음 3:16, 요한일서 4:8, 에베소서 2:8, 고린도후서 13:13

## 무료 정적 호스팅 배포 순서 (예: GitHub Pages)

1. GitHub에 저장소를 만들고 이 폴더의 `index.html`(과 `README.md` 제외한 미리보기 이미지는 올리지 않아도 됨)을 올립니다.
2. 저장소 Settings → Pages → Source를 `main` 브랜치 루트(`/`)로 지정합니다.
3. Settings → Pages → Custom domain에 `youngnak.asia`를 입력하고 저장합니다.
4. 가비아 DNS 관리에서 `youngnak.asia`의 A 레코드를 GitHub Pages IP(`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)로, `www`는 CNAME을 `<아이디>.github.io`로 설정합니다.
5. 인증서(HTTPS) 발급이 끝나면 "Enforce HTTPS"를 켭니다.

> Cloudflare Pages를 쓰는 경우: 저장소를 연결하고 Build output directory를 `/` (또는 `websites/yangsanyoungnak`을 루트로 올린 경우 `/`)로, Custom domains에 `youngnak.asia`를 추가하면 DNS 레코드를 자동으로 잡아 줍니다.
