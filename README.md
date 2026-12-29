# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-29 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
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
| 2026-12-31 | [2026 명지전문대학 MJC 창업보육(Ⅰ)센터 신규 입주기업 상시모집 안내](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=178835) | 명지전문대학 | K-Startup 사업공고 |
| 2026-12-31 | [2026년 중동상황 대응 「수출위기 극복 물류지원금」 지원사업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179018) | 서울경제진흥원 | K-Startup 사업공고 |
| 2026-12-31 | [2026 하반기 스타트업·소상공인 언론홍보 무료 기사 배포 지원사업](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=178990) | (주)한국법률데이터 | K-Startup 사업공고 |
| 2026-12-31 | [2026년 WEROUND 공유형 공간 신규 입주기업 상시 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179115) | 서강대학교 판교캠퍼스사업단 | K-Startup 사업공고 |
| 2026-12-31 | [[와이앤아처] 대기업·공공기관 판로 연계 「BAN」 발표기업 상시 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179258) | 와이앤아처 주식회사 | K-Startup 사업공고 |
| 2026-12-31 | [글로벌 행사 운영 지원을 위한「아네스노트」컨퍼런스·강의 통역 이용권 지원(11월)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179618) | 주식회사 팀제로코드 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-29 | [중고차 고르는 기준, 가격에서 유지비·사후관리까지…리본카, 올해 시장 키워드 ‘LIFE’ 선정](https://www.venturesquare.net/1140611/) | 벤처스퀘어 |
| 2026-12-29 | [리멤버 자회사 이안손앤컴퍼니, ‘가족친화인증’ 획득…출산·육아 지원 강화](https://www.venturesquare.net/1140610/) | 벤처스퀘어 |
| 2026-12-29 | [액티메디, 운동 자세 분석부터 근력 강화 보조까지…CES 2027서 디지털 헬스케어 기술 공개](https://www.venturesquare.net/1140615/) | 벤처스퀘어 |
| 2026-12-29 | [얼굴인증으로 탑승동 이동까지…시선AI, 인천공항 스마트패스 12억 원 규모 추가 수주](https://www.venturesquare.net/1140623/) | 벤처스퀘어 |
| 2026-12-29 | [사람의 손기술부터 업무 노하우까지 AI 데이터로…네이버 D2SF, 스타트업 2곳 투자](https://www.venturesquare.net/1140629/) | 벤처스퀘어 |
| 2026-12-29 | [나우로보틱스, 인천시장 표창…국산 AI 반도체 기반 산업용 휴머노이드 개발 속도](https://www.venturesquare.net/1140642/) | 벤처스퀘어 |
| 2026-12-29 | [하이퍼엑셀, 삼성 4나노 AI 반도체 양산 착수…태국 물류센터서 첫 해외 실증](https://www.venturesquare.net/1140648/) | 벤처스퀘어 |
| 2026-12-29 | [와디즈, AI 도입으로 펀딩 프로젝트 공개 시간 79% 단축…서포터 지지서명 100만 건 돌파](https://www.venturesquare.net/1140655/) | 벤처스퀘어 |
| 2026-12-29 | [AI는 혼자 쓰고 협업은 어려워…크라우드아카데미, 직장인 70% AI 협업 역량 2.5점 이하](https://www.venturesquare.net/1140661/) | 벤처스퀘어 |
| 2026-12-29 | [현대차 울산 EV 공장 이어 일본 완성차 시장 진출…클레로보틱스, 3년 새 매출 4배 전망](https://www.venturesquare.net/1140665/) | 벤처스퀘어 |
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
