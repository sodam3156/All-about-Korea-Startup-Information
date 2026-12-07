# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-08 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-08 | [2026년 5차 국립공주대학교 창업보육센터 입주기업 모집 2차 연장공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179819) | 국립공주대학교 산학협력 | K-Startup 사업공고 |
| 2026-12-08 | [2026년 하반기 양주시 스타트업 성장 지원센터 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179906) | 광운대학교 산학협력단 | K-Startup 사업공고 |
| 2026-12-08 | [[행사] 취·창업 통합 네트워킹 행사 「2026 나루 Chat」](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179924) | 마포청년창업취업지원센터 나루 | K-Startup 사업공고 |
| 2026-12-08 | [1인기업 & 예비·초기창업자 환영! 강동50+센터 공유사무실 입주자 모집(~26.12.8.(화))](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179936) | 강동50플러스센터 | K-Startup 사업공고 |
| 2026-12-09 | [<2026년 제조공정 마스터 클래스> 프로그램 참여자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179806) | 충북Pro메이커센터 | K-Startup 사업공고 |
| 2026-12-09 | [2026년 달구벌여성창업보육센터 6차 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179884) | 달구벌여성인력개발센터 | K-Startup 사업공고 |
| 2026-12-09 | [2026 가죽·패션 소상공인 네트워킹데이 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179881) | 서울시 강동가죽제조지원센터 | K-Startup 사업공고 |
| 2026-12-09 | [대구콘텐츠기업지원센터 2026년 4차 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179915) | (재)대구디지털혁신진흥원 | K-Startup 사업공고 |
| 2026-12-09 | [서울디자인런2026 - 2027 트렌드 노트: 웰니스 라이프스타일에서 찾는 디자인 창업의 힌트](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179957) | (주)오픈놀 | K-Startup 사업공고 |
| 2026-12-09 | [[창업 교육] 국내 기업의 해외 진출 및 B2B 영업 전략 (링크드인+AI 활용 노하우)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179956) | 광진경제허브센터 | K-Startup 사업공고 |
| 2026-12-09 | [한국 스타트업을 위한 2027년 일본 진출 전략과 방향](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179946) | 01Booster Inc. | K-Startup 사업공고 |
| 2026-12-10 | [2027년 상반기 「IBK창공(創工) 서울대캠프」 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179814) | IBK기업은행 IBK창공(創工) 서울대캠프 | K-Startup 사업공고 |
| 2026-12-10 | [2027년 상반기「IBK창공(創工) UNIST캠프」모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179834) | IBK기업은행 | K-Startup 사업공고 |
| 2026-12-10 | [「2027년 농촌창업 경진대회」 참가자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179829) | 농림축산식품부장관 | K-Startup 사업공고 |
| 2026-12-10 | [2026 DDM Startup Home Coming (우리의 성장이 만드는 변화)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179827) | DDM 청년창업센터 유니콘  | K-Startup 사업공고 |
| 2026-12-10 | [「유니콘 랩(U-Lab) 대구」2026년 3차 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179903) | 대구창조경제혁신센터 | K-Startup 사업공고 |
| 2026-12-10 | [[알파브라더스] 「2026 충청 스타트업 벤처포럼」 3회차-파트너링 참가 기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179889) | 알파브라더스 | K-Startup 사업공고 |
| 2026-12-10 | [2026년 여성창업 멘토링 및 컨설팅 참여자 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179913) | 달구벌여성인력개발센터 | K-Startup 사업공고 |
| 2026-12-10 | [모두의 창업 프로젝트 IR 고도화 패키지 재도전자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179929) | 동국대학교 산학협력단 BMC창업보육센터 | K-Startup 사업공고 |
| 2026-12-11 | [2026 SVC Seoul Membership(Global) Recruitment Announcement](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=178803) | President of KISED | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-07 | [[AI 시대 리더의 대화법] “버티기 힘듭니다”는 하소연이 아니었다…2030 팀원이 떠나기 전에 하는 말](https://www.venturesquare.net/1134672/) | 벤처스퀘어 |
| 2026-12-07 | [윤회(CARE ID), 한국·아시아 DPP 협력체 출범…EU 수출기업의 공급망 데이터 대응 기반 구축](https://www.venturesquare.net/1134680/) | 벤처스퀘어 |
| 2026-12-07 | [스미스, 파리 ‘이설’ 팝업에 샤이니 태민 IP 결합…팬덤에서 브랜드 경험으로](https://www.venturesquare.net/1134684/) | 벤처스퀘어 |
| 2026-12-07 | [머니스테이션, 싱가포르 금융시장서 AI 투자분석 사업 확대…글로벌 기업 3곳과 PoC 진행](https://www.venturesquare.net/1134692/) | 벤처스퀘어 |
| 2026-12-07 | [아마존, AI 추론 전용 칩 ‘트레이니움3SR’ 공개…자체 반도체 사업 연간 매출 환산액 250억 달러 돌파](https://www.venturesquare.net/1134691/) | 벤처스퀘어 |
| 2026-12-07 | [마크로젠, 송도글로벌지놈센터 데이터 생산량 50% 증가…AI·로봇 기반 유전체 분석 체계 구축](https://www.venturesquare.net/1134717/) | 벤처스퀘어 |
| 2026-12-07 | [이모션웨이브, 브라질 미디어그룹과 전략적 협력…AI 인프라 사업 남미로 확장](https://www.venturesquare.net/1134720/) | 벤처스퀘어 |
| 2026-12-07 | [테솔로, 독자 개발 로봇 손으로 세계 시장 진출…20여 개국 수출·‘200만불 수출의 탑’ 수상](https://www.venturesquare.net/1134726/) | 벤처스퀘어 |
| 2026-12-07 | [로레알코리아, 손 떨림에도 스스로 메이크업을…포용적 뷰티테크 ‘합타’ 국내 첫 공개](https://www.venturesquare.net/1134738/) | 벤처스퀘어 |
| 2026-12-07 | [㈜두산 DDI, 생성형 AI 도입부터 클라우드 운영까지…AWS MSP 인증 획득](https://www.venturesquare.net/1134741/) | 벤처스퀘어 |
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
