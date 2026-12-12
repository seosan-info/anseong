# 안성시 생활정보 — `anseong`

경기도 안성시(1읍 11면 3행정동 · 33법정동) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/anseong/`
- 상단 허브: `/gyeonggi/?me=1` (경기도 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 327곳 (약국 96 · 치과 62 · 한의원·한방 39 · 보건기관 25 …) | 카카오맵 안성시 전수(15개 읍·면·동 교차) + 건강보험심사평가원·E-Gen 진료시간 교차(카카오 panel3) |
| 🛒 마트·편의 | 498곳 (편의점 347 · 동네마트 100 · 대형마트·슈퍼 34 · 전통시장 6 · 생활·편의 11) | 카카오맵 |
| 💪 운동·체육 | 291곳 (골프 116 · 헬스 63 · 태권도·무예 60 · 요가·필라테스 27 · 공공체육·수영 25) | 카카오맵 |
| 🛝 놀이터·키즈 | 66곳 (근린공원·놀이터 57 · 키즈카페 9) | 카카오맵 |
| 🚗 나들이 | 722곳 (1시간 271 · 1~2시간 426 · 2~3시간 25) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(안성시청 출발, ×1.03 보정) |
| 🎉 축제·공연 | 11건 (축제·행사 3 · 공연 6 · 전시 2) | 안성맞춤아트홀 공식 전체일정 + 안성시 문화도시 사업·농협안성팜랜드 공식 발표 + 안성시 도서관·안성맞춤박물관 공지 + KOPIS 공연예술통합전산망 (2026-12-12 ~ 2027-03-01 창) |
| 🎁 내주변할인 | 61개 브랜드 · 308개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 안성 매장 실측 |
| 🚌 버스노선표 | 105개 노선 · 5,113개 정류장 | 국토교통부 TAGO(안성시 `31220`) 노선 목록 + 경기버스정보 공개자료(노선별 정류장 순서·좌표) |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동, 인피드 `litt.ly/coupanghalin` 유지 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 약 3.5MB)
- `index.template.html` — 템플릿(`const DATA = __DATA__;` 자리 표시자)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.ANSEONG_CLINIC`, 327곳)
- `routes.json` — 노선·정류장(노선도 모달, 105개 노선)
- `guide/` — 주제별·동·읍·면 정적 SEO 페이지 44개(동·읍·면 34곳), `sitemap.xml`(45 URL), `robots.txt`
- `banner.jpg` · `og.jpg` — 고삼호수·안성맞춤랜드·안성팜랜드 목장 수채화풍 일러스트(생성 이미지)
- `sw.js` · `manifest.json` · 아이콘 — 홈 화면 추가용
- `tools/gen_guide.py` — `index.html`의 `DATA`를 읽어 `guide/`와 `sitemap.xml`을 다시 만든다
- `tools/add_name_index.py` — `gen_guide.py` 다음에 돌려 `guide/index.html`에 「대표 이름 전체 색인」(1,891개)을 붙인다

## 빌드 (로컬 작업 폴더 `/workspace/as`)

```bash
python3 build/clinic_harvest.py 0 261      # 병의원·약국 수집(안성 9개 권역 × 29개 키워드)
python3 build/panel_fetch.py 0 400         # 진료시간 패널(심평원·E-Gen)
python3 build/clinic_build.py              # → anseong/data-clinic.js
python3 build/cat_harvest.py mart big,small,market,cvs,life ''
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial ''   # + '안성 스크린골프·골프연습장' 보강 질의
python3 build/cat_harvest.py park play,kids ''
python3 build/tour_harvest.py 0 90         # 나들이 후보(3시간 권역 82곳)
python3 build/kids_build.py                # OSRM 3시간 이내 선별
python3 build/kids_curate.py 0 46          # 대표 명소 보강(안성·경기 남부·충청·서울)
python3 build/arthall_harvest.py           # 안성맞춤아트홀 전체일정
python3 build/events_build.py              # → raw/events_final.json
python3 build/deals_harvest.py 0 66        # 할인 브랜드 매장
python3 build/routes_gbis.py               # → anseong/routes.json
python3 build/data_build.py                # → anseong/index.html
cd anseong && python3 tools/gen_guide.py   # → guide/ · sitemap.xml
cd anseong && python3 tools/add_name_index.py   # → guide/index.html 이름 색인(gen_guide 뒤에 실행)
```

## 원칙

- 개인 휴대전화(010)·개인 이메일·API 키는 페이지에 넣지 않는다(빌드 단계에서 제거, 화면 0건 확인).
- 나들이 탭에는 `무료주차` 필터·태그·문구를 넣지 않는다(확인되지 않은 정보 금지).
- 대형마트 의무휴업은 안성시 조례(매월 둘째·넷째 수요일, 영업 10:00~22:00) 기준으로 표기한다.
- 지난 일정은 자동으로 숨긴다(종료일 < 오늘). 3개월 창(종료일 2027-03-01 이후)을 넘는 일정은 싣지 않는다.
- `DATA.places`의 `jibun`(법정동·리)은 카카오 원본 지번주소에서 채운다 — 비어 있는 항목 0건.
- 안성시는 구가 없어 동네 칩을 `공도읍 · 안성 시내 · 대덕면 … 고삼면` 13개로 묶고, 카드에는 `[분류] [📍 동·읍·면] [가까운순]` 한 줄만 둔다.
