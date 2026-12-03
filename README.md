# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-03 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-03 | [VC밋업 : 4인의 심사역과 함께하는 테이블토크](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179756) | 관악구청 | K-Startup 사업공고 |
| 2026-12-03 | ['2026 Shinhan Future's Lab Demo Day' 참관 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179837) | 신한퓨처스랩 | K-Startup 사업공고 |
| 2026-12-03 | [[창업행사] IR 피칭·피치덱 완성, 1:1 피치덱 밀착 멘토링까지 한 번에!!!](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179871) | 마포청년창업취업지원센터 나루 | K-Startup 사업공고 |
| 2026-12-03 | [클리마 살롱 : 오피스아워(Officehour)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179864) | 블루포인트파트너스 | K-Startup 사업공고 |
| 2026-12-03 | [2026년 광교 바이오허브 랩 스테이션 참여기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179840) | 경기도경제과학진흥원 | K-Startup 사업공고 |
| 2026-12-03 | [한국항공대학교 창업보육센터 신규 입주기업 모집 공고(12월 3일까지)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179879) | 한국항공대학교 창업보육센터 | K-Startup 사업공고 |
| 2026-12-03 | [스담스담 13회차 참석자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179880) | 경기도경제과학진흥원 | K-Startup 사업공고 |
| 2026-12-04 | [2027년 1인 창조기업 지원센터 상반기 신규 입주기업 1차 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179748) | (재)인천테크노파크 | K-Startup 사업공고 |
| 2026-12-04 | [2027년 G-Space 입주기업 발굴·육성사업 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179799) | (재)경남창조경제혁신센터 | K-Startup 사업공고 |
| 2026-12-04 | [2027년 상반기 경기도여성창업보육센터 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179839) | 경기도일자리재단 남부사업본부장 | K-Startup 사업공고 |
| 2026-12-04 | [[LH한국토지주택공사] 판교제2테크노밸리 기업성장센터(F2블록) 산업시설(임대) 입점기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179783) | 한국토지주택공사 | K-Startup 사업공고 |
| 2026-12-04 | [공공임대주택 상가 활용 청년창업공간 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179773) | 전남광주통합특별시 북구청장 | K-Startup 사업공고 |
| 2026-12-04 | [2026년 여성창업 change-up 피칭 대회 참가자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179862) | 달구벌여성인력개발센터 | K-Startup 사업공고 |
| 2026-12-04 | [AMCHAM-SBA K-Beauty Forum 2026 참가기업 모집(무료)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179844) | 서울경제진흥원 | K-Startup 사업공고 |
| 2026-12-04 | [2026년 초기창업패키지 로켓십 IR 경진대회 참가기업 모집 (4회차: 자율 분야)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179841) | 씨엔티테크(주) | K-Startup 사업공고 |
| 2026-12-06 | [경기창업혁신공간(동부권역_하남) 2026년 11월 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179758) | 경기도경제과학진흥원 | K-Startup 사업공고 |
| 2026-12-06 | [[우리금융그룹] 디노랩 서울8기/경남4기/부산3기 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179796) | 우리금융지주 | K-Startup 사업공고 |
| 2026-12-06 | [2026년 12월 KICXUP 서울 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179852) | 한국산업단지공단,씨엔티테크 | K-Startup 사업공고 |
| 2026-12-06 | [[강동구 청년해냄센터] 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179851) | 강동구 청년해냄센터 | K-Startup 사업공고 |
| 2026-12-06 | [2026년 한국외대 창업보육센터 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179919) | 한국외국어대학교 연구산학협력단 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-03 | [두핸즈 ‘품고’, 미국 LA에 첫 해외 물류센터 개소…월 30만건 출고 역량 확보](https://www.venturesquare.net/1133680/) | 벤처스퀘어 |
| 2026-12-03 | [데일리페이, 블랙프라이데이 선정산 공급액 51.2% 증가…소상공인 자금 회전 지원](https://www.venturesquare.net/1133683/) | 벤처스퀘어 |
| 2026-12-03 | [베스핀글로벌, AI 에이전트의 실행과 통제 기술 공개…‘소프트웨이브 2026’ 참가](https://www.venturesquare.net/1133694/) | 벤처스퀘어 |
| 2026-12-03 | [위버스브레인, 한국인 발화 6억8000만건 기반 발음평가 엔진 고도화…음성 AI 전 과정 내재화](https://www.venturesquare.net/1133701/) | 벤처스퀘어 |
| 2026-12-03 | [업비트, 슈카·박정호 교수와 경제 토크쇼 ‘박슈랩업’ 선보여…디지털자산 넘어 생활경제까지](https://www.venturesquare.net/1133708/) | 벤처스퀘어 |
| 2026-12-03 | [에이슬립, 현대백화점에 수면 AI 기반 편집숍 운영…측정부터 상담·제품 체험까지 한번에](https://www.venturesquare.net/1133713/) | 벤처스퀘어 |
| 2026-12-03 | [와디즈, 중국·일본 이어 대만 브랜드 한국 진출 지원…AI로 소비자 수요 검증한다](https://www.venturesquare.net/1133732/) | 벤처스퀘어 |
| 2026-12-03 | [알스퀘어디자인, 준공 이후 공간 운영까지 책임진다…전국 48시간 내 사후관리 대응](https://www.venturesquare.net/1133740/) | 벤처스퀘어 |
| 2026-12-03 | [이스트시큐리티, 산업 운영망에 제로트러스트 적용…과기정통부 장관상 수상](https://www.venturesquare.net/1133750/) | 벤처스퀘어 |
| 2026-12-03 | [엔바이오셀, 화이자 아태 R&D 심포지엄 공식 연사 초청…경구용 비만치료제 전임상 결과 공개](https://www.venturesquare.net/1133758/) | 벤처스퀘어 |
<!-- AUTO:END -->

## 데이터 구조

| 파일 | 내용 |
|---|---|
| `data/items.jsonl` | 수집된 전체 목록. 1줄 = 공고 1건: `{id, source, category(지원사업\|공지\|뉴스\|행사), title, url, org, posted, deadline, detail, scraped_at}` |
| `data/details/{id}.md` | 지원사업·공지의 상세 페이지 원문(자동 추출, 미가공 텍스트 — 첨부파일 링크 포함) — **지원서 작성 재료** |
| `data/status.jsonl` | 공고별 진행 상태. append-only, **id별 마지막 줄이 유효**: `{id, status(검토\|지원예정\|초안\|제출\|선정\|탈락), memo, updated_at}` |
| `data/source_health.json` | 소스별 연속 0건 스트릭. `{"소스명": {"streak": N, "last_ok": "..."}}` — N≥2면 다이제스트에 경고 |

## 에이전트(헤르메스) 연동

공개 저장소라 인증 없이 raw URL로 읽는다:

```
목록:   https://raw.githubusercontent.com/sodam3156/All-about-Korea-Startup-Information/main/data/items.jsonl
상세:   https://raw.githubusercontent.com/sodam3156/All-about-Korea-Startup-Information/main/data/details/{id}.md
상태:   https://raw.githubusercontent.com/sodam3156/All-about-Korea-Startup-Information/main/data/status.jsonl
```

**"이 공고 지원서 써줘" 흐름**: items.jsonl에서 공고 선택 → `detail` 경로의 md(원문 그대로, 미가공)를 읽고 헤르메스가 직접 정리해 초안 작성 → status.jsonl에 `{"id":"...","status":"초안","memo":"...","updated_at":"..."}` 한 줄 append 후 push (또는 GitHub Contents API PUT). 사람이 GitHub 웹에서 직접 편집해도 된다.

상태를 기록해두면 다음 날 브리핑이 **마감 D-7 이내 진행 중 공고를 자동 리마인드**한다.

## 설정 (저장소 Settings → Secrets and variables → Actions)

전부 **선택**이다 — 아무것도 등록하지 않아도 K-Startup을 뺀 나머지 소스는 정상 수집되고 브리핑은 Actions 로그에 출력된다. 유료 API 키는 어디에도 없다.

| Secret | 용도 | 없으면 |
|---|---|---|
| `DATA_GO_KR_KEY` | [공공데이터포털](https://www.data.go.kr) "K-Startup 조회서비스" 활용신청(무료) 후 발급되는 서비스키 | K-Startup 소스만 스킵 |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | 일일 브리핑 발송 (@BotFather로 봇 생성, 무료) | 텔레그램 미발송 |
| `DISCORD_WEBHOOK_URL` | 일일 브리핑 발송 (채널 설정 → 연동 → 웹후크, 무료) | 디스코드 미발송 |

텔레그램·디스코드 중 하나만 설정해도 되고 둘 다 설정하면 둘 다로 온다. 둘 다 없으면 Actions 로그에만 출력.

## 소스 추가

`scrape.py`의 `SOURCES`에 한 줄 + `FETCHERS`에 대응하는 `fetch_*(source)` 함수 하나. 공식 API/RSS가 있으면 그걸 쓰고, 없으면 정규식으로 목록을 파싱한다(예: `fetch_sjtp_board`). 새 파서를 붙이면 사이트가 개편됐을 때도 `source_health.json`이 자동으로 잡아준다 — 별도 모니터링 코드 불필요.

로컬 실행: `pip install -r requirements.txt && python scrape.py` / 자체 점검: `python test_scrape.py`
