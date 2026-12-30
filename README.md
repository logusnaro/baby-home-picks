# 살림·육아 가전 비교 노트 (`baby-home-picks`)

공식 스펙과 판매가를 대조해 정리하는 살림·육아 가전 비교 랜딩페이지입니다.
GitHub Pages로 배포되며, 정적 HTML/CSS만 사용합니다(빌드 과정 없음).

- 라이브 사이트: https://logusnaro.github.io/baby-home-picks/
- 1호 글: https://logusnaro.github.io/baby-home-picks/posts/dishwasher-2026.html

## 폴더 구조

```
index.html                    홈 — 최신 비교 노트 카드 + 다음 주제 + 원칙
posts/dishwasher-2026.html    1호 글 — 카운터탑 6인용 식기세척기 4종 비교
assets/style.css              공통 스타일 (모바일 우선)
assets/favicon.svg            파비콘
assets/og-cover.png           OpenGraph 공유 이미지 (1200×630)
assets/img/cover-dishwasher.svg  홈 카드 대표 일러스트
robots.txt · sitemap.xml      검색엔진용
.nojekyll                     Jekyll 처리 건너뛰기
```

## 새 글(2호·3호) 추가 방법

1. `posts/dishwasher-2026.html`을 복사해 `posts/<슬러그>.html`로 저장하고 내용을 바꿉니다.
   - `<title>`, `<meta name="description">`, `<link rel="canonical">`, Open Graph(`og:url`, `og:title`, `og:description`), JSON-LD의 URL·제목을 새 주소로 바꿉니다.
   - 상단·하단 대가성 문구(`쿠팡 파트너스 활동의 일환으로…`)는 그대로 유지합니다.
   - 구매 버튼은 `target="_blank" rel="sponsored noopener noreferrer"`를 유지합니다.
2. `index.html`의 "최신 비교 노트" 영역 맨 위에 새 글 카드를 복사·추가하고, 대표 일러스트를 `assets/img/`에 넣습니다.
3. `sitemap.xml`에 새 글 URL을 추가하고 `lastmod`를 갱신합니다.
4. `git add . && git commit -m "post: …" && git push` — 1~2분 뒤 Pages에 자동 반영됩니다.

## 이미지 규칙

- 제품 사진은 직접 촬영했거나 사용 권한이 있는 이미지만 사용합니다(판매처 이미지 무단 복제·핫링크 금지).
- 현재 1호 글은 실제 제품 사진 대신 모델별 스펙 비주얼(색상 카드 + SVG 아이콘 + 수치)로 구성했습니다.
  실사 이미지를 확보하면 각 모델 카드의 `.model-head` 배경이나 `<figure>`로 교체하면 됩니다.

## 주의

- 쿠팡 파트너스 링크는 본인·가족이 클릭해 구매하지 않습니다(자기 구매는 수수료 미지급·정책 위반 사유).
- 모든 페이지에 대가성 문구를 상단·하단(글)과 하단 고정 바(전 페이지)에 표시합니다.
- 개인정보(이메일·전화번호 등)는 이 저장소에 넣지 않습니다.
