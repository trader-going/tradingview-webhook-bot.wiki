# TradingView 웹훅 설정

이 문서는 TradingView에서 GoingBot으로 웹훅을 보내는 Alert를 만드는 방법입니다.

먼저 [[고잉봇 세팅 방법]]과 [[공개 웹훅 URL 만들기]]를 끝내고 오세요.

## 0. TradingView 계정 확인

TradingView에서 웹훅 Alert를 쓰려면 계정에 2단계 인증이 켜져 있어야 합니다.

또한 Webhook URL에 직접 포트 번호를 붙여 쓸 때는 `80` 또는 `443` 포트를 쓰는 구성이 가장 안전합니다. TradingView 웹훅은 IPv6 주소를 지원하지 않고, 요청 응답이 너무 늦으면 실패할 수 있습니다.

## 1. Pine Script 예제 넣기

1. GoingBot 앱 상단의 `예제 전략 복사` 버튼을 누릅니다.
2. 버튼을 쓰기 어렵다면 [Pine Script 예제](https://github.com/trader-going/tradingview-webhook-bot/blob/main/example.pinescript)를 열어 전체 코드를 복사합니다.
3. TradingView 차트로 이동합니다.
4. 아래쪽 `Pine Editor`를 엽니다.
5. 기존 내용을 지우고 예제 코드를 붙여넣습니다.
6. 저장합니다.
7. `Add to chart`를 누릅니다.

## 2. 예제 전략 설정

차트에 전략이 올라간 뒤 전략 설정을 엽니다.

주요 입력값:

| 입력값 | 설명 |
|---|---|
| `Webhook Secret` | GoingBot 앱에서 복사한 웹훅 Secret |
| `Exchange` | `UPBIT`, `BITHUMB`, `BINANCE`, `BYBIT`, `OKX` 중 선택 |
| `Symbol Override` | TradingView 심볼 대신 직접 보낼 심볼이 필요할 때 사용 |
| `Entry Qty` | 진입 주문 수량 |
| `Close Qty` | 청산 주문 수량 |
| `Leverage` | 선물 주문 레버리지 |
| `Hedge Mode` | 거래소 계정이 hedge mode일 때만 켬 |

초보자는 처음에 아래처럼 작게 설정하세요.

```text
Entry Qty: 10USDT
Close Qty: 100%
Leverage: 1
Hedge Mode: 꺼짐
```

바이낸스는 현물이 아니라 선물로 처리됩니다. `Exchange`가 `BINANCE`이면 GoingBot 내부에서는 바이낸스 선물로 주문합니다.

## 3. 예제 전략 주의

예제 Pine Script는 연결 테스트용입니다.

예제는 `bar_index`를 기준으로 진입과 청산 신호를 반복해서 만듭니다. 그대로 실거래 Alert에 연결하면 주문이 계속 발생할 수 있습니다.

실거래에 쓰려면 예제 안의 아래 조건을 본인 전략 조건으로 바꿔야 합니다.

```text
longEntry
longClose
shortEntry
shortClose
```

전략 조건을 직접 이해하지 못한 상태로 실거래에 연결하지 마세요.

## 4. Alert 만들기

1. TradingView 차트에서 `Alert`를 누릅니다.
2. 조건에서 방금 차트에 올린 GoingBot 전략을 선택합니다.
3. 조건 옵션은 주문 체결 알림이 나가도록 설정합니다.
4. `Webhook URL`을 켭니다.
5. Webhook URL에 GoingBot 공개 URL을 넣습니다.

예:

```text
https://abc-123.ngrok-free.app/webhook
```

6. Message 칸에는 아래 한 줄만 넣습니다.

```text
{{strategy.order.alert_message}}
```

직접 JSON을 손으로 붙여넣지 마세요. 예제 Pine Script가 주문마다 필요한 JSON을 만들어서 `strategy.order.alert_message`로 넘깁니다.

Pine Script 코드나 전략 입력값을 수정한 뒤에는 Alert를 다시 만들거나 기존 Alert 설정을 다시 저장하세요. 기존 Alert가 수정 전 입력값으로 계속 동작한다고 생각하고 확인하는 편이 안전합니다.

## 5. Alert가 실제로 보내는 payload

예제 Pine Script가 보내는 JSON은 이런 형태입니다.

```json
{
  "secret": "앱에서_복사한_웹훅_Secret",
  "id": "L_ENTRY-1710000000000",
  "action": "LONG_ENTRY",
  "exchange": "BINANCE",
  "symbol": "BTCUSDT",
  "price": "65000",
  "qty": "10USDT",
  "leverage": 1,
  "hedgeMode": false,
  "time": "1710000000000"
}
```

TradingView Alert 화면에서는 이 JSON을 직접 입력하지 않습니다. Message 칸에는 `{{strategy.order.alert_message}}`만 입력합니다.

## 6. action 의미

| action | 의미 |
|---|---|
| `LONG_ENTRY` | 롱 진입 또는 현물 매수 |
| `LONG_CLOSE` | 롱 청산 |
| `SHORT_ENTRY` | 숏 진입 |
| `SHORT_CLOSE` | 숏 청산 |

알 수 없는 action을 보내면 주문이 실패합니다.

## 7. 수량 입력법

| 예시 | 의미 |
|---|---|
| `10USDT` | 10 USDT 가치만큼 주문 |
| `50000KRW` | 50,000원 가치만큼 주문 |
| `0.01` | 코인 또는 계약 수량 0.01 |
| `25%` | 보유 포지션의 25% 청산 |
| `100%` | 보유 포지션 전량 청산 |

`25%`, `100%` 같은 퍼센트 수량은 청산 action에서만 사용할 수 있습니다. 진입 action에서 퍼센트를 보내면 실패합니다.

## 8. hedgeMode 주의

`hedgeMode`는 문자열이 아니라 true/false 값이어야 합니다.

올바른 예:

```json
"hedgeMode": false
```

잘못된 예:

```json
"hedgeMode": "false"
```

Pine Script 예제를 그대로 쓰면 올바른 true/false 형식으로 전송됩니다.

거래소 계정이 one-way mode이면 `Hedge Mode`를 끄세요. 거래소 계정이 hedge mode이면 켜고, 롱/숏 청산이 예상대로 되는지 소액으로 확인하세요.

## 9. 성공 확인

Alert를 만든 뒤 아래 순서로 확인합니다.

1. TradingView Alert Log에서 웹훅 전송 상태를 봅니다.
2. GoingBot의 웹훅 로그에 수신 기록이 있는지 봅니다.
3. GoingBot의 주문 로그에 성공 또는 실패가 있는지 봅니다.
4. 거래소 앱에서 실제 주문과 포지션을 확인합니다.

GoingBot이 `200 accepted`로 응답해도 주문 성공을 뜻하는 것은 아닙니다. 웹훅을 받았고 주문 처리를 시작했다는 뜻입니다. `action`, `exchange`, `symbol`, `qty`, API 키 권한, 포지션 상태가 틀리면 접수 후 주문 로그에서 실패가 날 수 있습니다. 주문 성공 여부는 주문 로그와 거래소에서 확인해야 합니다.
