# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2027-01-01 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2027-01-03 | [2027년 창업혁신공간 남서부권(안양) 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179920) | 경기도경제과학진흥원 | K-Startup 사업공고 |
| 2027-01-03 | [2027년 서귀포시 스타트업타운(STARTUPTOWN) 입주기업 3기 모집 ( ~ 01/03 까지)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180012) | 넥스트챌린지 | K-Startup 사업공고 |
| 2027-01-04 | [홍익대학교(세종) 지역 청년&학생 창업 부트캠프「HIVE : Local Value Creator」 신청자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180007) | 홍익대학교 인문사회융합인재양성사업단 | K-Startup 사업공고 |
| 2027-01-05 | [2026 우송대학교 AI 활용 LOCAL 창업교육](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179951) | 우송대학교 | K-Startup 사업공고 |
| 2027-01-05 | [국민대학교 AX-Startup 부트캠프 3기 참가자 모집(AI 실무교육)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179985) | 국민대학교 글로벌창업벤처대학원 | K-Startup 사업공고 |
| 2027-01-05 | [2026 디캠프 배치 10기 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179979) | 재단법인 은행권청년창업재단 | K-Startup 사업공고 |
| 2027-01-05 | [2027년 지역 제조창업허브 협업기관(제조 전문기업) 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180033) | (재)울산테크노파크 | K-Startup 사업공고 |
| 2027-01-06 | [2027년 안양산업진흥원 제1차 신규 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179980) | 안양산업진흥원 | K-Startup 사업공고 |
| 2027-01-07 | [2027년 글로벌스타트업페스티벌(컴업) 주관기관 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179999) | 중소벤처기업부 | K-Startup 사업공고 |
| 2027-01-07 | [SK이노컨소시엄 중소기업 탄소감축 상생협력(탄생) 지원과제 참여 중소기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180021) | 대·중소기업·농어업협력재단 사무총장 | K-Startup 사업공고 |
| 2027-01-07 | [[우리금융그룹] 2027년 「디노랩 경남/부산센터 통합 엑셀러레이팅」민간전문운영사(액셀러레이터) 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180037) | 우리금융지주 | K-Startup 사업공고 |
| 2027-01-09 | [[글로벌네트워킹] UKF New Year Networking 2027 참여 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180035) | 주식회사 유나이티드코리안파운더스 | K-Startup 사업공고 |
| 2027-01-10 | [제6회 전국 장애-비장애 대학(원)생 창업경진대회](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179992) | 한경국립대학교 | K-Startup 사업공고 |
| 2027-01-12 | [’26년 하반기 소규모 중소기업 혁신 도약(Jump-Up) 지원 사업](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179901) | 포항공과대학교 | K-Startup 사업공고 |
| 2027-01-12 | ['26년 하반기 중소기업 장기 정보화 전략 수립 컨설팅 지원 사업](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179890) | 포항공과대학교 | K-Startup 사업공고 |
| 2027-01-12 | [2027년 ICT 학점연계 프로젝트 인턴십 참여 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180011) | 과학기술정보통신부 | K-Startup 사업공고 |
| 2027-01-13 | [광주청년창업지원센터 입주스타트업(21기) 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180025) | (재)광주테크노파크 | K-Startup 사업공고 |
| 2027-01-13 | [2027년 제조 창업 활성화 지원사업 주관기관 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180018) | 중소벤처기업부 | K-Startup 사업공고 |
| 2027-01-13 | [[서귀포시 스타트업베이] 2027년 서귀포시 STARTUPBAY 입주기업 9기 추가 모집(~1/13)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180029) | 서귀포시 스타트업베이 센터장 | K-Startup 사업공고 |
| 2027-01-13 | [2026년 강원연구개발특구육성(R&D)사업」강원 특구 배치 프로그램 2기](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180028) | 재단법인 강원창조경제혁신센터 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-31 | [김나영 디지털뉴트리션 대표, 개인 맞춤형 AI 사운드로 건강관리 문턱 낮춘다’](https://www.venturesquare.net/1141427/) | 벤처스퀘어 |
| 2026-12-31 | [[2027 신년기획] 증명의 10년을 넘어 성장의 시대로…6개 경제·산업단체 신년사에 담긴 대한민국 혁신의 과제](https://www.venturesquare.net/1141307/) | 벤처스퀘어 |
| 2027-01-01 | [[김지현의 Scale-Up Note] 이겨놓고 싸워라…손자병법이 2027년에 건네는 한 줄](https://www.venturesquare.net/1141358/) | 벤처스퀘어 |
| 2026-12-30 | [팀스파르타, 일본 기업 AI 교육 수주액 8.6배로…내년 제조·SI 대기업 AX 시장 정조준](https://www.venturesquare.net/1141136/) | 벤처스퀘어 |
| 2026-12-30 | [부스트랩, 비건이펙트서 ‘베라펙트’로 리브랜딩…고효능 스킨케어 시장 공략](https://www.venturesquare.net/1141146/) | 벤처스퀘어 |
| 2026-12-30 | [땡스카본, AI·위성 기술로 캄보디아 벼농사 메탄 줄인다…10년간 온실가스 129만 톤 감축 목표](https://www.venturesquare.net/1141149/) | 벤처스퀘어 |
| 2026-12-30 | [백신 연구 기술을 화장품에…백스다임, 피부과학 브랜드 ‘더마다임’ 론칭](https://www.venturesquare.net/1141161/) | 벤처스퀘어 |
| 2026-12-30 | [초음파로 시술 후에도 조절하는 봉합사…튜너블바이오시스템즈, 프리시드 투자 유치](https://www.venturesquare.net/1141169/) | 벤처스퀘어 |
| 2026-12-30 | [간판·책 속 글꼴, 사진 한 장으로 찾는다…산돌, AI 폰트 검색 앱 출시](https://www.venturesquare.net/1141177/) | 벤처스퀘어 |
| 2026-12-30 | [바이셀스탠다드, 60만 개 자산 데이터에 AI 접목…CES 2027서 자산 토큰화 기술 공개](https://www.venturesquare.net/1141176/) | 벤처스퀘어 |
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
