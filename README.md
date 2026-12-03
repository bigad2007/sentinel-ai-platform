<div align="center">

<p><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SENTINEL%20AI&fontSize=50&fontColor=00F5D4&desc=Security%20Operations%20Platform%20%C2%B7%20Architecture%20Design&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SENTINEL AI" width="100%" />

# 🛡️ Sentinel AI Platform

**A design for a security operations platform that puts live log analysis, threat intelligence and an AI security assistant on one screen**

<img src="https://img.shields.io/badge/Status-design_stage-9B5DE5?style=for-the-badge&labelColor=000000" alt="Design stage" />
<img src="https://img.shields.io/badge/FastAPI-00F5D4?style=for-the-badge&logo=fastapi&logoColor=000000" alt="FastAPI" />
<img src="https://img.shields.io/badge/React_18-9B5DE5?style=for-the-badge&logo=react&logoColor=000000" alt="React" />
<img src="https://img.shields.io/badge/Code-not_published-00F5D4?style=for-the-badge&labelColor=000000" alt="Code not published" />

</div>

---

## 📌 Before anything else

This repository currently holds **design documents only**. The application code (`backend/app`, `frontend/src`) is not published yet.

| In the repository | Not in the repository |
|---|---|
| `README.md` — goals, architecture, feature definition | FastAPI server code |
| `docs/setup.md` — Docker / local run guide | React frontend code |
| `.gitignore` — Python, Node and secret exclusions | `docker-compose.yml`, `requirements.txt`, `package.json` |

So the structure and diagrams below describe **how it will be built**. Cloning and running it today gives you architecture notes, not a working app.

---

## 🎯 What it aims to be

The goal is for a security analyst to see logs, alerts and threat data **on one screen**, ask the AI questions in natural language when needed, and have any response run **only after a person approves it**.

| Area | Design |
|---|---|
| 🔴 Live log streaming | Push events over WebSocket and filter and classify them on arrival |
| 🤖 AI security assistant | Natural-language queries, threat explanation, code vulnerability analysis, defence strategy suggestions |
| 📊 Dashboard | Visualise event volume, risk level and system health |
| 🔍 Threat intelligence | Reputation lookups for IPs, URLs and IOCs through VirusTotal · AbuseIPDB · ThreatFox |
| 🎯 Anomaly detection | Behaviour-based analysis and event correlation to score risk |
| 🔐 Authentication analysis | Session integrity and abnormal access patterns |
| ⚙️ Approval-based response | **Recommend** blocking policies; run them only once the user approves |

---

## 🧠 The designed architecture

```mermaid
flowchart TD
    subgraph CLIENT["Frontend · React 18 + Vite + TypeScript"]
        U1["Dashboard<br/>events · risk"]
        U2["Console<br/>live logs"]
        U3["Chat<br/>AI security assistant"]
        U4["ThreatIntel · Alerts"]
        U5["SessionMonitor · NetworkActivity"]
    end

    subgraph API["Backend · FastAPI"]
        W["WebSocket handler<br/>bidirectional stream"]
        R1["/logs"]
        R2["/analysis"]
        R3["/intelligence"]
        R4["/alerts"]
    end

    subgraph ENGINE["Analysis engines"]
        E1["detection<br/>anomaly detection"]
        E2["intelligence<br/>threat intel"]
        E3["ai_analyzer<br/>LLM analysis"]
        E4["auth_analyzer<br/>auth analysis"]
    end

    subgraph DATA["Data layer"]
        D1["Redis<br/>cache · message queue"]
        D2["PostgreSQL<br/>analysis results (optional)"]
    end

    subgraph EXT["External services"]
        X1["Ollama / OpenAI-compatible LLM"]
        X2["VirusTotal"]
        X3["AbuseIPDB"]
        X4["ThreatFox"]
        X5["YARA · Sigma rules"]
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

### How an event flows (design)

```mermaid
sequenceDiagram
    autonumber
    participant SRC as Log source
    participant API as FastAPI
    participant DET as Detection engine
    participant INT as Threat intel
    participant AI as LLM
    participant UI as Dashboard

    SRC->>API: log event arrives
    API->>DET: normalise and hand over
    DET->>DET: rule matching · anomaly score
    DET->>INT: look up suspicious IP / hash
    INT-->>DET: reputation score
    DET->>AI: request a context summary
    AI-->>DET: risk level · explanation
    DET-->>API: alert created (awaiting approval)
    API-->>UI: real-time push over WebSocket
    Note over UI: An analyst reviews it and approves<br/>before any blocking policy runs
```

### Principles set in the design

1. **Local first** — the LLM runs locally through Ollama by default, with external APIs as an option, because logs can contain sensitive data.
2. **A human last** — nothing blocks automatically. Policies are **recommended**, execution happens only after user approval, and every execution goes to an audit log.
3. **Keys in environment variables** — VirusTotal, AbuseIPDB and ThreatFox keys live only in `.env` and never in the repository.
4. **Caching to protect quotas** — external intel APIs have small free quotas, so results are cached in Redis and duplicate lookups are avoided.

---

## 🗂️ Planned structure

### What is in the repository now

```text
sentinel-ai-platform/
├── README.md             # this document (goals · architecture · features)
├── docs/
│   └── setup.md          # Docker / local development guide
├── .gitignore
└── backend/
    └── .gitignore
```

### The structure the design calls for (not yet in the repository)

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

## 🚀 Run guide (once the code exists)

The procedure from `docs/setup.md`. **There is no runnable code yet, so this does not work as written.**

```bash
# 1) environment
cp backend/.env.example backend/.env     # .env.example does not exist yet either
nano backend/.env                        # enter API keys

# 2) start the containers
docker-compose up -d
docker-compose logs -f backend

# 3) connect (ports from the design)
# Frontend   http://localhost:5173
# Backend    http://localhost:8000
# API Docs   http://localhost:8000/docs
```

---

## 🗺️ Roadmap

| Phase | Content | Status |
|---|---|---|
| Phase 1 | Project structure, FastAPI server, React frontend, WebSocket, basic dashboard | structure only |
| Phase 2 | Log streaming, AI chat, threat intel, anomaly detection, auth analysis | planned |
| Phase 3 | Automated response, forensics tools, plugins, statistics, reports | planned |
| Phase 4 | Performance tuning, scalability, Kubernetes, monitoring, CI/CD | planned |

---

## ⚠️ Cautions

- This repository is a **design document**. It is not in a state that can serve as security equipment.
- External intel APIs (VirusTotal and others) have small free-plan quotas. Check the paid terms first if you plan bulk lookups.
- Logs can contain personal data. Decide retention periods and access rights before anything else.
- The ports and commands in `docs/setup.md` are planning values. They have to be updated together with the code once it is added.

---

## 📄 Licence

This project is intended to follow the **MIT licence**. (There is no LICENSE file in the repository yet.)

---

<div align="center">

**Made with 🛡️ for Security Researchers & Developers**

### 🔗 Built by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
