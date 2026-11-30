# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-01 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-01 | [서부 경기문화창조허브 공간입주 18기 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179856) | 경기콘텐츠진흥원 | K-Startup 사업공고 |
| 2026-12-01 | [[ART-AI ACADEMY] AI 숏폼 워크숍](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179849) | 마포청년창업취업지원센터 나루 | K-Startup 사업공고 |
| 2026-12-01 | [[한양대학교] AI 창업 인사이트 특강 참가자 모집(12/2(수) 18:00)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179899) | 한양대학교 창업지원단 | K-Startup 사업공고 |
| 2026-12-02 | [2026년도 스타트업 및 중소기업 성장전략 세미나 참가기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179684) | 사단법인 한국스타트업육성협회 | K-Startup 사업공고 |
| 2026-12-02 | [2026년 위치정보 보호조치 교육 (8차)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179830) | (주)아이전스 | K-Startup 사업공고 |
| 2026-12-02 | [2026 첨단산업 스케일업 AX·PoC 지원 성과공유회](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179854) | 경기창조경제혁신센터 | K-Startup 사업공고 |
| 2026-12-02 | [[연세대학교·이화여자대학교·건국대학교] 2026 AI × 바이오 융합기술 파트너링데이 개최](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179842) | (주)시공아이피씨 | K-Startup 사업공고 |
| 2026-12-02 | [서울디자인런 2026 - 돈 없이도 줄 세우는 브랜드의 비밀](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179886) | (주)오픈놀 | K-Startup 사업공고 |
| 2026-12-02 | [「2026년 제4회 부기테크 투자쇼 」일반 참가자(참관객) 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179883) | 부산기술창업투자원 | K-Startup 사업공고 |
| 2026-12-02 | [「제3회 K-ROBOTICS STARTUP CUP」 GRAND FINAL 참가 신청(~12/3 목)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179874) | (주)아이피에스벤처스 | K-Startup 사업공고 |
| 2026-12-02 | [2026 서울창업허브 공덕 12월 허브아워 - 투자, 유통, 브랜드](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179873) | (재)서울경제진흥원 | K-Startup 사업공고 |
| 2026-12-02 | [2026년 시흥 R-AI-S-E 워케이션 참가자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179904) | 조슈아파트너스(주) | K-Startup 사업공고 |
| 2026-12-02 | [2026년 보건의료 빅데이터 미래포럼](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179857) | 건강보험심사평가원 | K-Startup 사업공고 |
| 2026-12-02 | [2026 세종창업페스티벌 11. 30(월)~12. 2(수) / 정부세컨벤션센터](https://ccei.creativekorea.or.kr/sejong/service/program_view.do?no=10658&sMenuType=00040001&cntry_nm=sejong) | 세종창조경제혁신센터 지원프로그램 | 세종창조경제혁신센터 지원프로그램 |
| 2026-12-03 | [VC밋업 : 4인의 심사역과 함께하는 테이블토크](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179756) | 관악구청 | K-Startup 사업공고 |
| 2026-12-03 | ['2026 Shinhan Future's Lab Demo Day' 참관 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179837) | 신한퓨처스랩 | K-Startup 사업공고 |
| 2026-12-03 | [[창업행사] IR 피칭·피치덱 완성, 1:1 피치덱 밀착 멘토링까지 한 번에!!!](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179871) | 마포청년창업취업지원센터 나루 | K-Startup 사업공고 |
| 2026-12-03 | [클리마 살롱 : 오피스아워(Officehour)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179864) | 블루포인트파트너스 | K-Startup 사업공고 |
| 2026-12-03 | [2026년 광교 바이오허브 랩 스테이션 참여기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179840) | 경기도경제과학진흥원 | K-Startup 사업공고 |
| 2026-12-03 | [한국항공대학교 창업보육센터 신규 입주기업 모집 공고(12월 3일까지)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179879) | 한국항공대학교 창업보육센터 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-11-30 | [[VS 현장] 성과 공유부터 비즈니스 네트워킹·사회공헌까지…SBA가 기업의 ‘다음 성장’을 돕는 법](https://www.venturesquare.net/1132282/) | 벤처스퀘어 |
| 2026-11-30 | [워터베이션, ‘큐에어워셔’ 국내·글로벌 공식몰 오픈…시장 확대 본격화](https://www.venturesquare.net/1132479/) | 벤처스퀘어 |
| 2026-11-30 | [세종창조경제혁신센터, 스타트업 11개사 후속투자 연결…창업BuS 파이널 IR 연다](https://www.venturesquare.net/1132487/) | 벤처스퀘어 |
| 2026-11-30 | [엑스와이지, 무신사 앱 혜택을 로봇 카페로…서울숲점에 ‘바리스브루’ 2호 공급](https://www.venturesquare.net/1132496/) | 벤처스퀘어 |
| 2026-11-30 | [캐치테이블, 11월부터 달아오른 연말 외식 시장…12월 방문 예약 역대 최대 기록](https://www.venturesquare.net/1132497/) | 벤처스퀘어 |
| 2026-11-30 | [DHP, 디지털 헬스케어 초기기업 11곳 육성…투자유치 27억원으로 목표치 9배 달성](https://www.venturesquare.net/1132505/) | 벤처스퀘어 |
| 2026-11-30 | [제주창조경제혁신센터, 4년간 77건 실증 매칭…제주를 스타트업의 기술 검증 무대로](https://www.venturesquare.net/1132508/) | 벤처스퀘어 |
| 2026-11-30 | [팝마트, 아이브 캐릭터 ‘미니브’를 패션 아이템으로…K팝 IP 협업 다각화](https://www.venturesquare.net/1132525/) | 벤처스퀘어 |
| 2026-11-30 | [보이스루, 크리에이터에게 AI 매니저를…채널 운영부터 콘텐츠 기획까지 맡는 ‘포스트림 AI 에이전트’ 출시](https://www.venturesquare.net/1132534/) | 벤처스퀘어 |
| 2026-11-30 | [루센트블록, 조각투자 거래소 ‘2개사 제한’ 규제심사 요청…인가정책 적법성 쟁점으로](https://www.venturesquare.net/1132520/) | 벤처스퀘어 |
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
