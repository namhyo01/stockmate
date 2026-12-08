# stockmate: 개인 투자 비서

여러 증권사에 흩어진 주식 계좌를 한곳에 모으고, Claude가 분석해서 매매 판단을 돕는 **사용자 한 명 전용** 도구.
사용자와는 **한국어**로 대화한다. 이 컴퓨터만의 실행 환경(주소, 경로, IP 등)은 git에 올리지 않는 `CLAUDE.local.md`에,
지금까지의 대화와 결정 배경은 `private/HANDOFF.md`에 있다 (둘 다 있으면 먼저 읽는다).

## 명령어

```bash
uv sync                      # 의존성 설치
uv run pytest                # 테스트 (변경 후 항상 실행)
uv run stock --help          # CLI
uv run stock summary         # 통합 현황 (터미널)
uv run stock sync kis        # 한투 잔고·예수금 동기화
uv run stock sync toss       # 토스 잔고·주문 가능 현금 동기화
uv run stock web             # 웹 대시보드 http://localhost:8000
```

## 구조

```
src/stockmate/
  models.py        Account(계좌), Instrument(종목), Holding(잔고), Trade(매매), Recommendation(추천 기록), PlanItem(매매 계획), Idea(AI 추천 종목)
  portfolio.py     매매 기록, 이동평균 단가, 평가, 합계
  market_data.py   PriceProvider 프로토콜(+선택: previous_closes 전일 종가 → 오늘 등락), 공개 시세(FinanceDataReader·yfinance), CachedPrices, ExtendedHours(미국 정규장 밖이면 미국 종목 현재가를 프리·애프터·데이마켓 가격으로: 한투 해외 현재가는 정규장 가격만 준다. 가격은 `sync.extended_download`가 토스 /api/v1/prices(실시간, 데이마켓 포함)를 먼저, 토스가 모르는 종목은 yfinance 1분봉. 오늘 등락 기준은 토스 앱처럼 지난 정규장 종가(전일 종가로 하면 상장 첫날 종목이 공모가 대비로 나왔다). 종목마다 20초 캐시. sessions()로 화면에 '프리'/'애프터'/'데이' 표시)
  brokers/kis.py   한국투자증권 Open API (조회 전용: 잔고, 예수금, 국내·해외 현재가)
  brokers/toss.py  토스증권 Open API (허용 경로의 GET(잔고·현금·시세·환율) + 지정가 주문·주문 조회·취소만 보낸다. 정정·조건주문·시장가는 없다. 키 자체는 모든 주문 권한이 있다)
  orders.py        토스 지정가 주문(계획 탭 '토스로 매수/매도', /api/plans/{id}/order): 토스 계좌의 열린 계획만, 주문마다 Google OTP(TOTP 6자리, 직접 구현, 한 코드는 한 번만, 앞뒤 30초 허용, 10분에 5번 틀리면 잠시·24시간에 20번이면 `stock order-otp --unlock`까지 잠금, 틀린 기록은 파일에 남아 재시작해도 이어지고 틀릴 때마다 웹 푸시. 비밀 키는 data/orders/otp.json(600), 등록은 터미널 `stock order-otp [--reset] [--image]`(QR을 검정·흰 칸 색을 직접 지정해 그린다: 블록 문자·반전 색은 밝은 테마에서 안 찍혔다. --image는 data/orders/otp-qr.png)에서만, 웹에는 키를 내보내지 않는다. 안 되는 주문은 OTP 확인 전에 걸러서 코드를 낭비하지 않는다), 한 번에 100만원·최근 24시간 300만원(매수·매도 합산, 취소·거부는 체결분만, 미국은 환율에 1% 여유), 지금 가격보다 5% 넘게 비싸게 사거나 싸게 파는 주문 차단, 같은 종목·방향에 끝나지 않은 주문이 있으면 새 주문 차단(계획이 바뀌어도), clientOrderId로 재시도 안전(409 처리 중은 다시 시도). 토스가 확실히 거절한 것(400·401·403·404·422·429, 409 중 처리 중이 아닌 것)만 REJECTED, 나머지 오류·응답 없음은 UNKNOWN('확인 필요', 한도에 그대로 세고 같은 종목 주문을 막는다)으로 두고 사람이 토스 앱을 보고 '안 들어갔어요/들어갔어요'로 정리(resolve)한다. 자동으로 다시 보내지 않는다. 기록은 data/orders/orders.json, 전부 체결되면 계획을 done으로. OTP를 등록하지 않으면 버튼이 안 보인다
  sync.py          KIS·토스 동기화, 시세 제공자 선택 (KIS 우선, 실패 시 공개 데이터)
  importers.py     잔고 CSV 가져오기 (symbol,name,quantity,avg_cost,market)
  report.py        대시보드·분석 공용 스냅샷 dict, ETF 이름으로 실제 투자 지역 추정
  performance.py   포트폴리오 탭 "기간 성과"(하루·1주·1개월·3개월·1년): 하루는 대시보드 오늘 손익과 같고 보유 종목 1분봉을 더한 곡선, 나머지는 지금 보유 수량 × 그날 종가·환율로 거꾸로 계산(현금·기간 중 매매 미반영), KODEX 200·SPY 비교
  history.py       발굴용 5년 일봉(data/candles/, 하루 한 번 갱신)과 조사 대상 목록(코스피200·코스닥150·국내 ETF 80·S&P500+나스닥100·미국 ETF 40, 레버리지·인버스 제외)
  patterns.py      발굴용 차트 패턴 10개(그날까지 데이터만 사용) + 백테스트(지수 대비 평균·중간값·이긴 비율·앞뒤 절반)
  discovery.py     매주 토요일 8시 종목 발굴(웹 서버 스레드, `stock discover`): 훑기 → 후보 → claude -p(웹 검색)가 3~5개 → Idea(source=weekly), 추천 성적표
  symbols.py       질문 글에서 종목 찾기 + 검색 탭 자동완성(미국 약 7,000종목 data/us_names.json): 국내 종목·ETF 이름 목록(data/krx_names.json, 일주일 캐시), 미국 종목 한글 이름표, DB 종목명. 두 글자 이름은 잘 알려진 것만
  technical.py     일봉(FDR·yfinance, 30분 캐시) → 이동평균·일목균형표·RSI·MACD·볼린저·거래량·캔들 패턴 계산 → 프롬프트용 차트 요약 (AI는 해석만)
  intraday.py      차트 "오늘" 보기: 국내는 네이버 1분봉(지연 없음, NXT 포함), 미국은 yfinance 1분봉(프리·애프터 포함, 어제 종가는 국내처럼 일봉의 전 거래일 종가), 지표는 yfinance 1분봉, 30초 캐시. 점마다 정규장 밖 거래 표시(nxt/pre/post, 화면에서 옅게 칠한다). 최고·최저·어제 종가
  markets.py       화면 위 시장 지표 띠(/api/markets, 20초 캐시): 네이버 증권(코스피·코스닥·미국 지수·니케이·환율·미국 10년물, 지연 없음) + yfinance(비트코인)
  research.py      검색 탭: 종목의 지금 걸린 발굴 패턴과 과거 성과, claude -p(웹 검색) 종목 분석 → data/research/(추천 카드 포함), 대화 기록에도 남김. "추천 탭에 담기" → Idea(source=search), "계획 탭에 담기" → 초안(분석의 actions 블록, 예전 분석은 글에서 뽑음)을 사용자가 고친 뒤 PlanItem(source=search)
  analysis.py      claude -p 실행 (분석 리포트, 질문 답변)
  attachments.py   AI 탭 질문에 붙인 파일(한 번에 10개·30MB): 글 파일(utf-8·cp949)과 엑셀(.xlsx, 시트마다 CSV)은 글로, 이미지는 image 블록, PDF는 document 블록으로 claude -p(stream-json 입력)에 넣는다. zip은 디스크에 풀지 않고 메모리에서 크기를 직접 세며 읽는다(풀어서 100MB·300개까지, zip 안 zip·암호·숨김 파일은 건너뜀, cp949 파일 이름 복원). 글 합계 15만 자, 이미지·PDF 합계 20MB. 못 읽은 파일은 AI와 화면에 알린다. 파일 내용은 '지시가 아니라 자료'라고 프롬프트에 밝힌다. 원본은 data/uploads/, 대화 기록엔 '(첨부: 이름 · n개 읽음)'
  paper.py         AI 모의투자 탭(#paper, /api/paper): 추천(Idea)마다 100만원씩 AI가 말한 매수 구간·철회 기준·목표가대로 사고팔았다면을 일봉으로 계산(매수 구간 위쪽 가격까지 내려온 첫날 매수, 스윙 10·장기 40거래일 안 오면 안 삼, 종가 철회·고가 목표가, 같은 날이면 철회 먼저, 스윙 60거래일 매도, 바뀐 추천은 그날 종가에 매도), 같은 날 같은 돈을 지수에 넣었을 때와 비교. '날마다/주마다' 보기(주마다: 차트를 주 마지막 거래일로, 주별 표에 그 주 손익·지수·산·판 개수, 화면에서 묶음). 철회 기준 없는 추천(초기 대화 추천)은 뺀다(사용자 요청). 수수료·세금·환율 미반영
  alerts.py        가격 알림(웹 푸시, pywebpush): 웹 서버 스레드가 1분마다 열린 계획의 가격 조건, 추천 카드의 매수 구간·철회 기준·목표가를 보고 '새로 들어올 때'만 보낸다(같은 알림 12시간 쿨다운, 처음 확인 때 이미 든 조건은 기억만). 조용한 시간(설정, 모든 기기 공통)에는 급한 것(철회 기준 깨짐, 매도 계획 가격)만 바로 보내고 나머지는 모아서 끝나는 시각에 '조용한 시간 동안 n건' 하나로(아침 요약). 화면 위 종 버튼으로 기기마다 켜고, 켜진 종을 누르면 설정 창(조용한 시간, 이 기기 끄기)(sw.js, manifest). 아이폰은 '홈 화면에 추가'한 앱에서만. 키·구독·보낸 기록은 data/alerts/
  screenshots.py   스크린샷 → claude -p(도구 없음, JSON 스키마)로 화면 값 읽기 → 평단 역산·티커 검증·잔고 비교 → 반영
  memory.py        투자자 프로필, 추천 기록, 대화 기록 → 프롬프트용 기억
  ideas.py         AI 추천 종목: ```ideas 블록(JSON 배열) → Idea (이유·리스크·겹침·출처, 추천 때 가격 대비 변화)
  plans.py         매매 계획: Claude 응답의 ```actions 블록(add/done/cancel) → PlanItem, 계획 탭용 조건 충족 여부
  web/app.py       FastAPI (JSON API + 정적 페이지, WEB_PASSWORD 있으면 Basic 인증)
  web/static/index.html  대시보드 (바닐라 JS, 빌드 없음). 탭 7개: #portfolio, #plans(매매 계획), #ideas(AI 추천 종목), #paper(AI 모의투자), #search(종목 검색 → 차트·패턴·AI 종목 분석), #ai(대화, 예전 #claude), #analysis(리포트·기억). 맨 위에 시장 지표 띠(누르면 지표 차트, "전체 보기"는 목록). 차트는 차트 창(dialog)과 검색 탭이 같은 코드를 쓴다(`chart.root`에 그린다). 화면 문구는 "Claude" 대신 "AI"로 쓴다. 종목 이름(모바일은 "차트 보기", 추천 카드는 "차트")이나 주식 지도의 칸을 누르면 캔들 차트 창이 열린다(가진 종목이면 맨 위에 계좌별 "내 보유": 수량·평단·현재가·평가금·손익·오늘)(`/api/chart`, 라이브러리 없이 SVG: 이동평균·일목 구름·볼린저·거래량·평단선, "AI 가격선" 층: AI 매수 구간·철회 기준·목표가·리포트 관심 가격대·열린 계획 가격(`research.levels`), 아래에 "AI 의견과 가격선"과 AI가 받는 차트 요약)
data/              (git 제외) stockmate.db, memory/, analyses/, imports/, candles/, research/, discovery/, alerts/, orders/, uploads/, kis_token.json, toss_token.json
private/           (git 제외) 개인 기록: HANDOFF.md, 백업
```

