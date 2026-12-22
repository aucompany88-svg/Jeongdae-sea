# 정대씨 AI 검색용 소개 페이지

제주 노형동 이자카야 **정대씨(jeongdae Sea)** 의 다국어 소개 페이지입니다.
한국어 · English · 简体中文를 한 페이지에서 전환하며, 구글·네이버·ChatGPT 같은 AI 검색이 매장 정보를 정확히 읽고 인용할 수 있도록 구조화 데이터(Schema.org)를 넣었습니다.

- **공개 주소**: https://aucompany88-svg.github.io/Jeongdae-sea/
- **저장소**: https://github.com/aucompany88-svg/Jeongdae-sea (public, GitHub Pages · `main` 브랜치 루트)

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 소개 페이지 본문 (디자인 + 한·영·중 + JSON-LD) |
| `llms.txt` | AI 크롤러용 요약 파일 (한·영·중, 메뉴·영업시간·FAQ·인용 방법) |
| `robots.txt` | 검색·AI 크롤러 허용 설정 + sitemap 위치 |
| `sitemap.xml` | 검색엔진 제출용 사이트맵 |
| `images/` | 매장·음식 사진 (웹용 리사이즈·압축) + 링크 미리보기 `og-cover.jpg` |
| `build_schema.py` | JSON-LD를 만드는 스크립트 (메뉴·가격·이미지 원본) |
| `schema.jsonld` | `build_schema.py`가 만든 JSON-LD (index.html 안의 블록과 동일) |
| `tools/prepare_images.py` | 원본 사진을 웹용 크기로 줄이는 스크립트 |
| `verify.py` | JSON-LD 문법·링크·이미지·언어·공개 URL 검증 스크립트 |

`build_schema.py`, `verify.py`, `tools/` 는 배포용 저장소에는 올리지 않습니다(사이트 동작과 무관).

## 사진

`images/` 의 사진은 2026-12-16에 매장에서 받은 원본을 긴 변 1400~1600px, JPEG 품질 85~86으로 줄인 것입니다.
원본은 `attachments/2026-12-16/` 에 있습니다. 사진을 바꾸려면 `tools/prepare_images.py` 의 `JOBS` 목록에 원본 파일명과 저장 이름을 적고 실행하세요.

| 파일 | 내용 | 쓰이는 곳 |
|---|---|---|
| `chefs-counter.jpg` | 두 셰프가 카운터에서 초밥 접시를 건네는 컷 | 히어로, `og-cover` 원본 |
| `chef-black-white.jpg` | 흑백 셰프 초밥 쥐는 컷 | 소개(About) |
| `sashimi-platter.jpg` | 참치·우니·관자 모듬 숙성회 | 대표 메뉴 |
| `mackerel-botcho.jpg` | 고등어봉초밥 | 대표 메뉴 |
| `oysters.jpg` | 제철 생굴 | 사진 갤러리 |
| `oden-nabe.jpg` | 오뎅나베 | 사진 갤러리 |
| `pork-katsu.jpg` | 흑돼지안심카츠 | 사진 갤러리 |
| `clams-sake.jpg` | 백합 조개 술찜 | 사진 갤러리 |
| `fish-whole.jpg` | 대방어·삼치·광어 원물 손질 | 사진 갤러리 |
| `hero-exterior.jpg` | 밤의 매장 외관·테라스 | 사진 갤러리 |
| `terrace.jpg` | 테라스와 열린 창 | 공간 |
| `og-cover.jpg` | 링크 미리보기 1200×630 | og:image / twitter:image |

## 미리보기

`index.html`을 브라우저로 열면 바로 보입니다. (이미지는 같은 폴더의 `images/`를 상대경로로 불러옵니다.)

```bash
cd work/jeongdae-sea-site
python3 -m http.server 8765
# 브라우저에서 http://localhost:8765/index.html
```

## 배포

공개 주소는 `https://aucompany88-svg.github.io/Jeongdae-sea/` 로 정해져 있고, 아래 세 곳이 이 주소를 가리킵니다.

1. `index.html` 의 `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`
2. JSON-LD `Restaurant` 의 `url`, `image`(전체 주소), `menu`, `logo`
3. `llms.txt`, `robots.txt`, `sitemap.xml`

주소가 바뀌면 `build_schema.py` 의 `BASE` 상수를 고치고 `python3 build_schema.py > schema.jsonld` 로 다시 만든 뒤, index.html의 JSON-LD 블록을 새 내용으로 바꿉니다.

배포는 `main` 브랜치 루트를 그대로 올리면 됩니다(스크립트 제외). 올린 뒤 15~60초 안에 반영됩니다.

GitHub Pages는 저장소 **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save**로 한 번만 켜 두면 됩니다. Pickle의 GitHub App 연결에는 Pages 관리 권한이 없어(`403 Resource not accessible by integration`, 2026-12-22 확인) `tools/deploy.sh`가 API로 켜지 못하면 안내만 출력합니다. 켜져 있으면 다음 푸시부터는 자동으로 반영됩니다.

## 게시 후 할 일 (AI 검색 노출)

1. **구글 비즈니스 프로필 → 웹사이트** 항목에 새 주소 넣기 (AI 검색이 가장 많이 참고하는 경로)
2. **네이버 서치어드바이저**(searchadvisor.naver.com)에 사이트 등록 → `robots.txt`·`llms.txt`·`sitemap.xml` 수집 요청
3. **구글 서치 콘솔**(search.google.com/search-console)에 등록 → `sitemap.xml` 제출·색인 요청
4. 인스타그램 `@jeongdae___sea` 프로필 링크를 이 페이지로 바꿀지 결정
5. 게시 후 1~2주 뒤 구글에서 `site:aucompany88-svg.github.io/Jeongdae-sea/` / `정대씨 이자카야` 검색해 색인 확인

## 정보를 고칠 때

- **영업시간·전화·주소·메뉴·가격**은 세 곳에 나뉘어 있습니다: `index.html` 본문, `index.html` 안의 JSON-LD, `llms.txt`. 셋을 함께 고쳐 주세요.
- 메뉴·가격을 크게 바꿀 때는 `build_schema.py`의 `MENU` 목록을 고치고 `python3 build_schema.py > schema.jsonld` 로 다시 만든 뒤, `index.html`의 JSON-LD 블록을 새 내용으로 바꾸는 편이 안전합니다.
- 일요일 연중무휴로 바뀌면: `index.html`의 요일 표기, JSON-LD `openingHoursSpecification`(일요일 추가), `closedDays` 항목, `llms.txt`, 그리고 네이버·구글 영업시간까지 함께 수정해야 합니다.
- 수정 후에는 `python3 verify.py` 로 검증하세요.

## 사실 근거

- 주소·전화 `010-7179-8811`·영업시간(월~토 18:00~01:00, 라스트오더 23:30, 일요일 휴무)·워크인·주류 선택·포장 불가·콜키지(와인·사케 3만 원, 위스키 5만 원)·좌석 구성·주차 3곳: 매장이 직접 정리해 준 기본정보(2026-12-08 ~ 12-11, 스마트플레이스 반영본)
- 메뉴 30종과 가격: 2026-12-10 네이버 스마트플레이스에 등록한 메뉴판
- 도보 시간: 카카오맵 도보 경로 (그랜드 하얏트 제주 10분·0.6km, 메종 글래드 제주 9분·0.6km, 신라스테이 제주 14분·0.9km)
- 좌표 33.484061, 126.485115: 카카오맵 주소 검색 결과
- 사진 9장: 2026-12-16 매장 촬영본 중 사용자가 고른 컷
