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

중요한 점은 두 가지뿐입니다.

- 주소 **끝에 `/webhook`** 이 있어야 합니다.
- `http://`보다 **`https://`** 로 시작하는 주소를 쓰는 것이 가장 안전합니다.

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — TradingView 웹훅에는 몇 가지 기술적 제약이 더 있습니다. 직접 포트 번호를 붙여 쓸 때는 공식적으로 `80` 또는 `443` 포트만 허용되고, IPv6 주소는 지원하지 않으며, TradingView 쪽에서 3초 안에 응답을 받지 못하면 요청이 실패할 수 있습니다. 아래 **방법 1. ngrok**으로 만든 주소는 이 조건들을 ngrok이 알아서 맞춰 주므로 입문자는 신경 쓰지 않아도 됩니다.

처음 사용자는 **방법 1. ngrok** 부터 시작하는 것을 강력히 권장합니다. 공유기 설정이나 도메인 없이도, 무료로 몇 분 만에 공개 주소를 만들 수 있습니다.

아래 세 가지 방법이 있습니다. 하나만 골라서 따라 하면 됩니다.

- **방법 1. ngrok** — 가장 쉬움. 입문자 추천.
- **방법 2. Tailscale Funnel (고급)** — Tailscale을 이미 쓰는 분에게 적합.
- **방법 3. 직접 포트포워딩 (고급)** — 공유기/방화벽을 직접 다룰 수 있는 분에게 적합.

## 방법 1. ngrok (입문자 추천)

ngrok은 내 PC의 로컬 포트(여기서는 47821)를 임시 공개 [HTTPS](용어-정리) 주소로 연결해주는 도구입니다. 내 PC가 켜져 있고 ngrok 창이 떠 있는 동안에만 그 주소가 살아 있습니다.

전체 흐름은 이렇습니다: ngrok 가입 → 프로그램 다운로드 → authtoken 등록 → `ngrok http 47821` 실행 → 나온 주소 뒤에 `/webhook` 붙이기.

### 1단계. ngrok 무료 가입

