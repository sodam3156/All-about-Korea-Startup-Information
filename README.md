# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-15 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-15 | [블루포인트파트너스 스타팅포인트 Bay7 참여팀 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179302) | ㈜블루포인트파트너스 | K-Startup 사업공고 |
| 2026-12-15 | [2026년 특허출원·등록 비용 바우처 지원사업 18차(하반기 11차)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179894) | (사)한국중소기업발전협회 | K-Startup 사업공고 |
| 2026-12-15 | [26년 12월 스타트업 언론 홍보 지원사업 참가사 모집 공고(1차)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179917) | 스타트업 데일리 | K-Startup 사업공고 |
| 2026-12-15 | [창업기업 ESC 경영전략 및 위기관리 무료 특강](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179962) | 충북대학교 글로벌(G)테크벤처센터 | K-Startup 사업공고 |
| 2026-12-15 | [2026 창업보육센터·충북지방중소벤처기업청 수출상담회 안내](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179955) | 충북대학교 글로벌(G)테크벤처센터 | K-Startup 사업공고 |
| 2026-12-16 | [소버린 AX 얼라이언스 참여 스타트업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179825) | 서울창조경제혁신센터 | K-Startup 사업공고 |
| 2026-12-16 | [2026 극지 데이터 융합 스케일업' 최종 데모데이 참관객 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179964) | 극지연구소 | K-Startup 사업공고 |
| 2026-12-16 | [2027년 창업 및 충북지역기업지원사업설명회](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179963) | 충북대학교 글로벌(G)테크벤처센터 | K-Startup 사업공고 |
| 2026-12-16 | [2026년 강북창업지원센터 12월 창업상담 프로그램 참가자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179961) | 강북창업지원센터 | K-Startup 사업공고 |
| 2026-12-16 | [2026 GIPA 스마트테크 사업 성과공유회 개최](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179974) | 고양산업진흥원 | K-Startup 사업공고 |
| 2026-12-16 | [2026년 스타트업 전문 분야 컨설팅 WEEK 참여자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179986) | 광진경제허브센터 | K-Startup 사업공고 |
| 2026-12-17 | [2026 AI 솔루션 세미나 - AI 트랜스포메이션 전략](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179888) | 서울창업허브 창동 | K-Startup 사업공고 |
| 2026-12-17 | [2026년 서울형 R&D 성과공유회 개최 안내](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179960) | 서울경제진흥원 | K-Startup 사업공고 |
| 2026-12-17 | [[도봉구청년창업센터] 2027년 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179959) | 도봉구 청년창업센터장 | K-Startup 사업공고 |
| 2026-12-17 | [서대문청년창업센터 기업입주공간 2027년 상반기 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179972) | 서대문구청장 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 상반기 KDB NextONE 대구 1기 스타트업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179828) | 씨엔티테크 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 상반기 KDB NextONE 14기 스타트업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179818) | 씨엔티테크 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 상반기 KDB NextONE 부산 6기 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179815) | 한국산업은행 지역성장부문장 | K-Startup 사업공고 |
| 2026-12-18 | [「벤처확인 도전기업」인증 획득 가능성 진단 평가 신청기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179954) | (사)한국중소기업발전협회 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 서울영커리언스 인턴십 참여기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179952) | 서울특별시 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-14 | [플리토, AI의 ‘일하는 능력’ 평가한다…실무형 에이전트 벤치마크 공개](https://www.venturesquare.net/1136878/) | 벤처스퀘어 |
| 2026-12-14 | [스파크플러스, 공유오피스 10년의 성과…고객 81% 추천 의향·4년 연속 흑자 기록](https://www.venturesquare.net/1136888/) | 벤처스퀘어 |
| 2026-12-14 | [어센트 AI, 브랜드 인지도보다 ‘구매 상황’에 주목…상하이서 글로벌 성장 전략 제시](https://www.venturesquare.net/1136901/) | 벤처스퀘어 |
| 2026-12-14 | [케어링, 돌봄 현장의 경험을 전국 센터의 자산으로…제2회 ‘케어링 한마당’ 성료](https://www.venturesquare.net/1136904/) | 벤처스퀘어 |
| 2026-12-14 | [갤럭시코퍼레이션, 로봇 공연도 유료 콘텐츠 시대…도쿄 ‘로봇 아레나’ 전석 매진](https://www.venturesquare.net/1136910/) | 벤처스퀘어 |
| 2026-12-14 | [클로저랩스, 독일 제조 현장에 온톨로지 AI 적용…엑솔루션 브레멘 공장서 실증 추진](https://www.venturesquare.net/1136916/) | 벤처스퀘어 |
| 2026-12-14 | [위로보틱스, 이동과 정밀 조작을 하나의 로봇으로…CES 2027서 ‘ALLEX-02’ 첫 공개](https://www.venturesquare.net/1136931/) | 벤처스퀘어 |
| 2026-12-14 | [트러스테이, 입주민 의견을 데이터로 관리…주거플랫폼 업계 첫 소비자중심경영 인증](https://www.venturesquare.net/1136938/) | 벤처스퀘어 |
| 2026-12-14 | [코리아스타트업포럼, 55개국 혁신 기업이 만난 ‘컴업 2026’…글로벌 투자·사업 협력의 장으로](https://www.venturesquare.net/1136952/) | 벤처스퀘어 |
| 2026-12-14 | [에스투더블유, AI가 다시 쓴 코드에서도 저작권 식별…국제 보안학회서 ‘SWIFT’ 공개](https://www.venturesquare.net/1136950/) | 벤처스퀘어 |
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
