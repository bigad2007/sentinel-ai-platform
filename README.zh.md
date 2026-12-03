<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>中文</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SENTINEL%20AI&fontSize=50&fontColor=00F5D4&desc=%E5%AE%89%E5%85%A8%E8%BF%90%E8%90%A5%E5%B9%B3%E5%8F%B0%20%C2%B7%20%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SENTINEL AI" width="100%" />

# 🛡️ Sentinel AI Platform

**把实时日志分析、威胁情报与 AI 安全助手汇集在一屏的安全运营平台 —— 设计文档**

<img src="https://img.shields.io/badge/Status-design_stage-9B5DE5?style=for-the-badge&labelColor=000000" alt="Design stage" />
<img src="https://img.shields.io/badge/FastAPI-00F5D4?style=for-the-badge&logo=fastapi&logoColor=000000" alt="FastAPI" />
<img src="https://img.shields.io/badge/React_18-9B5DE5?style=for-the-badge&logo=react&logoColor=000000" alt="React" />
<img src="https://img.shields.io/badge/Code-not_published-00F5D4?style=for-the-badge&labelColor=000000" alt="Code not published" />

</div>

---

## 📌 先说清楚

本仓库目前**只有设计文档**。实际应用代码（`backend/app`、`frontend/src`）尚未公开。

| 仓库里有的 | 没有的 |
|---|---|
| `README.md` —— 目标 · 架构 · 功能定义 | FastAPI 服务器代码 |
| `docs/setup.md` —— Docker / 本地运行指南 | React 前端代码 |
| `.gitignore` —— Python · Node · 密钥排除设置 | `docker-compose.yml`、`requirements.txt`、`package.json` |

因此下面的结构与图示描述的是**“打算这样实现”的设计**。现在克隆运行并不会得到可用的应用，只会看到架构说明。

---

## 🎯 想做成什么

目标是让安全人员**在一屏**里查看日志、告警和威胁信息，需要时用自然语言向 AI 提问，而响应**只在人批准之后**才执行。

| 领域 | 设计内容 |
|---|---|
| 🔴 实时日志流 | 通过 WebSocket 推送事件，收到即筛选与分类 |
| 🤖 AI 安全助手 | 自然语言查询、威胁说明、代码漏洞分析、防御策略建议 |
| 📊 仪表盘 | 事件量、风险度、系统状态可视化 |
| 🔍 威胁情报 | 通过 VirusTotal · AbuseIPDB · ThreatFox 查询 IP/URL/IOC 信誉 |
| 🎯 异常行为检测 | 基于行为的分析与事件关联来给出风险评分 |
| 🔐 认证安全分析 | 会话完整性与异常访问模式检测 |
| ⚙️ 审批式响应 | **建议**封禁策略，用户批准后才执行 |

---

## 🧠 设计架构

```mermaid
flowchart TD
    subgraph CLIENT["Frontend · React 18 + Vite + TypeScript"]
        U1["Dashboard<br/>事件 · 风险"]
        U2["Console<br/>实时日志"]
        U3["Chat<br/>AI 安全助手"]
        U4["ThreatIntel · Alerts"]
        U5["SessionMonitor · NetworkActivity"]
    end

    subgraph API["Backend · FastAPI"]
        W["WebSocket 处理器<br/>双向流"]
        R1["/logs"]
        R2["/analysis"]
        R3["/intelligence"]
        R4["/alerts"]
    end

    subgraph ENGINE["分析引擎"]
        E1["detection<br/>异常检测"]
        E2["intelligence<br/>威胁情报"]
        E3["ai_analyzer<br/>LLM 分析"]
        E4["auth_analyzer<br/>认证分析"]
    end

    subgraph DATA["数据层"]
        D1["Redis<br/>缓存 · 消息队列"]
        D2["PostgreSQL<br/>分析结果（可选）"]
    end

    subgraph EXT["外部服务"]
        X1["Ollama / OpenAI 兼容 LLM"]
        X2["VirusTotal"]
        X3["AbuseIPDB"]
        X4["ThreatFox"]
        X5["YARA · Sigma 规则"]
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

### 事件如何流动（设计）

```mermaid
sequenceDiagram
    autonumber
    participant SRC as 日志来源
    participant API as FastAPI
    participant DET as 检测引擎
    participant INT as 威胁情报
    participant AI as LLM
    participant UI as 仪表盘

    SRC->>API: 收到日志事件
    API->>DET: 归一化后转交
    DET->>DET: 规则匹配 · 计算异常分
    DET->>INT: 查询可疑 IP / 哈希
    INT-->>DET: 信誉评分
    DET->>AI: 请求上下文摘要
    AI-->>DET: 风险度 · 说明
    DET-->>API: 生成告警（等待审批）
    API-->>UI: 通过 WebSocket 实时推送
    Note over UI: 负责人确认并批准之后<br/>封禁策略才会执行
```

### 设计定下的原则

1. **本地优先** —— LLM 默认用 Ollama 在本地运行，外部 API 作为选项，因为日志可能含敏感信息。
2. **最后由人** —— 不做自动封禁。只**建议**策略，执行只在用户批准之后，且每次执行都写入审计日志。
3. **密钥放环境变量** —— VirusTotal、AbuseIPDB、ThreatFox 的密钥只在 `.env` 管理，不进仓库。
4. **用缓存守住配额** —— 外部情报 API 免费额度很小，把结果缓存在 Redis 并避免重复查询。

---

## 🗂️ 计划结构

### 仓库当前内容

```text
sentinel-ai-platform/
├── README.md             # 本文档（目标 · 架构 · 功能定义）
├── docs/
│   └── setup.md          # Docker / 本地开发运行指南
├── .gitignore
└── backend/
    └── .gitignore
```

### 设计中的目标结构（尚未加入仓库）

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

## 🚀 运行指南（代码加入之后）

这是 `docs/setup.md` 中整理的步骤。**目前没有可运行的代码，照此操作不会生效。**

```bash
# 1) 环境设置
cp backend/.env.example backend/.env     # .env.example 也还不存在
nano backend/.env                        # 填入 API 密钥

# 2) 启动容器
docker-compose up -d
docker-compose logs -f backend

# 3) 访问（设计端口）
# Frontend   http://localhost:5173
# Backend    http://localhost:8000
# API Docs   http://localhost:8000/docs
```

---

## 🗺️ 路线图

| 阶段 | 内容 | 状态 |
|---|---|---|
| Phase 1 | 项目结构、FastAPI 服务器、React 前端、WebSocket、基础仪表盘 | 仅结构完成 |
| Phase 2 | 日志流、AI 对话、威胁情报、异常检测、认证分析 | 计划中 |
| Phase 3 | 自动化响应、取证工具、插件、统计、报告 | 计划中 |
| Phase 4 | 性能优化、扩展性、Kubernetes、监控、CI/CD | 计划中 |

---

## ⚠️ 注意

- 本仓库是**设计文档**，还不足以作为安全设备使用。
- 外部情报 API（VirusTotal 等）免费额度很小。若有大量查询计划，请先确认付费条款。
- 日志可能包含个人信息。建议先确定保存期限与访问权限。
- `docs/setup.md` 里的端口和命令是规划值，实际代码加入后需要连同本文档一起更新。

---

## 📄 许可

本项目计划采用 **MIT 许可**。（仓库里目前还没有 LICENSE 文件。）

---

<div align="center">

**Made with 🛡️ for Security Researchers & Developers**

### 🔗 作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
