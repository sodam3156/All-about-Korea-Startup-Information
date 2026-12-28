# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-28 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-28 | [2027년 글로벌 액셀러레이팅(GMEP) 지원사업 주관기관 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179887) | 중소벤처기업부 장관 | K-Startup 사업공고 |
| 2026-12-28 | [2027년 1월 KICXUP 서울 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179977) | 한국산업단지공단,씨엔티테크 | K-Startup 사업공고 |
| 2026-12-28 | [중앙대학교 지역연계 창업역량 강화 프로그램 참가팀 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180002) | 주식회사 킹고스프링 | K-Startup 사업공고 |
| 2026-12-28 | [[글로벌진출] 82 On Stage: The Road to 82 Startup Week 2027 참가기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179995) | 주식회사 유나이티드코리안파운더스 | K-Startup 사업공고 |
| 2026-12-28 | [2027. 야탑유스센터 청년성장지원『이룸』카페 초기창업팀 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179991) | 야탑유스센터 | K-Startup 사업공고 |
| 2026-12-28 | [[소담스퀘어 당산] 트렌드 코리아 2027 공동 저자 초청 소상공인 무료 온라인 특강](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180024) | (주)오픈놀 | K-Startup 사업공고 |
| 2026-12-29 | [「2027년 초격차 스타트업 프로젝트」민간검증 트랙 대ㆍ중견기업 추천공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180000) | 창업진흥원장 | K-Startup 사업공고 |
| 2026-12-29 | [CES 2027 실전 웨비나 | 부스 미팅을 다음 미팅으로](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179994) | The Bridge Circle (TBC) | K-Startup 사업공고 |
| 2026-12-29 | [동국대학교 창업보육센터(서울) 신규 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179910) | 동국대학교 창업보육센터 | K-Startup 사업공고 |
| 2026-12-30 | [[KEA] 2026년도 IoT가전 개발지원 및 데이터 분석 수요기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179984) | 한국전자정보통신산업진흥회 | K-Startup 사업공고 |
| 2026-12-30 | [동작구 청석창업지원센터 공유오피스 입주기업(창업자 및 예비창업자) 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179997) | 동작구청 | K-Startup 사업공고 |
| 2026-12-30 | [「제1회 한-요르단 기술융합포럼(UJTCF 2027)」한국 스타트업 참가 공모](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180027) | 한국생산성본부 | K-Startup 사업공고 |
| 2026-12-31 | [창업-BuS in 세종, 수요투자 라운드 참여기업 모집](https://ccei.creativekorea.or.kr/sejong/service/program_view.do?no=10434&sMenuType=00040001&cntry_nm=sejong) | 세종창조경제혁신센터 지원프로그램 | 세종창조경제혁신센터 지원프로그램 |
| 2026-12-31 | [대국민 창업 오디션「모두의 창업」](https://ccei.creativekorea.or.kr/sejong/service/program_view.do?no=10358&sMenuType=00040001&cntry_nm=sejong) | 세종창조경제혁신센터 지원프로그램 | 세종창조경제혁신센터 지원프로그램 |
| 2026-12-31 | [세종 스타트업 원스톱 지원센터] 2025년 12월 창업 상담 예약 신청 안내](https://ccei.creativekorea.or.kr/sejong/service/program_view.do?no=10228&sMenuType=00040001&cntry_nm=sejong) | 세종창조경제혁신센터 지원프로그램 | 세종창조경제혁신센터 지원프로그램 |
| 2026-12-31 | [[2026-003호] 2026년도 세종테크노파크 본관동 입주기업 상시모집 공고](https://sjtp.or.kr/bbs/board.php?bo_table=business01&wr_id=1928) | 세종테크노파크 | 세종테크노파크 사업공고 |
| 2026-12-31 | [2026년 세종RISE센터 분야별 전문가 모집 공고](https://sjtp.or.kr/bbs/board.php?bo_table=business01&wr_id=1936) | (재)세종테크노파크 세종RISE센터 | 세종테크노파크 사업공고 |
| 2026-12-31 | [[2026-020호] 2026년 기술닥터제 지원사업 참여기업 모집공고](https://sjtp.or.kr/bbs/board.php?bo_table=business01&wr_id=1942) | (재)세종테크노파크 | 세종테크노파크 사업공고 |
| 2026-12-31 | [[2026-049호] 세종테크밸리 첨단기업 유치 임차료 지원사업 참여기업(임차기업) 모집 수정 공고](https://sjtp.or.kr/bbs/board.php?bo_table=business01&wr_id=1974) | 세종특별자치시 | 세종테크노파크 사업공고 |
| 2026-12-31 | [한동 알럼나이 파운더스 - 한동대 출신 창업가를 찾습니다!](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=178850) | 포항연합기술지주  | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-27 | [AI 에이전트에 어떤 업무를 맡길까…에이블런, 기업 HRD 담당자 대상 실습 교육](https://www.venturesquare.net/1140288/) | 벤처스퀘어 |
| 2026-12-27 | [“예측 모델, 이제 하나면 된다” 넘즈에이아이, 숫자 AI ‘TFM’으로 승부](https://www.venturesquare.net/1140209/) | 벤처스퀘어 |
| 2026-12-28 | [코스모로보틱스, 영유아 보행 재활로봇 ‘밤비니 키즈’ 국내 장애인복지관 첫 공급](https://www.venturesquare.net/1140289/) | 벤처스퀘어 |
| 2026-12-28 | [얼굴 영상과 손의 생체신호로 건강정보 분석…카르나AI, CES 2027서 ‘헬스뷰어’ 공개](https://www.venturesquare.net/1140318/) | 벤처스퀘어 |
| 2026-12-28 | [메멘토AI, ‘클릭AI’로 사명 변경…스마트폰 직접 조작하는 AI 에이전트 사업 강화](https://www.venturesquare.net/1140326/) | 벤처스퀘어 |
| 2026-12-28 | [드론 핵심 부품 국산화 나선 본에이아이, 국내 7개사와 인도태평양 공급망 구축 추진](https://www.venturesquare.net/1140328/) | 벤처스퀘어 |
| 2026-12-28 | [조준희 KOSA 회장, 한국공학한림원 정회원 선정…AI 산업 육성과 민관 협력 주도](https://www.venturesquare.net/1140339/) | 벤처스퀘어 |
| 2026-12-28 | [비행기에서도 전자책·웹툰 즐긴다…kt 밀리의서재, 진에어와 손잡고 구독 시장 확대](https://www.venturesquare.net/1140347/) | 벤처스퀘어 |
| 2026-12-28 | [더파운더즈, 결식우려아동에 아누아 화장품 13만여 개 기부…연간 29억원 규모](https://www.venturesquare.net/1140350/) | 벤처스퀘어 |
| 2026-12-28 | [살아보니 원룸은 ‘주차’, 아파트는 ‘층간소음’…집품 실거주 후기 조회수 2.5배 증가](https://www.venturesquare.net/1140361/) | 벤처스퀘어 |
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
