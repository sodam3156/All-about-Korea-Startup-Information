# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-06 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-06 | [경기창업혁신공간(동부권역_하남) 2026년 11월 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179758) | 경기도경제과학진흥원 | K-Startup 사업공고 |
| 2026-12-06 | [[우리금융그룹] 디노랩 서울8기/경남4기/부산3기 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179796) | 우리금융지주 | K-Startup 사업공고 |
| 2026-12-06 | [2026년 12월 KICXUP 서울 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179852) | 한국산업단지공단,씨엔티테크 | K-Startup 사업공고 |
| 2026-12-06 | [[강동구 청년해냄센터] 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179851) | 강동구 청년해냄센터 | K-Startup 사업공고 |
| 2026-12-06 | [2026년 한국외대 창업보육센터 입주기업 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179919) | 한국외국어대학교 연구산학협력단 | K-Startup 사업공고 |
| 2026-12-06 | [상지대학교 창업보육센터 12월 스타트업 역량강화 창업교육 참가자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179928) | 상지대학교 창업보육센터 | K-Startup 사업공고 |
| 2026-12-07 | [2026 서강리더스포럼 「세상을 바꾸는 질문」](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179207) | 서강대학교 창업지원단 | K-Startup 사업공고 |
| 2026-12-07 | [예비창업가 및 기업 담당자를 위한 기술금융과 기술가치평가 입문과정](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179365) | 삼일피더블유씨아카데미 | K-Startup 사업공고 |
| 2026-12-07 | [Startup OI Osaka #Beauty & Wellness Tech](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179833) | 재단법인 은행권청년창업재단 | K-Startup 사업공고 |
| 2026-12-07 | [2027 서귀포시 STARTUPBAY 입주기업 9기 모집(~12/07)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179826) | 서귀포시 스타트업베이 | K-Startup 사업공고 |
| 2026-12-07 | [스타트업 찾아가는 법률상담회 in ComeUp 2026 참여기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179914) | 창업진흥원 원스톱지원 | K-Startup 사업공고 |
| 2026-12-07 | [여주(인천)휴게소 청년창업매장 입점자 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179909) | 한국도로공사 | K-Startup 사업공고 |
| 2026-12-07 | [dcamp startup OI #지역실증 현장 청중 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179898) | 재단법인 은행권청년창업재단 | K-Startup 사업공고 |
| 2026-12-07 | [『춘천시 1인 창조기업 지원센터 입주기업 모집 』공고 (11월)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179897) | 춘천시1인창조기업지원센터 | K-Startup 사업공고 |
| 2026-12-08 | [2026년 5차 국립공주대학교 창업보육센터 입주기업 모집 2차 연장공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179819) | 국립공주대학교 산학협력 | K-Startup 사업공고 |
| 2026-12-08 | [2026년 하반기 양주시 스타트업 성장 지원센터 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179906) | 광운대학교 산학협력단 | K-Startup 사업공고 |
| 2026-12-08 | [[행사] 취·창업 통합 네트워킹 행사 「2026 나루 Chat」](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179924) | 마포청년창업취업지원센터 나루 | K-Startup 사업공고 |
| 2026-12-08 | [1인기업 & 예비·초기창업자 환영! 강동50+센터 공유사무실 입주자 모집(~26.12.8.(화))](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179936) | 강동50플러스센터 | K-Startup 사업공고 |
| 2026-12-09 | [<2026년 제조공정 마스터 클래스> 프로그램 참여자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179806) | 충북Pro메이커센터 | K-Startup 사업공고 |
| 2026-12-09 | [2026년 달구벌여성창업보육센터 6차 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179884) | 달구벌여성인력개발센터 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-05 | [업무처리시간 30% 줄이고 맞춤 안내 도달률 50%로…창업진흥원의 AX는 무엇을 바꿀까](https://www.venturesquare.net/1134333/) | 벤처스퀘어 |
| 2026-12-06 | [K-콘텐츠는 뜨고 방송사는 흔들리고…2026년 미디어산업을 관통한 10대 키워드](https://www.venturesquare.net/1134320/) | 벤처스퀘어 |
| 2026-12-06 | [수출 1조 달러 시대를 넘어 1조4000억 달러로…2027년 한국 수출의 성장 동력과 과제](https://www.venturesquare.net/1134340/) | 벤처스퀘어 |
| 2026-12-04 | [홈페이지 원본 코드 건드리지 않고 검색 최적화…전승엽 소요유 대표, 기업의 디지털 운영 부담을 줄이다](https://www.venturesquare.net/1124020/) | 벤처스퀘어 |
| 2026-12-04 | [지니더바틀 조윤수 대표, K-키즈 뷰티 20개국 수출 성과…성평등가족부 장관 표창](https://www.venturesquare.net/1134203/) | 벤처스퀘어 |
| 2026-12-04 | [노타, 아마존 초거대 AI 모델 ‘에르고’ 경량화…B200 GPU 8장서 4장으로](https://www.venturesquare.net/1134216/) | 벤처스퀘어 |
| 2026-12-04 | [무빈, 사람의 움직임을 휴머노이드 학습 데이터로…로보티즈와 데이터셋 공동 구축](https://www.venturesquare.net/1134215/) | 벤처스퀘어 |
| 2026-12-04 | [부산연합기술지주, 지역 초기투자·창업 육성 공로 인정…중기부 장관 표창 수상](https://www.venturesquare.net/1134219/) | 벤처스퀘어 |
| 2026-12-04 | [더파운더즈, 2년 만에 수출의 탑 6배 성장…아누아 이어 프롬랩스 육성](https://www.venturesquare.net/1134239/) | 벤처스퀘어 |
| 2026-12-04 | [올이즈웰, 버스 노선번호를 호텔 예약 가격으로…대한민국광고대상 3년 연속 수상](https://www.venturesquare.net/1134241/) | 벤처스퀘어 |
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
