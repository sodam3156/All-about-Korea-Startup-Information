# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-19 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
| 2026-12-20 | [[코칭데이] 현직 엔지니어가 직접 검토하는 하드웨어 설계·금형·양산 1:1 무료 상담](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179934) | 인탑스 주식회사  | K-Startup 사업공고 |
| 2026-12-20 | [2026 년 법인 이익잉여금·가지급금 정리 무료 사전검진 지원사업](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179968) | (사)한국중소기업발전협회 | K-Startup 사업공고 |
| 2026-12-20 | [한국항공대학교 창업보육센터 신규 입주기업 모집 공고(12월 20일까지)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179983) | 한국항공대학교 창업보육센터 | K-Startup 사업공고 |
| 2026-12-21 | [ICT 규제샌드박스 AI 기반 규제확인 서비스](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179267) | 정보통신산업진흥원 | K-Startup 사업공고 |
| 2026-12-21 | [인천스타트업파크 부스트 스타트업 MWC 2027 참가기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179939) | (재)인천테크노파크 | K-Startup 사업공고 |
| 2026-12-21 | [[숭실대학교 캠퍼스타운] 프로그래밍 머슬캠프: 인공지능과 데이터 활용과정 참여자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179971) | 숭실대학교 캠퍼스타운사업단 | K-Startup 사업공고 |
| 2026-12-21 | [2026 서울그린바이오허브(구.서울먹거리창업센터) 19차 입주기업 신규 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179965) | 서울그린바이오허브 센터장 | K-Startup 사업공고 |
| 2026-12-21 | [2026년 서울창업허브 창동 성과공유회](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179988) | 서울창업허브 창동 | K-Startup 사업공고 |
| 2026-12-21 | [투자·금융·경제 분야 전문가와 함께하는 서리풀 창업 모자이크 토크콘서트](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179987) | 서초창업스테이션 | K-Startup 사업공고 |
| 2026-12-22 | [2027년 한국장학재단 창업기숙사 입주생 모집 안내](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179908) | 한국장학재단 | K-Startup 사업공고 |
| 2026-12-22 | [2027년도 종로청년창업센터 입주기업 모집 안내](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180008) | 성균관대학교 창업지원단 | K-Startup 사업공고 |
| 2026-12-23 | [창업 초보를 위한 창업 A-Z 교육](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179912) | 하우그로우 원격평생교육원 | K-Startup 사업공고 |
| 2026-12-23 | [2027년 창업중심대학 신규 주관기관 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179941) | 중소벤처기업부 | K-Startup 사업공고 |
| 2026-12-23 | [2027년도 초격차 스타트업 프로젝트 기술 사업화 주관기관 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179953) | 중소벤처기업부 장관 | K-Startup 사업공고 |
| 2026-12-23 | [2026 실험실 창업기업 투자유치 역량 고도화 데모데이 투자자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=180005) | 주식회사 내비온파트너스 | K-Startup 사업공고 |
| 2026-12-23 | [실패하지 않는 사업계획서 작성 전략 : PSST 구조 완전 정복(제12차 DDM 벤처스타트업 아카데미)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179993) | DDM 청년창업센터 유니콘  | K-Startup 사업공고 |
| 2026-12-24 | [2027 첨단산업 스케일업 참여 희망기업 수요조사](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179947) | 의정부시 | K-Startup 사업공고 |
| 2026-12-27 | [2026 예비창업패키지 INU 창업준비 아카데미(2기) 교육생 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179935) | 국립대학법인 인천대학교 | K-Startup 사업공고 |
| 2026-12-28 | [2027년 글로벌 액셀러레이팅(GMEP) 지원사업 주관기관 모집 공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179887) | 중소벤처기업부 장관 | K-Startup 사업공고 |
| 2026-12-28 | [2027년 1월 KICXUP 서울 입주기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179977) | 한국산업단지공단,씨엔티테크 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-18 | [인크로스, 커머스 밖에서 찾은 광고 시장…크리테오 신규 비즈니스 매출 125% 증가](https://www.venturesquare.net/1138534/) | 벤처스퀘어 |
| 2026-12-18 | [딥엑스, CES 2027서 피지컬 AI의 상용화 해법 찾는다…AWS·에릭슨·가와사키·리퀴드 AI 한자리에](https://www.venturesquare.net/1138562/) | 벤처스퀘어 |
| 2026-12-18 | [임팩터스, 교사의 평가 부담을 AI로 덜다…KERIS 에듀테크 실증 공모전 우수상](https://www.venturesquare.net/1138561/) | 벤처스퀘어 |
| 2026-12-18 | [벤처기업협회, 벤처천억기업 콜로세움 등 혁신기업 4개사 합류…임원사 92개사로](https://www.venturesquare.net/1138574/) | 벤처스퀘어 |
| 2026-12-18 | [트레드링스, 선박 지연 예측이 물류 비용 바꾼다…AI-ETA 적용 시 운영비 평균 15.5% 절감](https://www.venturesquare.net/1138577/) | 벤처스퀘어 |
| 2026-12-18 | [제주창조경제혁신센터, 500억원 지역성장펀드 조성 기반에 스타트업 투자 연결…인베스터데이 개최](https://www.venturesquare.net/1138588/) | 벤처스퀘어 |
| 2026-12-18 | [맛집의 레시피가 집으로, 온라인의 취향이 오프라인으로…‘컬리푸드페스타 2026’](https://www.venturesquare.net/1138612/) | 벤처스퀘어 |
| 2026-12-18 | [디지털상공인연합, ‘라이프스타일 스타트업 컨퍼런스’ 개최…글로벌·AI 성장 해법 공유](https://www.venturesquare.net/1138624/) | 벤처스퀘어 |
| 2026-12-19 | [[리포트+] 정부가 단 하나의 제도만 바꿀 수 있다면?…스타트업 경영진과 재직자 500명에게 물었다](https://www.venturesquare.net/1138631/) | 벤처스퀘어 |
| 2026-12-19 | [스페이스뱅크, 카메라 없이 생체신호 감지…장애인 직업훈련시설에 AI 안전관제 구축](https://www.venturesquare.net/1138641/) | 벤처스퀘어 |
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
