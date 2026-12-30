# 살림·육아 가전 비교 노트 (`baby-home-picks`)

공식 스펙과 판매가를 대조해 정리하는 살림·육아 비교 랜딩페이지입니다.
GitHub Pages로 배포되며, 정적 HTML/CSS만 사용합니다(빌드 과정 없음).

- 라이브 사이트: https://logusnaro.github.io/baby-home-picks/
- 1호 글(식기세척기): https://logusnaro.github.io/baby-home-picks/posts/dishwasher-2026.html (짧은 주소 `/1`)
- 2호 글(대용량 가습기): https://logusnaro.github.io/baby-home-picks/posts/humidifier-2026.html (짧은 주소 `/2`)
- 3호 글(돌아기 사운드북): https://logusnaro.github.io/baby-home-picks/posts/soundbook-2026.html (짧은 주소 `/3`)
- 4호 글(비강분무액): https://logusnaro.github.io/baby-home-picks/posts/saline-spray-2026.html (짧은 주소 `/4`)
- 5호 글(임산부 산전 복대): https://logusnaro.github.io/baby-home-picks/posts/maternity-belt-2026.html (짧은 주소 `/5`)
- 6호 글(산후 복대): https://logusnaro.github.io/baby-home-picks/posts/postpartum-belt-2026.html (짧은 주소 `/6`)
- 7호 글(산후 손목보호대): https://logusnaro.github.io/baby-home-picks/posts/wrist-brace-2026.html (짧은 주소 `/7`)

## 폴더 구조

```
index.html                        홈 — 최신 비교 노트 카드(7호~1호) + 원칙
posts/dishwasher-2026.html        1호 — 카운터탑 6인용 식기세척기 4종 비교 (가격 조회 2026-12-26)
posts/humidifier-2026.html        2호 — 육아용 4L 이상 대용량 가습기 4종 비교 (가격 조회 2026-12-30)
posts/soundbook-2026.html         3호 — 돌아기 어린이집 선물 사운드북 4종 비교 (가격 조회 2026-12-30)
posts/saline-spray-2026.html      4호 — 아기·성인 비강분무액 4종 비교 (가격 조회 2026-12-30)
posts/maternity-belt-2026.html    5호 — 임산부 산전 복대 4종 비교 (가격 조회 2026-12-30)
posts/postpartum-belt-2026.html   6호 — 산후 복대 4종 비교 (가격 조회 2026-12-30)
posts/wrist-brace-2026.html       7호 — 산후 손목보호대 4종 비교 (가격 조회 2026-12-30)
1.html ~ 7.html                    짧은 주소 리다이렉트(/baby-home-picks/2 등, meta refresh + JS)
1/ ~ 7/                           짧은 주소 슬래시 경로용 index.html (같은 내용)
assets/style.css                  공통 스타일 (모바일 우선, v=4)
assets/favicon.svg                파비콘
assets/og-cover.png               OpenGraph 공유 이미지 (1200×630)
assets/img/cover-*.jpg            홈 카드 대표 콜라주 (1200×675)
assets/img/hm-*.jpg               가습기 실물 사진 (에어메이드·위닉스·르젠·위도어)
assets/img/sb-*.jpg               사운드북 표지 사진 (핑크퐁 캐럴·베베핀·튤립·어스본)
assets/img/sl-*.jpg               비강분무액 제품 사진 (페스 내추럴·FESS·코잘에스·피지오머)
assets/img/mb-*.jpg               5호 산전 복대 제품 사진 (맘스데이·프라하우스·마미즈·베이비무브)
assets/img/pb-*.jpg               6호 산후 복대 제품 사진 (맘바디·마더케이·아나파·프라하우스)
assets/img/wr-*.jpg/.png          7호 손목보호대 제품 사진 (프라하우스·맘바디·말랑하니·아나파)
robots.txt · sitemap.xml          검색엔진용
.nojekyll                         Jekyll 처리 건너뛰기
```

## 새 글 추가 방법

1. `posts/dishwasher-2026.html`을 복사해 `posts/<슬러그>.html`로 저장하고 내용을 바꿉니다.
   - `<title>`, `<meta name="description">`, `<link rel="canonical">`, Open Graph(`og:url`, `og:title`, `og:description`), JSON-LD의 URL·제목을 새 주소로 바꿉니다.
   - 상단·하단 대가성 문구(`쿠팡 파트너스 활동의 일환으로…`)와 하단 고정 바를 유지합니다.
   - 글 안에 `<section class="model m-…">` 테마 클래스를 지정하면 색이 달라집니다(`assets/style.css`의 `모델별 테마 색` 참고).