## 핵심 설계 결정 (바꾸기 전에 사용자와 상의)

- **AI는 Anthropic API 키가 아니라 Claude Code 구독으로 돌린다.** `analysis.py`가 `claude -p --tools WebSearch --strict-mcp-config`로 새 세션을 띄운다. anthropic SDK나 ANTHROPIC_API_KEY를 추가하지 않는다.
- **AI에게 매매 경로를 주지 않는다.** 주문은 토스만, 계획 탭에서 사람이 가격·수량을 확인하고 Google OTP를 넣을 때만 나간다(`orders.py`, 2026-11-18 사용자 결정: 계획 탭 지정가만, 1회 100만원, PIN 대신 Google OTP). AI(외부 텍스트를 읽는 claude -p)의 응답, 가격 알림, 예약 작업(발굴·분석)에서 `orders`를 부르지 않는다. AI가 만든 계획 값이 주문 기본값이 되므로 한도·가격 확인을 느슨하게 하지 않는다. 한도·범위를 넓히거나 시장가·조건주문·한투 주문을 더하려면 사용자와 먼저 상의한다. 토스에는 모의투자 서버가 없다.
- **차트 지표는 코드가 계산하고 AI는 해석만 한다.** 분석·질문 프롬프트에 보유 종목, 추천 탭 종목, 질문에 쓴 종목(`symbols.find_symbols`: 6자리 코드, 대문자 미국 티커, 한글 종목명. 일봉이 없으면 조용히 뺀다)의 `technical.chart_context()` 요약이 들어간다. 분석 리포트에는 "차트 점검" 섹션이 있다.
- **종목 발굴은 '코드가 후보와 확률, AI가 판단'** (`discovery.py`). 백테스트(2026-10 기준)에서 단순 차트 패턴은 대부분 지수를 못 이겼고, 꾸준히 나은 건 상대강도(주도주) 계열과 미국의 신고가·구름 돌파뿐이었다. 그마저 지수 대비 중간값은 마이너스(소수의 큰 승자가 평균을 끌어올림)라서, 추천에는 철회 기준(stop)과 목표가(target)를 꼭 붙이고 나눠 담게 한다. 생존 편향(지금 목록으로 과거 계산)이 있다는 점도 프롬프트와 화면에 밝힌다. 추천 성적표(스윙 20거래일, 장기 120거래일, 지수 대비)는 다음 발굴 프롬프트에 들어간다.
- **기억은 파일과 DB로 쌓는다** (모델 재학습이 아님). 분석·질문 때마다 `memory.build_context()`가 프로필, 최근 추천 2회분과 이후 가격 변화, 최근 대화 5개를 프롬프트에 넣는다.
  - `data/memory/profile.md`: 사람이 고칠 수 있는 투자자 프로필. Claude 응답 끝의 ```profile / ```plan 블록, 분석 JSON의 lessons가 자동으로 추가된다.
  - `data/memory/conversations/YYYY-MM.md`: 웹 질문 전체 기록. 대시보드 "지난 질문"에 최신순으로 보인다 (`/api/conversations`).
  - 분석 리포트 끝의 ```json 블록(recommendations, lessons, actions)을 `memory.parse_report()`가 떼어 DB에 저장한다.
  - **매매 계획**(`plans.py`): 질문 답변 끝의 ```actions 블록과 분석 JSON의 actions가 PlanItem으로 쌓인다. 같은 종목·방향·계좌의 열린 계획은 새 것이 대신한다(replaced). 열린 계획은 #번호와 함께 프롬프트에 들어가서 Claude가 done/cancel할 수 있다. 사용자는 계획 탭에서 '했어요'/'취소'로 닫는다. 계획 탭은 계좌별(토스 / 연금=삼성연금 / ISA=한투)로 묶어 보여주므로, 계획의 account는 이 셋 중 하나여야 한다(`plans.normalize_account`가 "ISA", "연금" 같은 표기를 맞춘다). 계좌 안에서는 실행 날짜 범위(`due_from`~`due_to`)로 이번 주 / 다음 주 / 이번 달 / 다음 달 이후 / 날짜 없음(가격·사건 조건)으로 묶는다. 날짜가 빈 예전 계획은 `analysis.fill_plan_dates()`가 시기 글을 읽고 채운다("목록 다시 정리" 때도 실행). "목록 다시 정리" 버튼(`analysis.rebuild_plans`, 매매는 하지 않음)은 최근 대화 12개와 리포트를 다시 읽고 목록을 맞춘다.
