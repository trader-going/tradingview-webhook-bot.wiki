# API 키와 보안

API 키는 GoingBot이 내 거래소 계정에 대신 주문을 넣기 위해 쓰는 열쇠입니다. 자동매매에서는 매우 중요하므로 처음부터 권한을 작게 잡아야 합니다.

## API 키란?

거래소 API 키는 보통 두 값으로 나뉩니다.

- API Key: 아이디처럼 쓰이는 값
- Secret Key: 비밀번호처럼 쓰이는 값

OKX는 추가로 Passphrase가 필요합니다.

이 값들은 절대 다른 사람에게 보내지 마세요. 화면 공유를 할 때도 보이지 않게 해야 합니다.

## 권장 권한

**출금 권한은 절대 켜지 마세요.** GoingBot은 주문을 위해 출금 권한이 필요하지 않습니다.

| 거래소 | 필요한 권한 | 켜지 않는 권한 |
|---|---|---|
| 업비트 | 자산조회, 주문조회, 주문하기 | 출금 |
| 빗썸 | 잔액조회, 주문 | 출금 |
| 바이낸스 | Reading, Futures | 출금 |
| 바이비트 | Read-Write, Contract Orders/Positions | 출금 |
| OKX | Read, Trade, Passphrase | 출금 |

거래소 화면의 권한 이름은 조금씩 바뀔 수 있습니다. 핵심은 “잔고 조회 + 주문”만 허용하고 “출금”은 끄는 것입니다.

## IP 제한

가능하면 거래소 API 키에 IP 제한을 거세요.

IP 제한은 “이 IP에서 오는 요청만 API 키를 사용할 수 있다”는 설정입니다. 자동매매 PC의 공인 IP가 고정되어 있다면 보안에 도움이 됩니다.

주의할 점:

- 거래소 API 키의 IP 제한에는 TradingView IP가 아니라 GoingBot이 실행되는 PC의 공인 IP를 등록합니다.
- 집 인터넷 공인 IP가 바뀌면 거래소 API 키의 IP 제한도 다시 바꿔야 합니다.
- ngrok이나 Tailscale Funnel을 쓴다고 해서 거래소 API 요청 IP가 ngrok/Tailscale IP로 바뀌는 것은 아닙니다. 거래소 주문 요청은 GoingBot이 실행 중인 PC에서 나갑니다.
- 앱 상단의 `IP` 표시는 현재 PC의 공인 IP를 확인하는 데 도움이 됩니다.

공인 IP가 자주 바뀌는 환경이면 처음에는 IP 제한 때문에 주문이 실패할 수 있습니다. 주문 실패가 나면 거래소 API 키의 IP 제한부터 확인하세요.

## 웹훅 Secret

웹훅 Secret은 TradingView 웹훅이 진짜 내가 설정한 Alert에서 온 것인지 확인하는 값입니다.

GoingBot은 Secret이 없는 실거래 웹훅을 받지 않습니다.

| 상황 | 결과 |
|---|---|
| 앱에 Secret이 비어 있음 | `503` |
| TradingView가 Secret을 안 보냄 | `401 Invalid webhook secret` |
| TradingView의 Secret이 앱과 다름 | `401 Invalid webhook secret` |

TradingView Alert에서는 보통 HTTP 헤더를 직접 넣기 어렵습니다. 그래서 예제 Pine Script가 JSON 본문 안에 `secret` 값을 넣어 보냅니다.

앱의 테스트 웹훅 버튼은 `X-Webhook-Secret` 헤더로 Secret을 보냅니다. 둘 다 정상 방식입니다.

직접 프로그램을 만들어 호출하는 경우 `X-Webhook-Secret` 헤더와 JSON 본문의 `secret`을 둘 다 넣지 마세요. 둘 다 있으면 헤더 값이 먼저 검사되므로, 헤더가 틀리면 본문 `secret`이 맞아도 실패합니다.

## IP 화이트리스트

GoingBot은 웹훅을 보낸 IP도 확인합니다.

이 기능은 거래소 API IP 제한과 다릅니다. 거래소 API IP 제한은 “GoingBot이 거래소로 주문을 보낼 때”의 IP를 제한하고, GoingBot의 IP 화이트리스트는 “TradingView나 터널이 GoingBot으로 웹훅을 보낼 때”의 IP를 제한합니다.

자동 허용되는 IP:

- TradingView 공식 웹훅 IP: `52.89.214.238`, `34.212.75.30`, `54.218.53.128`, `52.32.178.7`
- 내 PC 로컬 테스트 주소

직접 추가해야 할 수 있는 IP:

- 같은 집이나 회사 네트워크의 다른 PC에서 테스트하는 경우
- 직접 만든 서버에서 GoingBot으로 웹훅을 보내는 경우
- 프록시나 별도 서버를 거쳐 웹훅을 보내는 경우

IP가 허용되지 않으면 `403 Access denied`가 나옵니다.

사용자 추가 IP는 단일 IP 기준으로 등록하세요. `192.168.0.0/24` 같은 CIDR 범위를 그대로 넣는 방식으로 생각하면 헷갈릴 수 있습니다.

## 로컬 암호화

GoingBot은 저장된 API Key, Secret Key, OKX Passphrase, 웹훅 Secret을 OS 보안 저장소 기반으로 암호화합니다.

설정 파일에서 아래처럼 보이면 정상입니다.

```text
enc:v1:...
```

이 값을 직접 수정하지 마세요. 키를 바꾸려면 앱 설정 화면에서 다시 입력하고 저장하세요.

## 처음 사용자의 안전 원칙

- 출금 권한은 켜지 않습니다.
- API 키와 Secret을 채팅방이나 메신저에 보내지 않습니다.
- 화면 공유 전에는 `키 표시`가 꺼져 있는지 확인합니다.
- 처음 주문은 최소 금액이나 아주 작은 금액으로만 합니다.
- 주문 로그와 거래소 주문 내역을 둘 다 확인합니다.
- 예제 전략을 그대로 실거래에 쓰지 않습니다.
