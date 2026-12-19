# 추추 스캐너 (Chuchu Scanner)

한국(KR)·미국(US) 주식의 셋업 후보, 테마·업종 자금 흐름, 모멘텀 폭을 한 화면에서 보는 정적 웹앱입니다.
서버 백엔드 없이 순수 HTML/CSS/JS와 정적 JSON으로 동작하며, GitHub Pages에서 서빙됩니다.

- 주소: https://justonejae.github.io/mrchuchu-scope/
- 첫 화면: 셋업 탭 (시장 전환 KR / US, 셋업 필터·검색·정렬, 미니차트 토글)
- 테마·업종 탭: 기간별(1일·5일·1개월·3개월·6개월) 평균 등락률·거래대금·RS 정렬, 테마별 종목 목록, US는 Big View 섹터 ETF 포함
- 모멘텀 폭 탭: 21EMA/50SMA 위 비율, 당일 ±4% 종목 수, 52주 신고−신저(NH−NL), 최근 20거래일 추이 차트
- 일봉 차트 시트: 종목 카드 또는 테마 종목을 누르면 60일/120일 캔들차트(21EMA·50SMA·200SMA·피벗·손절 레벨)
- 종목 카드의 티커와 차트 시트의 `트레이딩뷰 열기` 버튼은 해당 종목의 트레이딩뷰 차트(`https://www.tradingview.com/chart/?symbol=...`)를 새 탭으로 엽니다.

## 데이터 구조

| 파일 | 내용 |
| --- | --- |
| `data/KR_setups.json`, `data/US_setups.json` | 셋업 후보 목록과 시장 요약 |
| `data/KR_flow.json`, `data/US_flow.json` | 테마·업종 자금 흐름 (US는 `bigview` 포함) |
| `data/KR_breadth.json`, `data/US_breadth.json` | 모멘텀 폭 요약 + 최근 20거래일 추이 |
| `data/KR_minicharts.json`, `data/US_minicharts.json` | 목록 미니차트용 50봉 캔들 + 21EMA + 레벨 |
| `data/charts/{KR,US}/{SYMBOL}.json` | 상세 차트 시트용 120봉 캔들 + 21EMA/50SMA/200SMA + 레벨 |
| `data/manifest.json` | 발행 시각·건수 요약 |

## 갱신

데이터는 봇의 스캔 결과에서 정적으로 추출됩니다. 갱신은 같은 워크스페이스의 발행 스크립트(`publish_web.py`)가 이 폴더의 `data/`를 다시 쓰고 commit·push합니다.

```bash
python publish_web.py --push
```

## 참고

- 투자 판단의 참고용 정보이며 투자 권유가 아닙니다.
- 가격·지표는 스캔 시점 기준이며, 실제 시세와 다를 수 있습니다.
