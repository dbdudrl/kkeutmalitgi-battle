# 끝말잇기 대전

한국어 끝말잇기 대전 웹앱입니다. AI와 바로 대전하거나, 룰을 골라 가며 플레이할 수 있어요.

## 주요 기능

- **AI 대전** — 난이도 3단계(쉬움 · 보통 · 고수). 고수 AI는 실제 공격·루트 데이터로 수를 둡니다.
- **온라인 대전 (P2P 방)** — 별도 서버 없이 정적 배포에서도 동작합니다. `새 방 만들기`로 4자리 방 코드를 열고 **초대 링크(`?room=XXXX`)** 또는 방 코드를 친구에게 보내면, PeerJS(WebRTC)로 두 브라우저가 직접 연결되어 실시간으로 대전해요. 방장이 단어·턴·타이머를 판정하고 기권·다시하기도 지원합니다.
- **룰 4종 선택** — 구엜룰(기본), 노룰, 앞말잇기, 쿵따룰(3글자)
- **20초 누적 타이머(체스 클록)** — 켜고 끌 수 있어요 (온라인 대전은 방장이 켜고 끄기). 각 플레이어가 20초 뱅크로 시작해 자기 차례에 쓴 시간만큼만 줄어들고, 차례 도중 0초가 되면 시간 초과 패배! 유효한 단어를 내고 차례가 넘어갈 때 남은 시간이 0보다 크면 다음 차례는 최소 5초에서 시작합니다. 남은 시간은 플레이어 카드에 표시됩니다.
- **두음법칙 자동 판정** — 예: 녀 → 여, 리 → 이. 체인 타일과 다음 글자 안내에 `이름(늠)`처럼 두음법칙 적용 글자를 괄호로 표시합니다.
- **전적 기록** — 승패·최고 연승을 브라우저(localStorage)에 저장

## 룰 설명

| 룰 | 설명 |
| --- | --- |
| **구엜룰 (기본)** | 두음법칙 허용 · 2글자 이상 · 첫 턴 한방단어 매너 금지. 구엜룰 사전 **265,312단어**와 끝말잇기 엔진(engine.ikki.app)에서 내려받은 **공격 단어(773음절)** · **주요 루트 단어(86음절)** 데이터가 들어 있습니다. |
| **노룰** | 두음법칙 허용 · 2글자 이상 · 한방단어 무제한 허용! |
| **앞말잇기** | 이전 단어의 **첫 글자**로 끝나는 단어를 잇는 역방향 룰 |
| **쿵따룰** | 무조건 **3글자** 단어만 허용! (두음법칙 허용) |

## 파일 구성

- `index.html` — 게임 화면 및 로직 (단일 파일)
- `words.js` — 구엜룰 사전 265,312개 + 이끼 엔진 공격/루트 데이터 (약 2.9MB)

## 로컬에서 실행

`index.html`을 브라우저에서 열면 바로 실행됩니다. 로컬 서버로 띄우려면:

```bash
python3 -m http.server 8000
```

→ http://localhost:8000

## 배포 방법

정적 웹앱이라 아래 서비스 어디든 무료로 바로 배포할 수 있습니다.

### GitHub Pages

1. 저장소 → **Settings** → **Pages**
2. **Build and deployment** → Source: **Deploy from a branch**
3. Branch: **main**, 폴더: **/(root)** → **Save**
4. 잠시 후 `https://<아이디>.github.io/kkeutmalitgi-battle/` 로 접속

### Cloudflare Pages

1. Cloudflare 대시보드 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 이 저장소 선택
3. Framework preset: **None** / Build command: 비워 두기 / Build output directory: **/**
4. **Save and Deploy** → `https://<프로젝트>.pages.dev`

### Vercel

1. vercel.com → **Add New** → **Project** → GitHub 저장소 Import
2. Framework Preset: **Other** / Build Command: 비워 두기 / Output Directory: **.**
3. **Deploy** → `https://<프로젝트>.vercel.app`

## 참고

- AI 대전은 정적 호스팅에서 바로 동작합니다.
- **온라인 대전**은 `/api/online/state` 또는 `/api/state` Flask 서버가 있으면 그 서버 API를 사용하고, 없으면(정적 Vercel · GitHub Pages 등) 자동으로 **PeerJS WebRTC P2P 방 모드**로 전환됩니다.
  - 두 사람 모두 페이지를 열어 두고 있어야 대전이 이어져요(서버에 기록이 남지 않고 브라우저끼리 직접 연결).
  - 같은 Wi-Fi/모바일 네트워크에서 잘 되며, 일부 사내망·대칭 NAT 등에서는 WebRTC 직접 연결이 안 될 수 있어요.
  - PeerJS 라이브러리는 `https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js`에서 동적으로 불러옵니다.
