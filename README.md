# freezzoa-blog

송주영(프리쪼아)의 개인 브랜딩 사이트. 11년 차 일잘러 선배의 커리어 과외.

## 구조
- `public/index.html` — 페이지 내용 (컨설팅, 콘텐츠, 소개, 문의)
- `public/style.css` — 디자인. 색상은 맨 위 `:root`에서 한 번에 바꿀 수 있음
- `public/favicon.svg` — 브라우저 탭 아이콘

Cloudflare Workers로 배포합니다. `wrangler.jsonc`가 `public` 폴더를 사이트로 공개해요.
Cloudflare 빌드 설정: Build command는 비워두고, Deploy command는 `npx wrangler deploy`.

## 채워야 할 곳
`[YOUR PRICE]`, `[신청 링크]`, `[YOUR EMAIL]` 을 검색해서 실제 값으로 바꿔주세요.