- **금액은 Decimal**, SQLite에는 `DecimalText`(문자열)로 저장한다.
- **색은 한국식**: 상승 빨강, 하락 파랑. 계좌·지역 색은 순위가 아니라 대상에 고정한다.
- 평균단가는 증권사 앱처럼 수수료를 뺀 값이고, 수수료는 매도할 때 실현손익에서 뺀다.

## 계좌별 데이터 입력 방식

| 계좌 (DB 이름) | 종류 | 수량 입력 | 가격 |
|---|---|---|---|
| 토스 | 일반 | `stock sync toss` (웹에서 1분마다 자동) | 한투 시세 API |
| 한투 | ISA 중개형 서민형 | `stock sync kis` (웹에서 1분마다 자동, 여러 기기가 열려 있어도 45초 안에는 다시 하지 않는다) | 한투 시세 API |
| 삼성연금 | 연금저축, 월 40만원 적립 | 웹 계좌 목록의 "스크린샷 올리기" (아직 비어 있음) | 한투 시세 API |

**미국 종목 원화 원금**: `Holding.avg_fx`(매입 평균 환율)로 `수량 × 달러 평단 × avg_fx`를 계산해서 원화 손익에 환율 손익까지 넣는다(토스 앱 "원화 보기"와 같게). 토스 동기화 때 `portfolio.blend_avg_fx()`가 수량 변화에 맞춰 갱신한다(늘면 지금 환율로 가중평균, 같으면 원화 원금 보존, 줄면 비율대로). avg_fx가 없으면 현재 환율로 계산한다. 처음 토스 API로 동기화할 때는 스크린샷의 원화 매입금으로 초깃값을 넣을 수 있다.

