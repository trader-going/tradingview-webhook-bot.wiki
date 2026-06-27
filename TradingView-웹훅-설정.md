# TradingView 웹훅 설정

## Pine Script 입력값

공개 레포의 [example.pinescript](https://github.com/trader-going/tradingview-webhook-bot/blob/main/example.pinescript)를 사용합니다.

주의: 이 예제는 웹훅 연결 테스트용입니다. `bar_index`를 기준으로 진입과 청산을 번갈아 발생시키므로, 그대로 실거래 Alert에 연결하면 주문이 계속 나갈 수 있습니다. 실사용 전 `longEntry`, `longClose` 조건을 본인 전략 조건으로 바꿔야 합니다.

주요 입력값:

| 입력값 | 설명 |
|---|---|
| `Webhook Secret` | 앱 설정에서 복사한 웹훅 Secret |
| `Exchange` | `UPBIT`, `BITHUMB`, `BINANCE`, `BYBIT`, `OKX` |
| `Symbol Override` | 앱에 보낼 심볼을 직접 지정할 때 사용 |
| `Entry Qty` | 진입 수량 문자열 |
| `Close Qty` | 청산 수량 문자열 |
| `Leverage` | 선물 주문 레버리지 |
| `Hedge Mode` | hedge mode 계정일 때 사용 |

## Alert 설정

1. Pine Editor에 예제 코드를 붙여넣고 저장합니다.
2. `Add to chart`로 차트에 전략을 올립니다.
3. 전략 설정에서 `Webhook Secret`에 앱에서 복사한 Secret을 붙여넣습니다.
4. `Exchange`, `Entry Qty`, `Close Qty`, `Leverage`, `Hedge Mode`를 확인합니다.
5. Alert 생성 화면에서 조건을 해당 전략으로 선택합니다.
6. 옵션은 `Order fills only`를 사용합니다.
7. Webhook URL에 앱에서 복사한 공개 웹훅 URL을 입력합니다.
8. Message에는 아래 한 줄만 넣습니다.

```text
{{strategy.order.alert_message}}
```

## Payload 예시

```json
{
  "secret": "앱에서_복사한_웹훅_Secret",
  "id": "L_ENTRY-1710000000000",
  "action": "LONG_ENTRY",
  "exchange": "BINANCE",
  "symbol": "BTCUSDT",
  "price": "65000",
  "qty": "100USDT",
  "leverage": 3,
  "hedgeMode": false,
  "time": "1710000000000"
}
```

## Action

| action | 의미 |
|---|---|
| `LONG_ENTRY` | 롱 진입 또는 현물 매수 |
| `LONG_CLOSE` | 롱 청산 |
| `SHORT_ENTRY` | 숏 진입 |
| `SHORT_CLOSE` | 숏 청산 |

## 수량 표현

| 예시 | 의미 |
|---|---|
| `100USDT` | 100 USDT 어치 주문 |
| `50000KRW` | 50,000원 어치 주문 |
| `25%` | close 주문에서 현재 포지션의 25% 청산 |
| `100%` | close 주문에서 현재 포지션 전량 청산 |
| `0.01` | 코인/계약 수량 직접 입력 |

`LONG_CLOSE`, `SHORT_CLOSE`, 앱의 일괄 청산은 reduce-only 성격으로 실행됩니다. 포지션이 없으면 청산 주문을 막고, 요청 수량이 현재 포지션보다 크면 실제 포지션 수량으로 제한합니다.
