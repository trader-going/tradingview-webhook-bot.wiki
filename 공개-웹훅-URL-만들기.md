# 공개 웹훅 URL 만들기

GoingBot의 기본 웹훅 주소는 내 PC 안에서만 접근할 수 있습니다.

```text
http://127.0.0.1:47821/webhook
```

TradingView는 인터넷에 있는 서비스라서 이 로컬 주소로 바로 웹훅을 보낼 수 없습니다. 그래서 TradingView가 접근할 수 있는 공개 URL을 만들어야 합니다.

## 공개 URL의 완성 형태

GoingBot에 넣을 URL은 이런 형태여야 합니다.

```text
https://주소/webhook
```

중요한 점:

- 끝에 `/webhook`이 있어야 합니다.
- TradingView에서 직접 포트 번호를 붙여 쓸 때는 공식적으로 `80` 또는 `443`만 허용됩니다.
- `https://` 주소를 쓰는 것이 가장 안전합니다.
- TradingView 웹훅 Alert를 쓰려면 TradingView 계정의 2단계 인증이 필요합니다.
- TradingView 웹훅은 IPv6 주소를 지원하지 않습니다.
- TradingView 쪽에서 3초 안에 응답을 받지 못하면 요청이 실패할 수 있습니다.

처음 사용자는 ngrok부터 시작하는 것을 권장합니다.

## 방법 1. ngrok

ngrok은 내 PC의 로컬 포트를 임시 공개 HTTPS 주소로 연결해주는 도구입니다.

1. ngrok을 설치하고 로그인 설정을 마칩니다.
2. GoingBot을 실행한 상태로 둡니다.
3. 터미널에서 아래 명령을 실행합니다.

```bash
ngrok http 47821
```

4. ngrok 화면의 `Forwarding` 주소를 복사합니다.

예를 들어 ngrok 화면에 이렇게 보인다면:

```text
Forwarding  https://abc-123.ngrok-free.app -> http://localhost:47821
```

GoingBot과 TradingView에는 아래처럼 넣습니다.

```text
https://abc-123.ngrok-free.app/webhook
```

ngrok 화면에는 보통 `/webhook`이 붙어 있지 않습니다. 직접 붙여야 합니다.

주의할 점:

- 무료 ngrok 주소는 바뀔 수 있습니다.
- 주소가 바뀌면 GoingBot의 `공개 웹훅 URL`과 TradingView Alert의 Webhook URL도 다시 바꿔야 합니다.
- ngrok 창을 닫으면 공개 URL도 끊깁니다.

## 방법 2. Tailscale Funnel

Tailscale Funnel은 내 PC의 로컬 서비스를 Tailscale의 공개 HTTPS 주소로 열어주는 방식입니다.

기본 예시는 아래입니다.

```bash
tailscale funnel --https=443 47821
```

명령 실행 후 표시되는 공개 주소 뒤에 `/webhook`을 붙입니다.

```text
https://내장비명.테일넷.ts.net/webhook
```

주의할 점:

- Tailscale 계정과 장비 로그인이 필요합니다.
- Funnel을 쓸 수 있도록 계정 설정이 허용되어 있어야 합니다.
- Funnel은 공개 인터넷에 열리는 기능입니다. 켜져 있는 동안 누구나 해당 URL로 요청을 보낼 수 있으므로 웹훅 Secret을 반드시 사용해야 합니다.
- 문제가 있으면 `tailscale funnel status`로 상태를 확인하세요.

## 방법 3. 직접 포트포워딩

공유기와 방화벽을 직접 설정할 수 있다면 포트포워딩을 써도 됩니다.

기본 개념은 아래입니다.

```text
인터넷의 80 또는 443 포트 -> 내 PC의 47821 포트
```

설정 순서:

1. GoingBot 설정에서 웹훅 `호스트`를 `0.0.0.0` 또는 PC의 LAN IP로 바꿉니다.
2. GoingBot을 재시작합니다.
3. Windows 방화벽에서 GoingBot 또는 포트 `47821`을 허용합니다.
4. 공유기에서 외부 포트를 내 PC의 `47821`로 전달합니다.
5. 가능하면 Caddy, Nginx, Cloudflare Tunnel 같은 도구로 HTTPS를 구성합니다.
6. TradingView에는 `https://내도메인/webhook` 형태로 입력합니다.

`443` 포트를 포워딩한다고 자동으로 HTTPS가 되는 것은 아닙니다. HTTPS 인증서와 reverse proxy 구성이 따로 필요합니다.

공유기 설정이 익숙하지 않다면 ngrok이나 Tailscale Funnel을 먼저 쓰세요.

## GoingBot에 저장하기

공개 URL이 준비되면 앱 설정의 `공개 웹훅 URL`에 저장합니다.

예:

```text
https://abc-123.ngrok-free.app/webhook
```

저장 후 앱 하단 상태바의 웹훅 URL을 클릭하면 복사할 수 있습니다.

## 공개 URL 테스트

TradingView Alert를 만들기 전에 GoingBot에서 먼저 테스트하세요.

1. 앱 설정의 `웹훅 테스트 URL`에 공개 URL을 넣습니다.
2. 예: `https://abc-123.ngrok-free.app/webhook`
3. 웹훅 테스트 버튼을 누릅니다.
4. 앱의 웹훅 로그에 테스트 수신 내역이 남는지 확인합니다.

테스트가 실패하면 TradingView도 실패할 가능성이 높습니다. 이 경우 [[문제 해결]]의 “웹훅 로그가 비어 있음” 항목부터 보세요.

## 공식 문서

- [TradingView 웹훅 Alert 도움말](https://www.tradingview.com/support/solutions/43000529348-how-to-configure-webhook-alerts/)
- [ngrok HTTP endpoint 문서](https://ngrok.com/docs/universal-gateway/http)
- [Tailscale Funnel 문서](https://tailscale.com/docs/features/tailscale-funnel)