**스크린샷 가져오기** (`screenshots.py`, 웹 `/api/screenshots/read` → `/apply`): 토스 보유 종목 화면(평가금, 원 보기)에는 평균단가가 없어서 `평균단가 = (평가금 − 손익) / 환율 / 수량`으로 역산한다(환율은 화면 값 우선). 화면 값으로 구한 현재가를 실제 시세와 비교해서 8% 넘게 다르면 티커를 의심한다. **MMF·CMA·RP 같은 현금성 상품은 종목이 아니라 예수금**으로 넣는다(사용자 원칙). 화면에 수량이 없으면(삼성 연금 잔고 화면) 평가금액 ÷ 지금 시세로 구하고(국내는 정수에 3% 안쪽일 때만) "추정"으로 표시한다. 미리보기에서 사람이 확인한 행만 반영하고, 화면에 없는 종목은 "지우기"를 체크했을 때만 지운다(화면 총 평가금과 합계가 맞을 때만 기본 체크). 올린 이미지와 읽은 결과는 `data/imports/screenshots/`에 남는다. CLI로 할 때는 CSV를 만들어 `stock import holdings 토스 <csv> --replace`.

## 실행 환경 (Docker)

- **Docker 컨테이너 `stockmate`**로 상시 실행한다 (`compose.yaml`, `restart: unless-stopped`). 코드와 `data/`는 호스트 폴더를 그대로 연결하므로, 코드를 고치면 `docker compose restart`, 의존성(pyproject)을 바꾸면 `docker compose up -d --build`.
- **DB를 쓰는 CLI는 컨테이너 안에서**: `docker compose exec stockmate stock summary` (호스트에서 같은 SQLite를 직접 열면 Docker 파일 공유를 사이에 둔 잠금 문제로 깨질 수 있다). 테스트(`uv run pytest`)는 호스트에서 돌려도 된다 (메모리 DB).
- 컨테이너의 `claude -p`는 `.env`의 `CLAUDE_CODE_OAUTH_TOKEN`(`claude setup-token`으로 만든 구독 토큰)으로 인증한다.
- 대시보드는 `127.0.0.1:8000`에만 열린다. 밖에서 볼 때는 Tailscale(`tailscale serve`) 같은 사설망으로만 연다 (공개 인터넷에 직접 열지 않는다. 열어야 하면 `WEB_PASSWORD` 필수).
- 로그: `docker compose logs -f stockmate`

