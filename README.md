# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-13 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-13 | [2027년 「송파ICT청년창업지원센터」 입주 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179824) | 송파ICT청년창업지원센터장 | K-Startup 사업공고 |
| 2026-12-13 | [2026년 제2차 공간정보 창업지원센터 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179905) | 한국국토정보공사 | K-Startup 사업공고 |
| 2026-12-13 | [[서울소셜벤처허브] 2027년 서울소셜벤처허브 1차 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179850) | 서울소셜벤처허브 | K-Startup 사업공고 |
| 2026-12-13 | [[강남넥스트허브] 2026 강남 넥스트허브 9회차 신규입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179926) | 서울특별시 강남구청 | K-Startup 사업공고 |
| 2026-12-13 | [경기창업혁신공간 서부권 「스담스담」(오픈 네트워킹) 5회차](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179950) | 경기도경제과학진흥 | K-Startup 사업공고 |
| 2026-12-13 | [[유디임팩트] 2026 언더우먼 임팩트 커뮤니티 6기 Global 트랙 참여기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179948) | 유디임팩트 | K-Startup 사업공고 |
| 2026-12-13 | [2026년 모두의 창업 재도전 프로그램 2회차 "Startup Re– AI로 다시 만드는 창업 아이디어" 참여자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179975) | 관악중소벤처진흥원 | K-Startup 사업공고 |
| 2026-12-14 | [2026년 8회차 지식재산권 무료 초청교육 수요조사](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179717) | 한국특허정보원 | K-Startup 사업공고 |
| 2026-12-14 | [2026년 초기창업패키지 헥토파이낸셜 오픈이노베이션 밋업 참가기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179911) | 씨엔티테크(주) | K-Startup 사업공고 |
| 2026-12-14 | [dcamp global Gateway x GENDA Capital](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179891) | 재단법인 은행권청년창업재단 | K-Startup 사업공고 |
| 2026-12-14 | [문경시 1인 창조기업 지원센터 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179927) | 문경시1인창조기업지원센터장 | K-Startup 사업공고 |
| 2026-12-15 | [블루포인트파트너스 스타팅포인트 Bay7 참여팀 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179302) | ㈜블루포인트파트너스 | K-Startup 사업공고 |
| 2026-12-15 | [2026년 특허출원·등록 비용 바우처 지원사업 18차(하반기 11차)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179894) | (사)한국중소기업발전협회 | K-Startup 사업공고 |
| 2026-12-15 | [26년 12월 스타트업 언론 홍보 지원사업 참가사 모집 공고(1차)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179917) | 스타트업 데일리 | K-Startup 사업공고 |
| 2026-12-15 | [창업기업 ESC 경영전략 및 위기관리 무료 특강](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179962) | 충북대학교 글로벌(G)테크벤처센터 | K-Startup 사업공고 |
| 2026-12-15 | [2026 창업보육센터·충북지방중소벤처기업청 수출상담회 안내](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179955) | 충북대학교 글로벌(G)테크벤처센터 | K-Startup 사업공고 |
| 2026-12-16 | [소버린 AX 얼라이언스 참여 스타트업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179825) | 서울창조경제혁신센터 | K-Startup 사업공고 |
| 2026-12-16 | [2026 극지 데이터 융합 스케일업' 최종 데모데이 참관객 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179964) | 극지연구소 | K-Startup 사업공고 |
| 2026-12-16 | [2027년 창업 및 충북지역기업지원사업설명회](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179963) | 충북대학교 글로벌(G)테크벤처센터 | K-Startup 사업공고 |
| 2026-12-16 | [2026년 강북창업지원센터 12월 창업상담 프로그램 참가자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179961) | 강북창업지원센터 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-11 | [[리포트+] AI는 일하는 방식을 바꿨지만 창업자의 낙관론은 줄었다…데이터로 돌아본 2026년 스타트업 생태계 결산](https://www.venturesquare.net/1136722/) | 벤처스퀘어 |
| 2026-12-12 | [[VS 기획] 스마트폰을 꺼내지 않는 시대…구글은 왜 AI를 안경에 담았나](https://www.venturesquare.net/1136711/) | 벤처스퀘어 |
| 2026-12-12 | [티오리 ‘진트’ 팀, 글로벌 클라우드 보안 대회 3위…출전 종목 모두 취약점 검증 성공](https://www.venturesquare.net/1136740/) | 벤처스퀘어 |
| 2026-12-12 | [시큐리티스코어카드, 협력업체까지 양자컴퓨터 보안 위협 점검…‘퀀텀 레디니스’ 출시](https://www.venturesquare.net/1136746/) | 벤처스퀘어 |
| 2026-12-11 | [스타스테크, 불가사리로 만든 제설제 캐나다 도로에 적용…퀘벡 3개 도시서 실증](https://www.venturesquare.net/1135961/) | 벤처스퀘어 |
| 2026-12-11 | [시높시스, 반도체 설계 탐색 범위 최대 100배로…AI·멀티피직스 통합 ‘센타우루스 II’ 공개](https://www.venturesquare.net/1135965/) | 벤처스퀘어 |
| 2026-12-11 | [시선AI, 일본 노후 IT 시스템 전환 수요 겨냥…테크노블러드와 AI·보안 솔루션 공급 계약](https://www.venturesquare.net/1135976/) | 벤처스퀘어 |
| 2026-12-11 | [팀스파르타, AI 교육 설문 1.9만건 분석…기업 AX의 과제는 ‘현업 적용’](https://www.venturesquare.net/1135979/) | 벤처스퀘어 |
| 2026-12-11 | [ZUZU·미래에셋증권, 상법 개정 이후 기업의 주식보상 전략 모색…‘2027 자본시장’ 세미나 개최](https://www.venturesquare.net/1135997/) | 벤처스퀘어 |
| 2026-12-11 | [크래프톤, 이스탄불서 배틀그라운드 세계 최강팀 가린다…‘펍지 유나이티드 2026’ 개막](https://www.venturesquare.net/1135998/) | 벤처스퀘어 |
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
