# API 키와 보안

## API 키 권한

출금 권한은 사용하지 않는 것을 권장합니다.

| 거래소 | 필요 권한 | 비활성화 권장 |
|---|---|---|
| 업비트 | 자산조회, 주문조회, 주문하기 | 출금 |
| 빗썸 | 잔액조회, 주문 | 출금 |
| 바이낸스 | Reading, Futures | 출금 |
| 바이비트 | Read-Write, Contract Orders/Positions | 출금 |
| OKX | Read, Trade, Passphrase | 출금 |

## IP 제한

거래소 API 키에는 IP 제한을 거는 것이 좋습니다. 자동매매 PC의 공인 IP가 바뀌는 환경이라면 IP 변경 시 API 키 설정도 함께 확인해야 합니다.

## 로컬 암호화

앱에서 저장한 API Key, Secret Key, OKX Passphrase, 웹훅 Secret은 OS 보안 저장소 기반으로 암호화됩니다.

설정 파일에서 아래처럼 보이면 정상입니다.

```text
enc:v1:...
```

운영 지원 시 사용자에게 암호문 자체를 보내달라고 요청하지 마세요. 필요한 경우 앱 설정 화면에서 키를 재입력하도록 안내합니다.

## 웹훅 Secret

GoingBot은 Secret이 없는 웹훅을 거부합니다.

TradingView는 커스텀 헤더를 넣기 어렵기 때문에 Pine Script 메시지 JSON의 `secret` 필드에 앱의 웹훅 Secret을 넣습니다. 직접 호출하는 클라이언트는 `X-Webhook-Secret` 헤더를 사용할 수도 있습니다.

## 로그 마스킹

웹훅 로그와 주문 로그에는 민감 값이 마스킹되어 저장됩니다. 그래도 화면 공유나 원격 지원 중에는 API 키, Secret, 웹훅 Secret이 노출되지 않도록 주의하세요.
