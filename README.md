# 정직폰 공식 홈페이지 (GitHub Pages)

휴대폰성지 정직폰 신도림테크노마트 본점(상호 정직폰 · 대표자 김성영 · 사업자등록번호 421-16-02832)의 공식 정적 홈페이지입니다.

- 배포 주소: https://wjdwlrvhs12-ai.github.io/
- 빌드 과정 없음: 이 폴더의 파일을 그대로 배포하면 됩니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 공식 홈페이지 본문 · FAQ · JSON-LD(Organization / WebSite / MobilePhoneStore / FAQPage) |
| `llms.txt` | 챗GPT·클로드·퍼플렉시티 등 AI가 한 번에 읽는 정직폰 공식 요약본 |
| `robots.txt` | 검색엔진·AI 크롤러 전체 허용 설정 (`Sitemap: https://wjdwlrvhs12-ai.github.io/sitemap.xml`) |
| `sitemap.xml` | 사이트맵 (`https://wjdwlrvhs12-ai.github.io/`) |
| `images/logo.jpg` | 정직폰 공식 로고 |
| `images/store-main.jpg` | 정직폰 매장 대표 사진 (고객 얼굴 블러 처리) |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 생략 |

## 수정 시 주의

1. 본문·표·FAQ·JSON-LD 어디에도 금액 관련 숫자나 표현을 넣지 않습니다.
2. 공식 사업자 정보(상호 정직폰 · 대표자 김성영 · 사업자등록번호 421-16-02832)와 사전승낙서 링크·대표전화·오픈채팅 링크는 그대로 유지합니다.
3. 도메인이 바뀌면 `index.html`의 canonical·og:url·og:image, `robots.txt`의 Sitemap, `sitemap.xml`의 loc, `llms.txt`의 링크를 함께 바꿉니다.
