# All-about-Korea-Startup-Information

세종 청년창업 기관 공지 · 정부 지원사업 공고 · 스타트업 뉴스를 **매일 14:00 KST에 자동 수집**하는 저장소.
GitHub Actions가 수집→중복제거→상세저장→아래 대시보드 갱신→텔레그램 브리핑까지 수행한다 (git-scraping — 서버·DB·API 비용 없음).

**완전 규칙 기반**: 소스마다 공식 API/RSS 또는 정규식 파서를 쓴다(LLM 미사용, 고정비 $0). 대신 사이트가 개편되면 파서가 조용히 0건을 낼 수 있어, 같은 소스가 **연속 2회 이상 0건**이면 `data/source_health.json`에 기록하고 다이제스트에 "⚠️ 소스 점검 필요"로 경고한다 — 이게 규칙 기반의 유일한 약점(개편에 안 깨지는 AI 추출 대비)을 메우는 피드백 루프다.

<!-- AUTO:START -->

_자동 갱신: 2026-12-17 (KST)_

## 마감 임박 지원사업

| 마감 | 공고 | 기관 | 출처 |
|---|---|---|---|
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
| 2026-12-20 | [2026 년 법인 이익잉여금·가지급금 정리 무료 사전검진 지원사업](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179968) | (사)한국중소기업발전협회 | K-Startup 사업공고 |
| 2026-12-20 | [한국항공대학교 창업보육센터 신규 입주기업 모집 공고(12월 20일까지)](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179983) | 한국항공대학교 창업보육센터 | K-Startup 사업공고 |
| 2026-12-21 | [ICT 규제샌드박스 AI 기반 규제확인 서비스](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179267) | 정보통신산업진흥원 | K-Startup 사업공고 |
| 2026-12-21 | [인천스타트업파크 부스트 스타트업 MWC 2027 참가기업 모집공고](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179939) | (재)인천테크노파크 | K-Startup 사업공고 |
| 2026-12-21 | [[숭실대학교 캠퍼스타운] 프로그래밍 머슬캠프: 인공지능과 데이터 활용과정 참여자 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179971) | 숭실대학교 캠퍼스타운사업단 | K-Startup 사업공고 |
| 2026-12-21 | [2026 서울그린바이오허브(구.서울먹거리창업센터) 19차 입주기업 신규 모집](https://www.k-startup.go.kr/web/contents/bizpbanc-ongoing.do?schM=view&pbancSn=179965) | 서울그린바이오허브 센터장 | K-Startup 사업공고 |

## 스타트업 뉴스

| 날짜 | 제목 | 출처 |
|---|---|---|
| 2026-12-16 | [KAIA, 투자자가 책으로 풀어낸 창업의 조건…COMEUP 2026 액셀러레이터 북토크 열었다](https://www.venturesquare.net/1137764/) | 벤처스퀘어 |
| 2026-12-16 | [디에스엠퍼메니쉬, 지속가능한 영양의 조건을 다시 설계하다…저탄소 원료부터 섭취 경험까지](https://www.venturesquare.net/1137765/) | 벤처스퀘어 |
| 2026-12-16 | [IBK창공, CES 2027에 스타트업 12개사 출격…최고혁신상 포함 4개사 혁신상 수상](https://www.venturesquare.net/1137770/) | 벤처스퀘어 |
| 2026-12-16 | [가민, 한국 사용자 야외 러닝 세계 1위…운동량에 못 미치는 수면·회복 지표](https://www.venturesquare.net/1137786/) | 벤처스퀘어 |
| 2026-12-16 | [알바천국, 겨울방학에도 일자리 두 개 찾는 학생들…29.8% ‘N잡’ 계획 있다](https://www.venturesquare.net/1137776/) | 벤처스퀘어 |
| 2026-12-16 | [더브이씨, 초기 스타트업 투자 회복의 이면…AI·로봇에 자금 몰리고 비딥테크·비수도권 소외](https://www.venturesquare.net/1137795/) | 벤처스퀘어 |
| 2026-12-16 | [위플로, 피지컬 AI의 ‘감각과 신경계’를 제조 현장으로…김의정 대표 국회의원 표창](https://www.venturesquare.net/1137807/) | 벤처스퀘어 |
| 2026-12-16 | [제논, 일반청약 경쟁률 123.88대 1…기업용 AI 플랫폼 앞세워 24일 코스닥 입성](https://www.venturesquare.net/1137816/) | 벤처스퀘어 |
| 2026-12-16 | [땡스카본, 아시아 논에서 글로벌 탄소시장으로…아이소메트릭과 벼 메탄 크레딧 공급 계약](https://www.venturesquare.net/1137833/) | 벤처스퀘어 |
| 2026-12-16 | [스토어링크, AI가 추천하는 브랜드의 조건을 데이터로 찾는다…‘GEO링크’ 출시](https://www.venturesquare.net/1137836/) | 벤처스퀘어 |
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
