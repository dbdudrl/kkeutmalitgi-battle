# 끝말잇기 대전

한국어 끝말잇기 대전 웹앱입니다. AI와 바로 대전하거나, 룰을 골라 가며 플레이할 수 있어요.

## 주요 기능

- **AI 대전** — 난이도 3단계(쉬움 · 보통 · 고수). 고수 AI는 실제 공격·루트 데이터로 수를 둡니다.
- **룰 4종 선택** — 구엜룰(기본), 노룰, 앞말잇기, 쿵따룰(3글자)
- **20초 턴 타이머** — 켜고 끌 수 있어요
- **두음법칙 자동 판정** — 예: 녀 → 여, 리 → 이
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
- 화면의 **온라인 대전** 탭은 실시간 대전 서버(Flask, `app.py`)가 함께 실행될 때 동작합니다. 이 저장소의 정적 배포에는 서버가 포함되어 있지 않습니다.
