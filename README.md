# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-16 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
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
| 2026-12-18 | [2027 상반기 중랑창업지원센터 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179931) | 중랑창업지원센터 | K-Startup 사업공고 |
| 2026-12-18 | [2030 해외창업 아카데미](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179893) | (재)한국시장경제진흥원 | K-Startup 사업공고 |
| 2026-12-18 | [2027년 대전광역시 서구 청년창업지원센터 입주기업 1차 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179966) | 대전서구청년창업지원센터 | K-Startup 사업공고 |
| 2026-12-18 | [2026 '글로컬 미래도시 혁신 프로그램' 스타트업 역량 강화 1:1 전문가 멘토링](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179978) | 서울창업허브 창동 | K-Startup 사업공고 |
| 2026-12-20 | [[코칭데이] 현직 엔지니어가 직접 검토하는 하드웨어 설계·금형·양산 1:1 무료 상담](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179934) | 인탑스 주식회사  | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-15 | [코스포, 창업 지원 이후의 공백 짚었다…2030 창업가들 “성장 단계 금융 지원 필요”](https://www.venturesquare.net/1137382/) | 벤처스퀘어 |
| 2026-12-15 | [엄마의이유, 배달앱 대신 카카오톡으로 만든 지역 상생 모델…카카오비즈니스 최우수상](https://www.venturesquare.net/1137388/) | 벤처스퀘어 |
| 2026-12-15 | [KOSA, AI·SW 산업계 300여 명 한자리에…2027년 K-AI 풀스택 수출 성과에 집중](https://www.venturesquare.net/1137397/) | 벤처스퀘어 |
| 2026-12-15 | [메타·카카오페이, AI가 상품 찾고 이용자가 결제한다…‘뮤즈’에 간편결제 연동](https://www.venturesquare.net/1137399/) | 벤처스퀘어 |
| 2026-12-15 | [카본식스, 우리 공장에 AI 로봇이 통할까…창원에 하루 만에 검증하는 피지컬 AI 허브 개소](https://www.venturesquare.net/1137416/) | 벤처스퀘어 |
| 2026-12-15 | [업비트, 첫 월급부터 금융사기 예방까지…수능 마친 고3에 미래 금융교육](https://www.venturesquare.net/1137415/) | 벤처스퀘어 |
| 2026-12-15 | [클리카, 뉴욕 나스닥 타워에 등장한 온디바이스 AI 기술…퀄컴·보다폰과 글로벌 협력 접점 확보](https://www.venturesquare.net/1137424/) | 벤처스퀘어 |
| 2026-12-15 | [한국딥러닝, 문서 AI에서 산업별 업무 자동화로…하반기 신규 수주액 4.6배](https://www.venturesquare.net/1137433/) | 벤처스퀘어 |
| 2026-12-15 | [집품, 실거주 후기가 부동산 거래 데이터로…가입자 300만명 돌파 눈앞](https://www.venturesquare.net/1137432/) | 벤처스퀘어 |
| 2026-12-15 | [이노그리드·베스핀글로벌, 공공 AX의 실행 환경 만든다…데이터 인프라와 AI 에이전트 결합](https://www.venturesquare.net/1137441/) | 벤처스퀘어 |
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