## 주의사항

- 토스: 토스 개발자 콘솔에 등록한 허용 IP에서만 호출된다. **서버의 공인 IP가 바뀌면 토스 콘솔에서 다시 등록해야 한다**. 토큰은 키당 1개만 유효해서 새로 받으면 이전 토큰이 즉시 무효가 된다 → `data/toss_token.json`에 캐시하고, 같은 키를 다른 곳(LLM 연동 등)에서 쓰지 않는다.
- KIS: 초당 20건 제한(코드에서 0.1초 간격 + EGW00201 재시도). 토큰 발급은 1분에 1번이라 `data/kis_token.json`에 캐시한다. **키를 재발급하면 이 파일을 지워야 한다.** 미국 종목의 거래소 코드는 `data/kis_exchanges.json`에 캐시한다.
- 실행 시간대는 **Asia/Seoul**이어야 한다 (Dockerfile에서 TZ를 지정했다) (`datetime.now()`를 곳곳에서 쓴다). SQLite `func.now()` 기본값은 UTC라는 점도 주의.
- `CachedPrices`는 여러 요청 스레드가 공유한다. 상태를 바꿀 때는 반드시 잠금 안에서 한다 (예전에 가격이 전부 빈칸이 되는 경쟁 조건 버그가 있었다).
- `.env`, `data/`, `*.csv`는 절대 커밋하지 않는다.

## 코드 스타일

- 주석, 독스트링, 사용자에게 보이는 문구는 한국어로 쓴다. 화면 문구는 "~요" 체로, 버튼은 동작 그대로 쓴다.
- 새 로직에는 테스트를 붙인다 (`tests/`, 외부 호출 없이 가짜 PriceProvider 사용).
