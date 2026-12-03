<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=SENTINEL%20AI&fontSize=50&fontColor=00F5D4&desc=%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E9%81%8B%E7%94%A8%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%20%C2%B7%20%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%E8%A8%AD%E8%A8%88&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="SENTINEL AI" width="100%" />

# 🛡️ Sentinel AI Platform

**リアルタイムのログ分析 · 脅威インテリジェンス · AI セキュリティアシスタントを1画面に集めるセキュリティ運用プラットフォーム — 設計資料**

<img src="https://img.shields.io/badge/Status-design_stage-9B5DE5?style=for-the-badge&labelColor=000000" alt="Design stage" />
<img src="https://img.shields.io/badge/FastAPI-00F5D4?style=for-the-badge&logo=fastapi&logoColor=000000" alt="FastAPI" />
<img src="https://img.shields.io/badge/React_18-9B5DE5?style=for-the-badge&logo=react&logoColor=000000" alt="React" />
<img src="https://img.shields.io/badge/Code-not_published-00F5D4?style=for-the-badge&labelColor=000000" alt="Code not published" />

</div>

---

## 📌 最初にお伝えすること

このリポジトリには現在**設計資料だけ**が入っています。実際のアプリケーションコード (`backend/app`, `frontend/src`) はまだ公開されていません。

| リポジトリにあるもの | ないもの |
|---|---|
| `README.md` — 目標 · アーキテクチャ · 機能定義 | FastAPI サーバーコード |
| `docs/setup.md` — Docker / ローカル実行ガイド | React フロントエンドコード |
| `.gitignore` — Python · Node · シークレット除外設定 | `docker-compose.yml`, `requirements.txt`, `package.json` |

そのため、以下の構成と図は**「こう作る予定」の設計**です。今複製して実行しても動くアプリではなく、アーキテクチャの説明だけが出てきます。

---

## 🎯 何を作ろうとしているか

セキュリティ担当者がログ・アラート・脅威情報を**1画面**で見ながら、必要なら AI に自然言語で尋ね、対応は**人が承認した後にだけ**実行されることを目指しています。

| 領域 | 設計内容 |
|---|---|
| 🔴 リアルタイムログストリーミング | WebSocket でイベントを流し込み、受信と同時に絞り込み・分類 |
| 🤖 AI セキュリティアシスタント | 自然言語の問い合わせ、脅威の説明、コードの脆弱性分析、防御戦略の提案 |
| 📊 ダッシュボード | イベント収集量 · リスク度 · システム状態の可視化 |
| 🔍 脅威インテリジェンス | VirusTotal · AbuseIPDB · ThreatFox で IP/URL/IOC の評価を照会 |
| 🎯 異常行動検知 | 振る舞いベースの分析とイベント相関でリスクスコアを算出 |
| 🔐 認証セキュリティ分析 | セッションの整合性、異常なアクセスパターンの検知 |
| ⚙️ 承認ベースの対応 | 遮断ポリシーを**提案**し、ユーザーが承認してから実行 |

---

## 🧠 設計されたアーキテクチャ