1. 브라우저에서 [https://ngrok.com](https://ngrok.com) 에 접속합니다.
2. 오른쪽 위 **Sign up**(가입) 버튼을 누릅니다.
3. 이메일과 비밀번호를 넣거나, Google/GitHub 계정으로 가입합니다. 무료 요금제(Free)로 충분합니다. 카드 등록은 필요 없습니다.
4. 가입 후 로그인하면 ngrok 대시보드(관리 화면)가 열립니다.

### 2단계. Windows용 ngrok 다운로드

1. 로그인한 상태에서 왼쪽 메뉴의 **Setup & Installation**(또는 **Download**) 항목을 누릅니다.
2. 운영체제 선택에서 **Windows**를 고릅니다.
3. **Download for Windows** 버튼을 눌러 ZIP 파일을 내려받습니다. 파일 이름은 보통 `ngrok-v3-stable-windows-amd64.zip` 같은 형태입니다.

### 3단계. 압축 해제

1. 내려받은 ZIP 파일을 찾습니다. 보통 `다운로드` 폴더에 있습니다.
2. ZIP 파일에서 마우스 오른쪽 클릭 → **압축 풀기**(또는 "모두 압축 풀기")를 누릅니다.
3. 압축을 풀면 보통 **ZIP 파일과 같은 이름의 폴더가 새로 생기고**, 그 폴더 안에 `ngrok.exe` 파일이 들어 있습니다. (예: `다운로드\ngrok-v3-stable-windows-amd64\ngrok.exe`)
4. 그 폴더를 열어 `ngrok.exe`가 보이는지 확인하고, **탐색기 위쪽 주소창에 표시되는 폴더 경로를 확인해 두세요.** 5단계에서 이 경로로 이동합니다.

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — `ngrok.exe`를 `C:\ngrok` 같은 고정 폴더에 두고 그 폴더를 시스템 PATH에 추가하면, 어느 위치에서나 `ngrok` 명령만으로 실행할 수 있습니다. 입문자는 그냥 `ngrok.exe`가 있는 폴더에서 PowerShell을 열면 됩니다(아래 5단계 참고).

### 4단계. authtoken(인증 토큰) 등록

ngrok은 "이 컴퓨터가 내 계정 것"이라는 표시(authtoken)를 한 번 등록해야 작동합니다.

1. ngrok 대시보드 왼쪽 메뉴에서 **Your Authtoken**을 누릅니다.
2. 길게 적힌 토큰 옆의 **Copy**(복사) 버튼을 눌러 토큰을 복사합니다.
3. 잠시 그대로 두고, 아래 5단계에서 PowerShell을 연 다음 이 토큰을 붙여 넣습니다.

> 📷 **[스크린샷]** ngrok 대시보드 "Your Authtoken" 화면에서 토큰과 Copy 버튼이 보이는 모습 (토큰 값은 가려도 됩니다)

### 5단계. PowerShell(터미널)을 ngrok.exe가 있는 폴더에서 열기

PowerShell(터미널)은 반드시 **`ngrok.exe`가 들어 있는 그 폴더에서** 열어야 합니다. 가장 헷갈리지 않는 방법은 아래 **권장 방법**입니다.

**권장 방법 — 탐색기 주소창으로 그 폴더에서 바로 열기 (이 방법을 추천합니다)**

1. 3단계에서 압축을 푼 폴더(예: `다운로드\ngrok-v3-stable-windows-amd64`)를 탐색기에서 엽니다. 이 폴더 안에 `ngrok.exe`가 보여야 합니다.
2. 탐색기 위쪽 **주소창**(폴더 경로가 적힌 칸)을 마우스로 한 번 클릭합니다. 경로 글자가 파랗게 선택됩니다.
3. 그 상태에서 키보드로 `powershell`이라고 입력하고 **Enter**를 누릅니다.
4. **바로 그 폴더에서** 검은색(또는 파란색) PowerShell 창이 열립니다. 이제 따로 폴더를 이동할 필요가 없습니다.

**다른 방법 — 시작 메뉴로 열고 직접 폴더 이동하기**

1. 키보드 **Windows 키**를 누르거나 화면 왼쪽 아래 **시작** 버튼을 누릅니다.
2. 곧바로 `PowerShell`이라고 입력합니다.
3. 검색 결과에 나온 **Windows PowerShell**을 클릭해 엽니다. 검은색(또는 파란색) 창이 뜹니다. 이 창이 "터미널"입니다.
4. `ngrok.exe`가 들어 있는 폴더로 이동합니다. **3단계에서 확인한 실제 폴더 경로**를 `cd` 뒤에 그대로 적어야 합니다. 예를 들어 압축 푼 폴더가 `다운로드\ngrok-v3-stable-windows-amd64`라면 아래를 입력하고 Enter를 누릅니다.

```powershell
cd $HOME\Downloads\ngrok-v3-stable-windows-amd64
```

폴더 이름은 내려받은 ngrok 버전에 따라 다를 수 있으니, 위 예시를 그대로 쓰지 말고 **3단계에서 확인한 실제 폴더 이름**으로 바꿔 입력하세요. (`다운로드` 폴더에 `ngrok.exe`를 직접 옮겨 두었다면 `cd $HOME\Downloads`만 입력하면 됩니다.)

### 6단계. authtoken 등록 명령 실행

1. PowerShell 창에 아래를 입력합니다.

```powershell
.\ngrok.exe config add-authtoken <여기에_복사한_토큰>
```

2. 이때 **`<여기에_복사한_토큰>` 글자(꺾쇠 `<` `>` 까지 포함)를 통째로 지운 자리에**, 4단계에서 복사한 토큰만 붙여 넣습니다(마우스 오른쪽 클릭으로 붙여넣기). 꺾쇠나 안내 글자가 남아 있으면 안 됩니다. 완성된 모습은 아래처럼 토큰 값만 들어간 형태입니다.

```powershell
.\ngrok.exe config add-authtoken 2abc...실제토큰...
```

3. Enter를 누릅니다. `Authtoken saved to configuration file` 같은 성공 메시지가 보이면 등록 완료입니다. 이 등록은 한 번만 하면 됩니다.

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — 3단계 고급 노트대로 PATH에 등록했다면 앞의 `.\ngrok.exe` 대신 그냥 `ngrok` 으로 쓸 수 있습니다(예: `ngrok config add-authtoken ...`).

### 7단계. ngrok 실행하기

1. **ngrok을 실행하기 전에 GoingBot부터 켜 두세요.** 앱 창이 떠 있고, **앱 하단 상태바에 웹훅 주소(`http://127.0.0.1:47821/webhook`)가 보이면** 웹훅을 받을 준비가 된 상태입니다. ngrok 터널 자체는 GoingBot이 꺼져 있어도 뜨지만, **GoingBot이 꺼져 있으면 들어온 웹훅이 전달되지 못합니다**(이 상태에서 ngrok 주소를 브라우저로 열면 `502` 같은 오류가 보입니다). 그래서 GoingBot을 먼저 켜 두는 것이 안전합니다.
2. 같은 PowerShell 창에서 아래를 입력하고 Enter를 누릅니다.

```powershell
.\ngrok.exe http 47821
```

3. 잠시 후 ngrok 상태 화면이 나타납니다. 화면 중간에 `Forwarding` 줄이 보입니다.

```text
Forwarding   https://abc-123.ngrok-free.app -> http://localhost:47821
```

> 📷 **[스크린샷]** ngrok 실행 후 터미널에 표시되는 화면. 특히 `Forwarding` 줄과 `https://...ngrok-free.app` 주소가 보이는 부분

### 8단계. 공개 URL 완성하기 (뒤에 /webhook 붙이기)

1. `Forwarding` 줄에서 `https://`로 시작하는 주소만 복사합니다. 위 예시라면 `https://abc-123.ngrok-free.app` 입니다.
2. 그 주소 **끝에 `/webhook`을 직접 붙입니다.** ngrok 화면에는 `/webhook`이 표시되지 않으므로 반드시 손으로 붙여야 합니다.

```text
https://abc-123.ngrok-free.app/webhook
```

3. 이 완성된 주소를 GoingBot의 `공개 웹훅 URL`과 나중에 TradingView Alert의 Webhook URL에 그대로 넣습니다(저장 방법은 아래 [GoingBot에 저장하기](#goingbot에-저장하기) 참고).

> 💡 안심하세요: 위 `https://abc-123.ngrok-free.app` 주소를 **브라우저로 그냥 열면** ngrok의 파란색 경고/안내 페이지가 보일 수 있습니다. 이건 정상입니다. TradingView나 GoingBot이 보내는 웹훅은 브라우저 열람이 아니라 POST 요청이라서, 이 경고 페이지와 상관없이 정상적으로 전달됩니다.

### ngrok 사용 시 주의할 점

- ngrok이 연결되어 있는 동안에는 **PowerShell 창을 닫지 마세요.** 창을 닫으면 공개 URL도 끊깁니다.
- 웹훅을 받는 동안 **PC가 절전/최대 절전(잠자기) 모드로 들어가면 공개 URL이 끊깁니다.** 신호를 기다리는 동안에는 Windows **설정 → 시스템 → 전원**에서 절전을 꺼 두거나, PC를 깨워 두세요.
- 무료 ngrok 주소(`abc-123.ngrok-free.app`)는 ngrok을 다시 실행할 때마다 **바뀝니다.**
- 주소가 바뀌면 GoingBot의 `공개 웹훅 URL`과 TradingView Alert의 Webhook URL도 **새 주소로 다시 바꿔야** 합니다.
- 누구나 이 공개 URL을 알아내면 요청을 보낼 수 있으므로, [웹훅 Secret](용어-정리)을 반드시 설정해 두세요. GoingBot은 Secret이 맞지 않는 요청은 거부합니다.

## 방법 2. Tailscale Funnel (고급)

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — 이 방법은 [Tailscale](https://tailscale.com)이라는 VPN 도구를 이미 쓰고 있거나, 설치에 익숙한 분에게 적합합니다. 처음이라면 위 **방법 1. ngrok**을 쓰세요.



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

## 방법 3. 직접 포트포워딩 (고급)

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — 이 방법은 공유기 관리자 페이지와 Windows 방화벽 설정에 익숙한 분에게 적합합니다. HTTPS 인증서까지 직접 구성해야 안전하므로, 처음이라면 위 **방법 1. ngrok**을 권장합니다.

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
5. 가능하면 reverse proxy 도구로 HTTPS를 구성합니다(아래 고급 노트 참고).
6. TradingView에는 `https://내도메인/webhook` 형태로 입력합니다.

> 🔧 **고급 (입문자는 넘어가도 됩니다)** — `443` 포트를 포워딩한다고 자동으로 HTTPS가 되는 것은 아닙니다. HTTPS 인증서와 reverse proxy(앞단 중계 서버) 구성이 따로 필요합니다. Caddy는 도메인만 있으면 인증서를 자동 발급해 주어 가장 간단하고, Nginx는 직접 인증서(예: Let's Encrypt)를 설정해야 합니다. Cloudflare Tunnel을 쓰면 공유기 포트포워딩 없이도 HTTPS 공개 주소를 만들 수 있습니다. 어떤 방법이든 마지막에는 외부 요청이 내 PC의 `47821` 포트로 전달되도록 연결해야 합니다.

공유기 설정이 익숙하지 않다면 ngrok이나 Tailscale Funnel을 먼저 쓰세요.

## GoingBot에 저장하기

공개 URL이 준비되면 GoingBot 설정 화면을 열어 저장합니다.

1. **앱 오른쪽 위의 설정(톱니바퀴) 버튼**을 눌러 설정 창을 엽니다.
2. 설정 창의 **웹훅 서버** 영역에서 **공개 웹훅 URL** 칸을 찾습니다.
3. 그 칸에 완성된 공개 URL을 붙여넣습니다. 예: `https://abc-123.ngrok-free.app/webhook`
4. 설정 창 아래의 **저장**(또는 **저장 후 재시작**) 버튼을 눌러 저장합니다.

저장 후에는 앱 하단 상태바의 웹훅 URL을 클릭하면 그 값을 복사할 수 있습니다. 설정 화면의 각 칸에 대한 더 자세한 설명은 ([고잉봇 세팅 방법](고잉봇-세팅-방법))을 참고하세요.

## 공개 URL 테스트

TradingView Alert를 만들기 전에 GoingBot에서 먼저 테스트하세요. **이 테스트 웹훅은 실제 주문을 내지 않으므로** 안심하고 눌러도 됩니다.

1. **앱 오른쪽 위의 설정(톱니바퀴) 버튼**을 눌러 설정 창을 엽니다.
2. 설정 창의 **웹훅 테스트 URL** 칸에 공개 URL을 넣습니다. 예: `https://abc-123.ngrok-free.app/webhook`
3. 설정을 저장한 뒤, 화면 아래쪽 **웹훅 로그** 패널에 있는 **웹훅 테스트 버튼(▶)** 을 누릅니다.
4. 같은 **웹훅 로그** 패널에 **“테스트 수신”** 내역이 한 줄 새로 뜨면 성공입니다.

테스트가 실패하면(로그에 아무 줄도 새로 뜨지 않으면) TradingView도 실패할 가능성이 높습니다. 이 경우 [[문제 해결]]의 “웹훅 로그가 비어 있음” 항목부터 보세요.

> ℹ️ TradingView에서 웹훅 Alert를 만들려면 TradingView 계정의 **2단계 인증**이 켜져 있어야 합니다. 아직 켜지 않았다면 다음 단계로 넘어가기 전에 TradingView 보안 설정에서 먼저 켜 두세요.

## 공식 문서

- [TradingView 웹훅 Alert 도움말](https://www.tradingview.com/support/solutions/43000529348-how-to-configure-webhook-alerts/)
- [ngrok HTTP endpoint 문서](https://ngrok.com/docs/universal-gateway/http)
- [Tailscale Funnel 문서](https://tailscale.com/docs/features/tailscale-funnel)
