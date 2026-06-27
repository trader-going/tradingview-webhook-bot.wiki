# 공개 웹훅 URL 만들기

GoingBot의 기본 로컬 주소는 아래와 같습니다.

```text
http://127.0.0.1:47821/webhook
```

TradingView에서 웹훅을 보내려면 이 로컬 주소를 외부에서 접근 가능한 URL로 연결해야 합니다.

## ngrok

테스트용으로 가장 간단합니다.

```bash
ngrok http 47821
```

ngrok이 제공하는 `https://.../webhook` 형태의 주소를 TradingView Alert Webhook URL에 입력합니다.

무료 URL은 바뀔 수 있습니다. URL이 바뀌면 TradingView Alert도 수정해야 합니다.

ngrok 화면에는 보통 `/webhook`이 빠진 기본 주소가 보입니다.

```text
ngrok 화면의 Forwarding: https://abc-123.ngrok-free.app
TradingView에 넣을 URL: https://abc-123.ngrok-free.app/webhook
```

## Tailscale Funnel

개인 장비 운영에 적합합니다.

```bash
tailscale funnel --https=443 47821
```

Tailscale Funnel을 사용하면 고정 HTTPS endpoint를 만들기 쉽습니다.
Tailscale 계정에서 Funnel이 허용되어 있어야 하고, 명령 실행 후 표시되는 HTTPS 주소 뒤에 `/webhook`을 붙여 앱의 공개 웹훅 URL과 TradingView Webhook URL에 넣습니다.

## 직접 포트포워딩

직접 포트포워딩을 사용해도 됩니다.

기본 구성:

```text
외부 포트 -> 앱 실행 PC의 47821
```

필수 확인:

1. 앱 설정의 웹훅 host를 `0.0.0.0` 또는 PC의 LAN IP로 변경합니다.
2. 앱을 재시작합니다.
3. 공유기에서 외부 포트를 PC의 `47821`로 전달합니다.
4. Windows 방화벽에서 해당 포트를 허용합니다.
5. HTTPS 주소를 쓰려면 Caddy, Nginx, Cloudflare Tunnel 같은 HTTPS reverse proxy를 앞에 둡니다.

직접 포트포워딩은 공개 노출 범위가 넓어질 수 있습니다. 웹훅 Secret, IP 제한, HTTPS 구성을 함께 확인하세요.
`443` 포트를 포워딩한다고 자동으로 HTTPS가 되는 것은 아닙니다. 처음 사용자는 ngrok을 먼저 권장합니다.

## 앱 설정

공개 URL이 준비되면 앱 설정의 **공개 웹훅 URL**에 저장합니다. 상태바에서 클릭하면 TradingView에 붙여넣을 URL을 복사할 수 있습니다.

공개 URL을 만든 뒤에는 앱 설정의 **웹훅 테스트 URL**에도 같은 주소를 넣고 테스트 버튼을 눌러보세요. 이 테스트가 성공해야 TradingView에서도 도달할 가능성이 높습니다.
