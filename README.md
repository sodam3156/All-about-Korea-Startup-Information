# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-10 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-10 | [2027년 상반기 「IBK창공(創工) 서울대캠프」 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179814) | IBK기업은행 IBK창공(創工) 서울대캠프 | K-Startup 사업공고 |
| 2026-12-10 | [2027년 상반기「IBK창공(創工) UNIST캠프」모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179834) | IBK기업은행 | K-Startup 사업공고 |
| 2026-12-10 | [「2027년 농촌창업 경진대회」 참가자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179829) | 농림축산식품부장관 | K-Startup 사업공고 |
| 2026-12-10 | [2026 DDM Startup Home Coming (우리의 성장이 만드는 변화)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179827) | DDM 청년창업센터 유니콘  | K-Startup 사업공고 |
| 2026-12-10 | [「유니콘 랩(U-Lab) 대구」2026년 3차 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179903) | 대구창조경제혁신센터 | K-Startup 사업공고 |
| 2026-12-10 | [[알파브라더스] 「2026 충청 스타트업 벤처포럼」 3회차-파트너링 참가 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179889) | 알파브라더스 | K-Startup 사업공고 |
| 2026-12-10 | [2026년 여성창업 멘토링 및 컨설팅 참여자 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179913) | 달구벌여성인력개발센터 | K-Startup 사업공고 |
| 2026-12-10 | [모두의 창업 프로젝트 IR 고도화 패키지 재도전자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179929) | 동국대학교 산학협력단 BMC창업보육센터 | K-Startup 사업공고 |
| 2026-12-11 | [2026 SVC Seoul Membership(Global) Recruitment Announcement](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=178803) | President of KISED | K-Startup 사업공고 |
| 2026-12-11 | [2026 SVC Seoul 멤버십(확장형) 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=178802) | 창업진흥원장 | K-Startup 사업공고 |
| 2026-12-11 | [신산업 분야 및 시장전문가 예비위원단 공개모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179698) | 창업진흥원 | K-Startup 사업공고 |
| 2026-12-11 | [앤틀러 이노베이션 포럼 : Breakthrough & Scale](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179816) | 앤틀러코리아 주식회사  | K-Startup 사업공고 |
| 2026-12-11 | [경기과학기술대학교 창업보육센터 입주기업 모집 10차](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179863) | 경기과학기술대학교 창업보육센터 | K-Startup 사업공고 |
| 2026-12-11 | [2026년 3차 포텐셜씨드(Potential Seed) 경작형 프로그램 참여기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179860) | (재)울산창조경제혁신센터 | K-Startup 사업공고 |
| 2026-12-11 | [2026년 서울창업센터 관악 하반기 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179878) | 서울창업센터 관악 | K-Startup 사업공고 |
| 2026-12-11 | [2026년 3차 서울 AI 허브 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179875) | 서울 AI 허브 | K-Startup 사업공고 |
| 2026-12-11 | [2027년 양천공공오(공공형 공유오피스) 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179896) | 서울특별시 양천구청 | K-Startup 사업공고 |
| 2026-12-11 | [고려대기술지주(주) 판교인큐베이팅센터 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179932) | 고려대학교기술지주 주식회사   | K-Startup 사업공고 |
| 2026-12-11 | [2027. 마을·청년 공유 플랫폼 어썸332st 카페 창업팀 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179923) | 중원유스센터 | K-Startup 사업공고 |
| 2026-12-11 | [[부산대학교병원] 「2026년 의료·헬스케어 스타트업 인큐베이터 사업 」기술닥터 프로그램 모집 공고(재공고)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179918) | 부산대학교병원 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-09 | [데일리펀딩, 20대 첫 투자에서 30대 자산관리까지…5년 이상 장기 투자자 89.4% 최근 한 달도 활동](https://www.venturesquare.net/1135305/) | 벤처스퀘어 |
| 2026-12-09 | [팀리미티드, 영수증 3000만장이 AI 쇼핑 비서로…‘하리니’ 출시 한 달 만에 주간 이용자 10만명](https://www.venturesquare.net/1135313/) | 벤처스퀘어 |
| 2026-12-09 | [엑스와이지, 공간과 업무에 따라 달라지는 로봇…‘듀스’ 모듈형 하드웨어 설계 공개](https://www.venturesquare.net/1135320/) | 벤처스퀘어 |
| 2026-12-09 | [휴넷이 후원한 무료 CEO 교육 10년…선배 경영인이 후배 기업의 성장 멘토로](https://www.venturesquare.net/1135327/) | 벤처스퀘어 |
| 2026-12-09 | [입시캐스트, 수능 이후 정시 합격예측 11만회 돌파…대학별 환산점수로 지원 전략 비교](https://www.venturesquare.net/1135330/) | 벤처스퀘어 |
| 2026-12-09 | [크림, 팝업에서 플래그십까지…스미스앤레더로 검증하는 K브랜드 해외 진출 모델](https://www.venturesquare.net/1135345/) | 벤처스퀘어 |
| 2026-12-09 | [시선AI, AI 모델보다 중요한 실행 기술…‘인트라젠엑스’ 클로드 코드 90% 성능에 비용은 5분의 1](https://www.venturesquare.net/1135348/) | 벤처스퀘어 |
| 2026-12-09 | [[VS 현장] 혁신을 전시하는 축제에서 비즈니스를 만드는 플랫폼으로…‘컴업 2026’ 역대 최대 규모로 개막](https://www.venturesquare.net/1135359/) | 벤처스퀘어 |
| 2026-12-09 | [센디, 가락시장 출하정보와 화물운송 데이터 연결…농산물 유통 디지털화 지원](https://www.venturesquare.net/1135373/) | 벤처스퀘어 |
| 2026-12-09 | [토니모리 본셉, 성분 중심의 가성비 뷰티 통했다…‘2026 다이소몰 뷰티 결산’ 5관왕 달성](https://www.venturesquare.net/1135376/) | 벤처스퀘어 |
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
