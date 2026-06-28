# TradingView 웹훅 설정

이 문서는 [TradingView](용어-정리#tradingview)에서 GoingBot으로 [웹훅](용어-정리#웹훅)을 보내는 [Alert](용어-정리#alert)를 만드는 방법입니다.

처음 보는 단어가 나오면 [[용어 정리]] 페이지를 같이 보세요.

먼저 [[고잉봇 세팅 방법]]과 [[공개 웹훅 URL 만들기]]를 끝내고 오세요. 그래야 이 페이지에서 넣을 [웹훅 Secret](용어-정리#웹훅-secret)과 공개 [Webhook URL](용어-정리#webhook-url)이 준비됩니다.

## 0. TradingView 계정 확인

TradingView 웹훅 Alert는 유료 플랜(Essential/Pro 이상)에서만 제공됩니다. 무료 플랜에서는 Webhook URL 옵션이 보이지 않습니다.

또한 TradingView에서 웹훅 Alert를 쓰려면 계정에 2단계 인증이 켜져 있어야 합니다. (TradingView 설정 → 계정 보안에서 켤 수 있습니다.) 2단계 인증이 꺼져 있으면 Alert 화면에서 `Webhook URL` 옵션이 회색으로 비활성화됩니다.

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — Webhook URL에 직접 포트 번호를 붙여 쓸 때는 `80` 또는 `443` 포트를 쓰는 구성이 가장 안전합니다. TradingView 웹훅은 IPv6 주소를 지원하지 않고, 요청 응답이 너무 늦으면 실패할 수 있습니다. ngrok 같은 공개 URL을 쓰면 이 부분은 자동으로 해결되니 [[공개 웹훅 URL 만들기]]를 따라 했다면 신경 쓰지 않아도 됩니다.

## 1. Pine Script 예제 넣기

[Pine Script](용어-정리#pine-script)는 TradingView에서 전략을 만드는 코드입니다. GoingBot이 제공하는 예제 Pine Script는 주문마다 필요한 웹훅 메시지를 자동으로 만들어 줍니다. 코드를 직접 작성할 필요는 없고, 복사해서 붙여넣기만 하면 됩니다.

1. GoingBot 앱 상단 툴바 우측에 있는 `예제 전략 복사` 버튼을 누릅니다. (앱 맨 위 가로 막대 오른쪽에 있는 버튼이며, 누르면 클립보드에 예제 코드가 복사됩니다.)
2. 버튼을 쓰기 어렵다면 [Pine Script 예제](https://github.com/trader-going/tradingview-webhook-bot/blob/main/example.pinescript)를 열어 전체 코드를 복사합니다.
3. 웹 브라우저에서 TradingView 차트 화면으로 이동합니다.
4. **차트 화면 맨 아래쪽**을 봅니다. 거기에 `Pine Editor`(파인 에디터)라는 탭이 있습니다. 그 탭을 눌러 편집기를 엽니다. (보이지 않으면 차트와 화면 하단 경계선을 위로 끌어올리면 나타납니다.)
5. 편집기 안의 기존 내용을 모두 지우고, 복사한 예제 코드를 붙여넣습니다.
6. 편집기 오른쪽 위의 저장 아이콘(또는 `Ctrl`+`S` / `Cmd`+`S`)으로 저장합니다. 이름을 물어보면 아무 이름이나 정해도 됩니다.
7. 편집기 위쪽의 `Add to chart`(차트에 추가) 버튼을 누릅니다. 차트에 전략이 올라갑니다.

> 📷 **[스크린샷]** TradingView 차트 맨 아래의 `Pine Editor` 탭과, 예제 코드를 붙여넣은 편집기, 그리고 `Add to chart` 버튼이 함께 보이는 화면

## 2. 예제 전략 설정

차트에 전략이 올라가면, **차트 왼쪽 위**에 전략 이름이 표시됩니다. 그 이름 위에 마우스를 올리면 **톱니바퀴(설정) 아이콘**이 나타납니다. 톱니바퀴를 눌러 전략 설정 창을 엽니다. (전략 이름을 더블클릭해도 같은 창이 열립니다.)

설정 창의 `입력`(Inputs) 탭에서 아래 값을 채웁니다.

| 입력값 | 설명 |
|---|---|
| `Webhook Secret` | GoingBot 앱에서 복사한 [웹훅 Secret](용어-정리#웹훅-secret) |
| `Exchange` | `UPBIT`, `BITHUMB`, `BINANCE`, `BYBIT`, `OKX` 중 선택 |
| `Symbol Override` | 보통은 비워 둡니다. 차트 심볼이 거래소 심볼과 다를 때만 직접 입력 |
| `Entry Qty` | 진입 주문 수량 |
| `Close Qty` | 청산 주문 수량 |
| `Leverage` | 선물 주문 레버리지 |
| `Hedge Mode` | 거래소 계정이 [hedge mode](용어-정리#hedge-mode)일 때만 켬 |

초보자는 처음에 아래처럼 작게 설정하세요.

```text
Symbol Override: 비워둠
Entry Qty: 10USDT
Close Qty: 100%
Leverage: 1
Hedge Mode: 꺼짐
```

업비트·빗썸(KRW 거래소)을 골랐다면 10USDT 대신 50000KRW처럼 원화 단위로 넣으세요. 바이낸스·바이비트·OKX는 USDT 단위를 씁니다.

바이낸스는 현물이 아니라 선물로 처리됩니다. `Exchange`가 `BINANCE`이면 GoingBot 내부에서는 바이낸스 선물로 주문합니다. (바이낸스 현물은 시세 표시용이라 주문되지 않습니다.)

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

이제 차트에 올린 전략을 [Alert](용어-정리#alert)로 연결합니다. Alert가 [롱](용어-정리#롱)/[숏](용어-정리#숏) 진입·[청산](용어-정리#청산) 주문이 일어날 때마다 GoingBot으로 웹훅을 보냅니다.

1. 차트 위쪽 도구막대의 **시계 모양 `Alert`(알람) 아이콘**을 누릅니다. (또는 단축키 `Alt`+`A` / `Option`+`A`.) Alert 만들기 창이 열립니다.
2. **Condition(조건)** 칸의 **첫 번째 드롭다운**을 엽니다. 목록에서 **방금 차트에 올린 GoingBot 전략 이름**을 고릅니다. (BTCUSDT 같은 심볼이나 지표 이름이 아니라, 전략 이름을 골라야 합니다.)
3. 전략을 고르면 바로 옆(또는 아래)에 **두 번째 드롭다운**이 생깁니다. 여기서 **`Order fills only`(주문 체결마다)** 를 선택합니다. 이 옵션이어야 진입·청산 주문이 체결될 때마다 웹훅이 나갑니다. 다른 값(예: 특정 가격 조건)을 고르면 GoingBot으로 주문 메시지가 가지 않습니다.
4. 화면을 아래로 내려 **`Notifications`(알림) 탭** 또는 알림 옵션 영역에서 **`Webhook URL`** 항목을 찾아 체크합니다. (체크가 안 되고 회색이면 0번의 2단계 인증과 함께 유료 플랜인지도 확인하세요.)
5. `Webhook URL` 입력 칸에 GoingBot 공개 [Webhook URL](용어-정리#webhook-url)을 넣습니다. 끝에 `/webhook`이 꼭 붙어 있어야 합니다.

예:

```text
https://abc-123.ngrok-free.app/webhook
```

6. **`Message`(메시지)** 칸의 기존 내용을 모두 지우고, 아래 한 줄만 넣습니다.

```text
{{strategy.order.alert_message}}
```

7. 아래쪽 `Create`(만들기) 버튼을 눌러 Alert를 저장합니다.

> 📷 **[스크린샷]** Alert 만들기 창에서 ① Condition 첫 번째 드롭다운=전략 이름, ② 두 번째 드롭다운=`Order fills only`, ③ `Webhook URL` 체크와 입력 칸, ④ `Message` 칸의 `{{strategy.order.alert_message}}`가 모두 보이는 화면

[`{{strategy.order.alert_message}}`](용어-정리#strategyorderalert_message)는 직접 JSON을 손으로 붙여넣지 않게 해 주는 치환 문구입니다. 예제 Pine Script가 주문마다 필요한 JSON을 만들어서 이 문구 자리에 넣어 보냅니다.

> ✅ **웹훅 Secret은 이 Message 칸에 넣는 게 아닙니다.** Secret은 2단계에서 전략 설정(톱니 ⚙)의 **`Webhook Secret` 입력값**에 한 번만 넣습니다. 그러면 예제 Pine Script가 그 값을 자동으로 payload의 `"secret"` 자리에 넣어 보냅니다. 그래서 Alert의 Message 칸에는 `{{strategy.order.alert_message}}`만 있고 **여기에 secret이 보이지 않는 게 정상**입니다. (반대로 Message 칸에 secret을 직접 써넣으면 안 됩니다.)

Pine Script 코드나 전략 입력값을 수정한 뒤에는 Alert를 다시 만들거나 기존 Alert 설정을 다시 저장하세요. 기존 Alert가 수정 전 입력값으로 계속 동작한다고 생각하고 확인하는 편이 안전합니다.

> ℹ️ 테스트 단계에서는 작은 수량(`Entry Qty: 10USDT` 등)으로 시작하세요. 진짜 주문이 나가므로, 처음에는 소액으로 흐름만 확인하는 것이 안전합니다.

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

TradingView Alert 화면에서는 이 JSON을 직접 입력하지 않습니다. Message 칸에는 `{{strategy.order.alert_message}}`만 입력합니다. 위 JSON은 "이런 게 자동으로 만들어져서 나가는구나" 정도로만 참고하세요.

## 6. action 의미

[action](용어-정리#action)은 GoingBot이 어떤 주문인지 판단하는 값입니다.

| action | 의미 |
|---|---|
| `LONG_ENTRY` | [롱](용어-정리#롱) 진입 또는 현물 매수 |
| `LONG_CLOSE` | 롱 [청산](용어-정리#청산) |
| `SHORT_ENTRY` | [숏](용어-정리#숏) 진입 |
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

`25%`, `100%` 같은 퍼센트 수량은 청산 action(`LONG_CLOSE`, `SHORT_CLOSE`)에서만 사용할 수 있습니다. 진입 action에서 퍼센트를 보내면 실패합니다.

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — 해외 선물 거래소(바이낸스·바이비트·OKX)에 `50000KRW`처럼 원화 수량을 보내면, GoingBot이 약 1,400원/USDT 고정 환율로 USDT 가치로 환산해 주문합니다. 청산(`_CLOSE`) 주문과 일괄 청산은 항상 [reduce-only](용어-정리#reduce-only)로 처리되고 보유 수량 범위로 자동 제한되어, 반대 포지션이 새로 생기지 않습니다.

## 8. hedgeMode 주의

거래소 계정이 one-way mode이면 전략 설정의 `Hedge Mode`를 끄세요. 거래소 계정이 [hedge mode](용어-정리#hedge-mode)이면 켜고, 롱/숏 청산이 예상대로 되는지 소액으로 확인하세요.

Pine Script 예제를 그대로 쓰면 GoingBot이 받아들이는 올바른 형식으로 전송되므로, 입문자는 위 한 가지(켜고/끄기)만 신경 쓰면 됩니다.

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — payload의 `hedgeMode`는 문자열이 아니라 true/false 불리언 값이어야 합니다. 올바른 예는 `"hedgeMode": false`, 잘못된 예는 `"hedgeMode": "false"`(따옴표로 감싼 문자열)입니다. 예제 Pine Script를 직접 고쳐서 메시지를 만들 때 이 부분을 실수하면 GoingBot이 값을 잘못 해석할 수 있으니 주의하세요.

## 9. 성공 확인

Alert를 만든 뒤 아래 순서로 확인합니다.

1. TradingView Alert Log에서 웹훅 전송 상태를 봅니다. (Alert 패널의 로그 탭에서 발송 시각과 상태를 볼 수 있습니다.)
2. GoingBot의 웹훅 로그에 수신 기록이 있는지 봅니다.
3. GoingBot의 주문 로그에 성공 또는 실패가 있는지 봅니다.
4. 거래소 앱에서 실제 주문과 포지션을 확인합니다.

GoingBot이 `200 accepted`로 응답해도 주문 성공을 뜻하는 것은 아닙니다. 웹훅을 받았고 주문 처리를 시작했다는 뜻입니다. `action`, `exchange`, `symbol`, `qty`, [API Key](용어-정리#api-key) 권한, 포지션 상태가 틀리면 접수 후 주문 로그에서 실패가 날 수 있습니다. 주문 성공 여부는 주문 로그와 거래소에서 확인해야 합니다.
