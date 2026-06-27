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

## Tailscale Funnel

개인 장비 운영에 적합합니다.

```bash
tailscale funnel --https=443 47821
```

Tailscale Funnel을 사용하면 고정 HTTPS endpoint를 만들기 쉽습니다.

## 직접 포트포워딩

직접 포트포워딩을 사용해도 됩니다.

기본 구성:

```text
외부 443 또는 80 -> 앱 실행 PC의 47821
```

필수 확인:

1. 앱 설정의 웹훅 host를 `0.0.0.0` 또는 PC의 LAN IP로 변경합니다.
2. 앱을 재시작합니다.
3. 공유기에서 외부 포트를 PC의 `47821`로 전달합니다.
4. Windows 방화벽에서 해당 포트를 허용합니다.
5. 가능하면 HTTPS reverse proxy를 앞에 둡니다.

직접 포트포워딩은 공개 노출 범위가 넓어질 수 있습니다. 웹훅 Secret, IP 제한, HTTPS 구성을 함께 확인하세요.

## 앱 설정

공개 URL이 준비되면 앱 설정의 **공개 웹훅 URL**에 저장합니다. 상태바에서 클릭하면 TradingView에 붙여넣을 URL을 복사할 수 있습니다.
