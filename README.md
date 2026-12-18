# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-18 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-18 | [2027년 상반기 KDB NextONE 대구 1기 스타트업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179828) | 씨엔티테크 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 상반기 KDB NextONE 14기 스타트업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179818) | 씨엔티테크 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 상반기 KDB NextONE 부산 6기 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179815) | 한국산업은행 지역성장부문장 | K-Startup 사업공고 |
| 2026-12-18 | [「벤처확인 도전기업」인증 획득 가능성 진단 평가 신청기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179954) | (사)한국중소기업발전협회 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 서울영커리언스 인턴십 참여기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179952) | 서울특별시 | K-Startup 사업공고 |
| 2026-12-18 | [2027 상반기 중랑창업지원센터 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179931) | 중랑창업지원센터 | K-Startup 사업공고 |
| 2026-12-18 | [2030 해외창업 아카데미](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179893) | (재)한국시장경제진흥원 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 대전광역시 서구 청년창업지원센터 입주기업 1차 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179966) | 대전서구청년창업지원센터 | K-Startup 사업공고 |
| 2026-12-18 | [2026 '글로컬 미래도시 혁신 프로그램' 스타트업 역량 강화 1:1 전문가 멘토링](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179978) | 서울창업허브 창동 | K-Startup 사업공고 |
| 2026-12-20 | [[코칭데이] 현직 엔지니어가 직접 검토하는 하드웨어 설계·금형·양산 1:1 무료 상담](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179934) | 인탑스 주식회사  | K-Startup 사업공고 |
| 2026-12-20 | [2026 년 법인 이익잉여금·가지급금 정리 무료 사전검진 지원사업](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179968) | (사)한국중소기업발전협회 | K-Startup 사업공고 |
| 2026-12-20 | [한국항공대학교 창업보육센터 신규 입주기업 모집 공고(12월 20일까지)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179983) | 한국항공대학교 창업보육센터 | K-Startup 사업공고 |
| 2026-12-21 | [ICT 규제샌드박스 AI 기반 규제확인 서비스](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179267) | 정보통신산업진흥원 | K-Startup 사업공고 |
| 2026-12-21 | [인천스타트업파크 부스트 스타트업 MWC 2027 참가기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179939) | (재)인천테크노파크 | K-Startup 사업공고 |
| 2026-12-21 | [[숭실대학교 캠퍼스타운] 프로그래밍 머슬캠프: 인공지능과 데이터 활용과정 참여자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179971) | 숭실대학교 캠퍼스타운사업단 | K-Startup 사업공고 |
| 2026-12-21 | [2026 서울그린바이오허브(구.서울먹거리창업센터) 19차 입주기업 신규 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179965) | 서울그린바이오허브 센터장 | K-Startup 사업공고 |
| 2026-12-22 | [2027년 한국장학재단 창업기숙사 입주생 모집 안내](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179908) | 한국장학재단 | K-Startup 사업공고 |
| 2026-12-23 | [창업 초보를 위한 창업 A-Z 교육](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179912) | 하우그로우 원격평생교육원 | K-Startup 사업공고 |
| 2026-12-23 | [2027년 창업중심대학 신규 주관기관 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179941) | 중소벤처기업부 | K-Startup 사업공고 |
| 2026-12-23 | [2027년도 초격차 스타트업 프로젝트 기술 사업화 주관기관 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179953) | 중소벤처기업부 장관 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-17 | [씨엔티테크, 스포츠와 AI·웰니스의 결합에서 찾은 성장 기회…스타트업 15개사 육성 성과 공유](https://www.venturesquare.net/1138317/) | 벤처스퀘어 |
| 2026-12-17 | [트립스토어, 여행상품 500만개를 AI 에이전트와 연결…메타·시에라 주도 ‘포피’ 설계 파트너 합류](https://www.venturesquare.net/1138325/) | 벤처스퀘어 |
| 2026-12-17 | [벤처기업협회, 채용부터 신입직원 정착까지…고용서비스 우수기관 2회 연속 선정](https://www.venturesquare.net/1138336/) | 벤처스퀘어 |
| 2026-12-17 | [다쏘시스템, 화장품 개발을 가상 실험실로 옮기다…CES 2027서 ‘뷰티 사이언스’ 공개](https://www.venturesquare.net/1138339/) | 벤처스퀘어 |
| 2026-12-17 | [래블업, GPU 확보 넘어 AI 토큰 생산 경쟁으로…‘토큰 팩토리 스위트’ 출시](https://www.venturesquare.net/1138356/) | 벤처스퀘어 |
| 2026-12-17 | [엑스포럼 신현대 대표, 전시산업을 서울의 관광 자산으로…‘2026 서울관광대상’ 시장 표창 수상](https://www.venturesquare.net/1138350/) | 벤처스퀘어 |
| 2026-12-17 | [비이아이(BEI), 전고체전지 양산의 비용 장벽 낮춘다…262.7억원 규모 DCP 과제 최종 선정](https://www.venturesquare.net/1138360/) | 벤처스퀘어 |
| 2026-12-17 | [유메타랩, 운세 산업에 AI 기술 접목…‘호리AI’ 출시 10개월 만에 매출 30억원](https://www.venturesquare.net/1138376/) | 벤처스퀘어 |
| 2026-12-17 | [씨엔티테크, 벤처스튜디오 1호 ‘닥터 두리틀’ 흥행 가능성 확인…뮤지컬 일간 예매 7위](https://www.venturesquare.net/1138384/) | 벤처스퀘어 |
| 2026-12-17 | [유모스원, 4개 물류·모빌리티 서비스 ‘잇’으로 일원화…창고관리 ‘잇스탁’ 1.0 선보여](https://www.venturesquare.net/1138396/) | 벤처스퀘어 |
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
