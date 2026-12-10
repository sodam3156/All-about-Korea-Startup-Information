# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-11 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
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
| 2026-12-11 | [2027년 DDM 청년창업센터 유니콘 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179916) | DDM 청년창업센터 유니콘 | K-Startup 사업공고 |
| 2026-12-11 | [2026년 국토교통 창업지원센터 입주기업 추가 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179943) | 국토교통과학기술진흥원 | K-Startup 사업공고 |
| 2026-12-13 | [2027년 「송파ICT청년창업지원센터」 입주 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179824) | 송파ICT청년창업지원센터장 | K-Startup 사업공고 |
| 2026-12-13 | [2026년 제2차 공간정보 창업지원센터 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179905) | 한국국토정보공사 | K-Startup 사업공고 |
| 2026-12-13 | [[서울소셜벤처허브] 2027년 서울소셜벤처허브 1차 신규 입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179850) | 서울소셜벤처허브 | K-Startup 사업공고 |
| 2026-12-13 | [[강남넥스트허브] 2026 강남 넥스트허브 9회차 신규입주기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179926) | 서울특별시 강남구청 | K-Startup 사업공고 |
| 2026-12-13 | [경기창업혁신공간 서부권 「스담스담」(오픈 네트워킹) 5회차](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179950) | 경기도경제과학진흥 | K-Startup 사업공고 |
| 2026-12-13 | [[유디임팩트] 2026 언더우먼 임팩트 커뮤니티 6기 Global 트랙 참여기업 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179948) | 유디임팩트 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-10 | [메타, 인스타그램 속 관심사를 실제 행동으로…개인 AI 에이전트 ‘뮤즈’ 한국 상륙](https://www.venturesquare.net/1135673/) | 벤처스퀘어 |
| 2026-12-10 | [씨엔티테크, 뮤지컬 한 편을 수출 가능한 기술 자산으로…벤처스튜디오 1호 ‘닥터 두리틀’](https://www.venturesquare.net/1135681/) | 벤처스퀘어 |
| 2026-12-10 | [아이디어스, 화폐 부산물에 수공예의 가치 더하다…한국조폐공사와 업사이클링 작품 13종 공개](https://www.venturesquare.net/1135689/) | 벤처스퀘어 |
| 2026-12-10 | [메가존클라우드, AWS 파트너 어워드 3관왕…3년 연속 APJ 최고 컨설팅 파트너 선정](https://www.venturesquare.net/1135692/) | 벤처스퀘어 |
| 2026-12-10 | [더네이쳐홀딩스, 현금배당 대신 20억원 자사주 매입…수익성 회복과 주주환원 병행](https://www.venturesquare.net/1135695/) | 벤처스퀘어 |
| 2026-12-10 | [오후두시랩, 탄소중립 기술만큼 일터의 지속가능성도…여가·가족친화기업 동시 재인증](https://www.venturesquare.net/1135706/) | 벤처스퀘어 |
| 2026-12-10 | [창업진흥원, 베트남 테크페스트에 K-스타트업 10개사 이끈다…동남아 사업 파트너 발굴](https://www.venturesquare.net/1135712/) | 벤처스퀘어 |
| 2026-12-10 | [스케일아시아벤처스, 4500만달러 AI 펀드 결성…실리콘밸리와 한·일 산업 자본 잇는다](https://www.venturesquare.net/1135723/) | 벤처스퀘어 |
| 2026-12-10 | [아스테로모프·구글 딥마인드·MS, 질병의 단서를 찾는 AI…치료 가설부터 유전 변이 예측까지](https://www.venturesquare.net/1135730/) | 벤처스퀘어 |
| 2026-12-10 | [뷰웍스, 엑스레이 디텍터 회로에서 AI 화질 개선 해법 찾다…‘노이즈엑스 AI’ 고도화](https://www.venturesquare.net/1135732/) | 벤처스퀘어 |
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
