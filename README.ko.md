<div align="center">

<p><a href="README.md">English</a> · <b>한국어</b> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SENTINEL%20AI&fontSize=50&fontColor=00F5D4&desc=Security%20Operations%20Platform%20%C2%B7%20Architecture%20Design&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SENTINEL AI" width="100%" />

# 🛡️ Sentinel AI Platform

**실시간 로그 분석 · 위협 인텔리전스 · AI 보안 어시스턴트를 한 화면에 모으는 보안 관제 플랫폼 — 설계 문서**

<img src="https://img.shields.io/badge/상태-설계_단계-9B5DE5?style=for-the-badge&labelColor=000000" alt="Design stage" />
<img src="https://img.shields.io/badge/FastAPI-00F5D4?style=for-the-badge&logo=fastapi&logoColor=000000" alt="FastAPI" />
<img src="https://img.shields.io/badge/React_18-9B5DE5?style=for-the-badge&logo=react&logoColor=000000" alt="React" />
<img src="https://img.shields.io/badge/코드-미공개-00F5D4?style=for-the-badge&labelColor=000000" alt="Code not published" />

</div>

---

## 📌 먼저 알아두실 점

이 저장소에는 현재 **설계 문서만** 들어 있습니다. 실제 애플리케이션 코드(`backend/app`, `frontend/src`)는 아직 공개되어 있지 않습니다.

| 현재 저장소에 있는 것 | 없는 것 |
|---|---|
| `README.md` — 목표 · 아키텍처 · 기능 정의 | FastAPI 서버 코드 |
| `docs/setup.md` — Docker / 로컬 실행 가이드 | React 프론트엔드 코드 |
| `.gitignore` — Python · Node · 시크릿 제외 설정 | `docker-compose.yml`, `requirements.txt`, `package.json` |

그래서 아래의 구조와 다이어그램은 **"이렇게 만들 계획"에 대한 설계**입니다. 지금 복제해서 실행하면 동작하는 앱이 아니라, 아키텍처 설명만 나옵니다.

---

## 🎯 무엇을 만들려는가

보안 담당자가 로그·경보·위협 정보를 **한 화면**에서 보면서, 필요하면 AI에게 자연어로 물어보고, 대응은 **사람이 승인한 뒤에만** 실행되게 하는 것이 목표입니다.

| 영역 | 설계 내용 |
|---|---|
| 🔴 실시간 로그 스트리밍 | WebSocket으로 이벤트를 밀어 넣고, 수신 즉시 필터링·분류 |
| 🤖 AI 보안 어시스턴트 | 자연어 질의, 위협 설명, 코드 취약점 분석, 방어 전략 제안 |
| 📊 대시보드 | 이벤트 수집량 · 위험도 · 시스템 상태 시각화 |
| 🔍 위협 인텔리전스 | VirusTotal · AbuseIPDB · ThreatFox로 IP/URL/IOC 평판 조회 |
| 🎯 이상 행위 탐지 | 행동 기반 분석과 이벤트 상관관계로 위험 점수 산정 |
| 🔐 인증 보안 분석 | 세션 무결성, 비정상 접근 패턴 탐지 |
| ⚙️ 승인 기반 대응 | 차단 정책을 **추천**하고, 사용자가 승인해야 실행 |

---

## 🧠 설계된 아키텍처

```mermaid
flowchart TD
    subgraph CLIENT["Frontend · React 18 + Vite + TypeScript"]
        U1["Dashboard<br/>이벤트 · 위험도"]
        U2["Console<br/>실시간 로그"]
        U3["Chat<br/>AI 보안 어시스턴트"]
        U4["ThreatIntel · Alerts"]
        U5["SessionMonitor · NetworkActivity"]
    end

    subgraph API["Backend · FastAPI"]
        W["WebSocket 핸들러<br/>양방향 스트림"]
        R1["/logs"]
        R2["/analysis"]
        R3["/intelligence"]
        R4["/alerts"]
    end

    subgraph ENGINE["분석 엔진"]
        E1["detection<br/>이상 탐지"]
        E2["intelligence<br/>위협 인텔리전스"]
        E3["ai_analyzer<br/>LLM 분석"]
        E4["auth_analyzer<br/>인증 분석"]
    end

    subgraph DATA["데이터 계층"]
        D1["Redis<br/>캐시 · 메시지 큐"]
        D2["PostgreSQL<br/>분석 결과 (선택)"]
    end

    subgraph EXT["외부 서비스"]
        X1["Ollama / OpenAI 호환 LLM"]
        X2["VirusTotal"]
        X3["AbuseIPDB"]
        X4["ThreatFox"]
        X5["YARA · Sigma 룰"]
    end

    U1 --> W
    U2 --> W
    U3 --> R2
    U4 --> R3
    U5 --> R1

    W --> R1
    R1 --> E1
    R2 --> E3
    R3 --> E2
    R4 --> E1

    E1 --> E4
    E2 --> X2
    E2 --> X3
    E2 --> X4
    E3 --> X1
    E1 --> X5

    E1 --> D1
    E2 --> D1
    E3 --> D2
    D1 --> W
```