```mermaid
flowchart TD
    subgraph CLIENT["Frontend · React 18 + Vite + TypeScript"]
        U1["Dashboard<br/>イベント · リスク"]
        U2["Console<br/>リアルタイムログ"]
        U3["Chat<br/>AI セキュリティアシスタント"]
        U4["ThreatIntel · Alerts"]
        U5["SessionMonitor · NetworkActivity"]
    end

    subgraph API["Backend · FastAPI"]
        W["WebSocket ハンドラー<br/>双方向ストリーム"]
        R1["/logs"]
        R2["/analysis"]
        R3["/intelligence"]
        R4["/alerts"]
    end

    subgraph ENGINE["分析エンジン"]
        E1["detection<br/>異常検知"]
        E2["intelligence<br/>脅威インテリジェンス"]
        E3["ai_analyzer<br/>LLM 分析"]
        E4["auth_analyzer<br/>認証分析"]
    end

    subgraph DATA["データ層"]
        D1["Redis<br/>キャッシュ · メッセージキュー"]
        D2["PostgreSQL<br/>分析結果 (任意)"]
    end

    subgraph EXT["外部サービス"]
        X1["Ollama / OpenAI 互換 LLM"]
        X2["VirusTotal"]
        X3["AbuseIPDB"]
        X4["ThreatFox"]
        X5["YARA · Sigma ルール"]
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

### イベントの流れ方 (設計)

```mermaid
sequenceDiagram
    autonumber
    participant SRC as ログソース
    participant API as FastAPI
    participant DET as 検知エンジン
    participant INT as 脅威インテリ
    participant AI as LLM
    participant UI as ダッシュボード

    SRC->>API: ログイベントを受信
    API->>DET: 正規化して渡す
    DET->>DET: ルール照合 · 異常スコア算出
    DET->>INT: 疑わしい IP / ハッシュを照会
    INT-->>DET: 評価スコア
    DET->>AI: 文脈の要約を依頼
    AI-->>DET: リスク度 · 説明
    DET-->>API: アラート生成 (承認待ち)
    API-->>UI: WebSocket でリアルタイム配信
    Note over UI: 担当者が内容を確認して承認してから<br/>遮断ポリシーが実行されます
```

### 設計で決めた原則

1. **ローカル優先** — LLM は Ollama でローカルに動かすのを既定とし、外部 API は選択肢に置きます。ログに機密情報が混ざり得るためです。
2. **最後は人** — 自動遮断はしません。ポリシーは**提案**し、実行はユーザーの承認後のみ。すべての実行は監査ログに残します。
3. **キーは環境変数に** — VirusTotal · AbuseIPDB · ThreatFox のキーは `.env` だけで管理し、リポジトリに入れません。
4. **キャッシュでクォータを守る** — 外部インテリ API は無料枠が小さいため、結果を Redis にキャッシュして重複照会を防ぎます。

---

## 🗂️ 計画された構成

### 現在リポジトリにあるもの

```text
sentinel-ai-platform/
├── README.md             # この文書 (目標 · アーキテクチャ · 機能定義)
├── docs/
│   └── setup.md          # Docker / ローカル開発の実行ガイド
├── .gitignore
└── backend/
    └── .gitignore
```

### 設計上の予定構成 (まだリポジトリにない)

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

## 🚀 実行ガイド (コードが追加された後)

`docs/setup.md` にまとめた手順です。**現在は実行するコードがないため、そのままでは動きません。**

```bash
# 1) 環境設定
cp backend/.env.example backend/.env     # .env.example もまだありません
nano backend/.env                        # API キーを入力

# 2) コンテナ起動
docker-compose up -d
docker-compose logs -f backend

# 3) 接続 (設計上のポート)
# Frontend   http://localhost:5173
# Backend    http://localhost:8000
# API Docs   http://localhost:8000/docs
```

---

## 🗺️ ロードマップ

| 段階 | 内容 | 状態 |
|---|---|---|
| Phase 1 | プロジェクト構成、FastAPI サーバー、React フロントエンド、WebSocket、基本ダッシュボード | 構成のみ完了 |
| Phase 2 | ログストリーミング、AI チャット、脅威インテリ、異常検知、認証分析 | 予定 |
| Phase 3 | 自動化対応、フォレンジックツール、プラグイン、統計、レポート | 予定 |
| Phase 4 | パフォーマンス最適化、拡張性、Kubernetes、モニタリング、CI/CD | 予定 |

---

## ⚠️ 注意

- このリポジトリは**設計資料**です。セキュリティ装置として使える状態ではありません。
- 外部インテリ API (VirusTotal など) は無料プランのクォータが小さいです。大量照会を計画しているなら、先に有償の条件を確認してください。
- ログには個人情報が含まれることがあります。保存・保管期間とアクセス権限を先に決めることを勧めます。
- `docs/setup.md` のポートとコマンドは計画値です。実際のコードが追加されたら、この文書と合わせて更新する必要があります。

---

## 📄 ライセンス

このプロジェクトは **MIT ライセンス**に従う予定です。(LICENSE ファイルはまだリポジトリにありません。)

---

<div align="center">

**Made with 🛡️ for Security Researchers & Developers**

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
