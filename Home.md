# GoingBot Wiki

GoingBot은 TradingView Alert 웹훅을 받아 거래소 주문을 실행하는 데스크톱 앱입니다.

이 위키는 처음 자동매매 봇을 써보는 사람을 기준으로 작성했습니다. 아래 순서대로 진행하면 설치부터 첫 테스트까지 확인할 수 있습니다.

처음 끝까지 한 번 따라가는 데 보통 **30~60분**쯤 걸립니다. 앱부터 [공개 웹훅 URL](공개-웹훅-URL-만들기)을 만드는 도구까지 **전부 무료**로 할 수 있어서, 시작하는 데 결제는 필요하지 않습니다. (실제 주문에 쓸 거래소 입금만 본인 판단으로 준비하면 됩니다.)

중간에 막히거나 화면이 설명과 다르게 보이면, 혼자 헤매지 말고 [[문제 해결]] 페이지에서 증상별로 찾아보세요. 대부분의 처음 겪는 오류는 거기에 정리돼 있습니다.

> 안심하세요: 아래 과정에는 "테스트 웹훅"이 들어 있습니다. 테스트 웹훅은 **실제 주문을 내지 않으니** 연결만 확인하고 싶을 때 마음 편히 눌러도 됩니다.

## 처음이면 이 순서대로

1. [[설치와 업데이트]]에서 앱을 설치합니다.
2. [[용어 정리]]를 먼저 훑어봅니다. 웹훅, Secret, 공개 URL 같은 단어를 모르면 뒤에서 막힙니다.
3. [[API 키와 보안]]을 보고 거래소 API 키를 준비합니다.
4. [[고잉봇 세팅 방법]]을 따라 앱 설정을 저장합니다.
5. [[공개 웹훅 URL 만들기]]에서 TradingView가 접근할 수 있는 URL을 만듭니다.
6. [[TradingView 웹훅 설정]]을 따라 Alert를 만듭니다.
7. [[실거래 전 체크리스트]]를 통과한 뒤 아주 작은 금액으로 실거래 테스트를 합니다.
8. 막히면 [[문제 해결]]에서 증상별로 확인합니다.

## 꼭 기억할 것

- 현재 공개 다운로드는 Windows용입니다. macOS는 준비 중입니다.
- 처음 설치는 `GoingBot-Setup-x.y.z.exe`를 권장합니다. `Portable` 파일은 설치 없이 실행할 때만 씁니다.
- 웹훅 Secret은 필수입니다. 없으면 GoingBot이 웹훅을 받지 않습니다.
- TradingView Alert의 Message에는 아래 한 줄만 넣습니다.

```text
{{strategy.order.alert_message}}
```

- 공개 웹훅 URL은 반드시 `/webhook`으로 끝나야 합니다.
- 예제 Pine Script는 연결 테스트용입니다. 그대로 실거래에 연결하면 반복 주문이 날 수 있습니다.
- 첫 실거래는 반드시 최소 주문 금액이나 소액으로 확인하세요.

## 문서 목록

- [[설치와 업데이트]]
- [[고잉봇 세팅 방법]]
- [[API 키와 보안]]
- [[공개 웹훅 URL 만들기]]
- [[TradingView 웹훅 설정]]
- [[실거래 전 체크리스트]]
- [[문제 해결]]
- [[용어 정리]]

## 빠른 링크

- [최신 버전 다운로드](https://github.com/trader-going/tradingview-webhook-bot/releases/latest)
- [Pine Script 예제](https://github.com/trader-going/tradingview-webhook-bot/blob/main/example.pinescript)
- [고잉봇 커뮤니티](https://open.kakao.com/o/g6UiEPei)

## 공식 문서

- [TradingView 웹훅 Alert 도움말](https://www.tradingview.com/support/solutions/43000529348-how-to-configure-webhook-alerts/)
- [ngrok HTTP endpoint 문서](https://ngrok.com/docs/universal-gateway/http)
- [Tailscale Funnel 문서](https://tailscale.com/docs/features/tailscale-funnel)