2. 짧은 주소가 필요하면 `1.html`/`1/index.html`을 복사해 `N.html`/`N/index.html`로 만들고 URL·제목을 바꿉니다(HTTP 200 + `noindex, follow` 리다이렉트).
3. `index.html`의 "최신 비교 노트" 영역 맨 위에 새 글 카드를 추가하고, 대표 콜라주를 `assets/img/cover-*.jpg`로 만듭니다.
4. `sitemap.xml`에 새 글 URL을 추가하고 `lastmod`를 갱신합니다.
5. `git add . && git commit -m "post: …"` 후 `main`과 `gh-pages` 두 브랜치에 모두 푸시합니다 — 1~2분 뒤 Pages에 자동 반영됩니다.

## 쿠팡 파트너스 링크 연결 방법 (2~7호)

- 2~7호의 구매 버튼은 아직 링크가 없어 **`<button class="btn-buy is-pending" data-coupas="pending" data-model="…" disabled>`** 로 "쿠팡 최저가 보기 (링크 준비 중)" 비활성 상태입니다.
- 실제 단축 링크(`https://link.coupang.com/a/…`)를 받으면 해당 `<button>`을 아래처럼 `<a>`로 바꾸면 바로 켜집니다:

```html
<a class="btn-buy" href="https://link.coupang.com/a/XXXX"
   target="_blank" rel="sponsored noopener noreferrer" data-coupas="linked" data-model="AMH-9002">
  <span><span class="btn-label">에어메이드 아쿠아마린 AMH-9002 쿠팡 최저가 보기</span>
  <small>쿠팡 파트너스 활동 링크 · 새 창으로 열립니다</small></span>
  <span class="arrow" aria-hidden="true">→</span>
</a>
```

- 국내 일반의약품이라 온라인 판매가 불가한 4호의 3개 모델(페스 내추럴·코잘에스·피지오머 베이비)은 **`is-offline`** 버튼("약국 판매 — 온라인 구매 불가")으로 두고, 링크를 달지 않습니다. 해외직구 FESS 하이퍼토닉만 `pending` 버튼입니다.

- 5·6·7호(산전 복대·산후 복대·손목보호대)는 12개 모델 모두 `pending` 버튼이며, 링크 발급 후 위 `<a>` 형식으로 바꿉니다.

## 이미지 규칙

- 제품 사진은 제조사 공식몰·공식 브랜드 스토어·공개 도서 표지 이미지를 사용하고, 각 `<figcaption>`에 출처를 적습니다.
- 2호: 에어메이드 공식몰, 위닉스 공식몰(winix.com), 오늘의집 르젠·위도어 공식 브랜드 스토어.
- 3호: 알라딘(핑크퐁 크리스마스 캐럴 표지), 핑크퐁 스토어(베베핀 크리스마스 동요), 스마트베어 공식몰(튤립 아기 사랑 동요), 교보문고(어스본 동물 농장 표지).
- 4호: 한독 공식 제품 페이지(페스 내추럴), FESS 호주 공식 홈페이지, 유유제약 코잘 공식 페이지(코잘에스·피지오머).
- 5호: 맘스데이 공식 홈페이지, 프라하우스 공식몰, 마미즈 공식몰, 베이비무브 공식몰.
- 6호: 맘바디 공식몰, 마더케이 공식몰, 아나파코리아 공식몰, 프라하우스 공식몰.
- 7호: 프라하우스 공식몰, 맘바디 공식몰, 말랑하니 공식몰, 아나파코리아 공식몰.
- 홈 카드 커버(`cover-*.jpg`)는 위 실물 사진 4장을 1200×675로 합성한 콜라주입니다 (`cover-maternity-belt.jpg`, `cover-postpartum-belt.jpg`, `cover-wrist-brace.jpg` 포함).

## 주의

- 쿠팡 파트너스 링크는 본인·가족이 클릭해 구매하지 않습니다(자기 구매는 수수료 미지급·정책 위반 사유).
- 이 작업 환경에서는 `link.coupang.com`·`coupang.com` 접속·fetch를 하지 않습니다.
- 모든 페이지에 대가성 문구를 상단·하단(글)과 하단 고정 바(전 페이지)에 표시합니다.
- 개인정보(이메일·전화번호 등)는 이 저장소에 넣지 않습니다.
- 4호(의약품) 글은 의학적 조언이 아니며, 약사·의사 상담 안내를 본문에 포함합니다.
- 5·6·7호(산전 복대·산후 복대·손목보호대) 글은 의료기기·치료 표현을 쓰지 않고 보조용품임을 밝히며, 산부인과·정형외과 상담 및 진료 우선 안내를 본문에 포함합니다.
