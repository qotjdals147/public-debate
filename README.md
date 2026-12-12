# 공용공간 에티켓 논쟁 (public-debate)

지하철·카페·영화관·헬스장·아파트에서 의견이 갈리는 장면 90개를 카드로 보여 주는 무료 찬반 토론 웹앱입니다.

- 주소: https://appfac-public-debate.pages.dev
- 5개 갈래: 대중교통 / 카페·식당 / 영화관·공연 / 헬스장·도서관 / 주거·공용
- 기능: 중복 없는 셔플 큐, 이전·다음, 기기 안에서만 집계되는 양쪽 투표, `?q=ID` 문항 딥링크, `?f=갈래` 필터 딥링크, 공유
- 저장: `localStorage`의 `ap_public_debate_v1` 키만 사용 (서버 없음)
- 구성: `index.html`, `data.js`(문항), `app.js`(공통 엔진), `styles.css`, `privacy/`, `terms/`, `ads.txt`, `robots.txt`, `sitemap.xml`, `og.png`

## 배포

Cloudflare Pages(앱팩 공용 계정)에 정적 파일을 그대로 올리는 방식입니다. 빌드 단계는 없습니다.

문항을 고칠 때는 `data.js`의 `items`만 수정하고, `node -e`로 JSON 파싱이 되는지 확인한 뒤 다시 업로드합니다.