### 이벤트가 흐르는 방식 (설계)

```mermaid
sequenceDiagram
    autonumber
    participant SRC as 로그 소스
    participant API as FastAPI
    participant DET as 탐지 엔진
    participant INT as 위협 인텔
    participant AI as LLM
    participant UI as 대시보드

    SRC->>API: 로그 이벤트 수신
    API->>DET: 정규화 후 전달
    DET->>DET: 룰 매칭 · 이상 점수 계산
    DET->>INT: 의심 IP / 해시 조회
    INT-->>DET: 평판 점수
    DET->>AI: 맥락 요약 요청
    AI-->>DET: 위험도 · 설명
    DET-->>API: 경보 생성 (승인 대기)
    API-->>UI: WebSocket 으로 실시간 푸시
    Note over UI: 담당자가 내용을 확인하고 승인해야<br/>차단 정책이 실행됩니다
```

### 설계에서 정한 원칙

1. **로컬 우선** — LLM은 Ollama로 로컬에서 돌리는 것을 기본으로 하고, 외부 API는 선택지로 둡니다. 로그에 민감정보가 섞일 수 있기 때문입니다.
2. **사람이 마지막에** — 자동 차단은 하지 않습니다. 정책은 **추천**하고, 실행은 사용자 승인 뒤에만. 모든 실행은 감사 로그에 남깁니다.
3. **키는 환경변수에** — VirusTotal · AbuseIPDB · ThreatFox 키는 `.env`로만 관리하고 저장소에 넣지 않습니다.
4. **캐시로 쿼터 지키기** — 외부 인텔 API는 무료 쿼터가 작아서 Redis에 결과를 캐시하고 중복 조회를 막습니다.

---

## 🗂️ 계획된 구조

### 지금 저장소에 있는 것

```text
sentinel-ai-platform/
├── README.md             # 이 문서 (목표 · 아키텍처 · 기능 정의)
├── docs/
│   └── setup.md          # Docker / 로컬 개발 실행 가이드
├── .gitignore
└── backend/
    └── .gitignore
```

### 설계상 예정된 구조 (아직 저장소에 없음)

```text
sentinel-ai-platform/
├── backend/app/
│   ├── main.py
│   ├── api/routes/{logs,intelligence,analysis,alerts}.py
│   ├── api/websocket.py
│   ├── engines/{detection,intelligence,ai_analyzer,auth_analyzer}.py
│   ├── models/{schemas,database}.py
│   ├── services/{threat_intel,event_stream,cache}.py
│   └── config/settings.py
├── frontend/src/{components,pages,services,hooks,types}/
├── docker-compose.yml
└── requirements.txt · package.json
```

---

## 🚀 실행 가이드 (코드가 추가된 뒤)

`docs/setup.md`에 정리된 절차입니다. **현재는 실행할 코드가 없어 그대로는 동작하지 않습니다.**

```bash
# 1) 환경 설정
cp backend/.env.example backend/.env     # .env.example 도 아직 없습니다
nano backend/.env                        # API 키 입력

# 2) 컨테이너 기동
docker-compose up -d
docker-compose logs -f backend

# 3) 접속 (설계 기준 포트)
# Frontend   http://localhost:5173
# Backend    http://localhost:8000
# API Docs   http://localhost:8000/docs
```

---

## 🗺️ 로드맵

| 단계 | 내용 | 상태 |
|---|---|---|
| Phase 1 | 프로젝트 구조, FastAPI 서버, React 프론트엔드, WebSocket, 기본 대시보드 | 구조만 완료 |
| Phase 2 | 로그 스트리밍, AI 채팅, 위협 인텔, 이상 탐지, 인증 분석 | 예정 |
| Phase 3 | 자동화 대응, 포렌식 도구, 플러그인, 통계, 보고서 | 예정 |
| Phase 4 | 성능 최적화, 확장성, Kubernetes, 모니터링, CI/CD | 예정 |

---

## ⚠️ 주의

- 이 저장소는 **설계 문서**입니다. 보안 장비로 사용할 수 있는 상태가 아닙니다.
- 외부 인텔 API(VirusTotal 등)는 무료 플랜 쿼터가 작습니다. 대량 조회를 계획하고 있다면 유료 정책을 먼저 확인하세요.
- 로그에는 개인정보가 포함될 수 있습니다. 저장·보관 기간과 접근 권한을 먼저 정하는 것을 권합니다.
- `docs/setup.md`의 포트·명령은 계획 기준입니다. 실제 코드가 추가되면 이 문서와 함께 갱신해야 합니다.

---

## 📄 라이선스

이 프로젝트는 **MIT 라이선스**를 따를 예정입니다. (LICENSE 파일은 아직 저장소에 없습니다.)

---

<div align="center">

**Made with 🛡️ for Security Researchers & Developers**

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
