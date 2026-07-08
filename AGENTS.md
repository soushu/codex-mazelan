# Mazelan / claudia

このファイルを Codex の入口にする。`CLAUDE.md` はレガシー比較元として残っているが、今後の共有ガイド更新はこの `AGENTS.md` または `doc/` に行う。

## プロジェクト概要

- サービス名: Mazelan
- リポジトリ名: `claudia`
- 目的: AI-powered travel planning assistant
- 本番: `https://mazelan.ai`
- ステージング: `https://dev.mazelan.ai`
- フロントエンド: Next.js 14 App Router + Tailwind CSS
- バックエンド: FastAPI + SQLAlchemy + Alembic
- DB: PostgreSQL
- AI: Anthropic Claude / OpenAI GPT / Google Gemini
- インフラ: GCP Compute Engine

## ブランチ戦略

- `main`: 本番。ユーザーが明示的に指示するまでマージしない。
- `develop`: ステージング統合。
- `feature/*`: 機能・修正作業。
- マージは `--no-ff` を使い、マージコミットを残す。
- ドキュメントのみの変更でも、明示指示がある場合は専用ブランチを切る。

## 開発・確認

```bash
# Backend
pip install -r requirements.txt
alembic upgrade head
uvicorn backend.main:app --reload --port 8000

# Frontend
cd frontend
npm install
npm run dev
```

変更時の基本確認:

```bash
cd frontend
npx tsc --noEmit
```

ブラウザ確認はステージング `dev.mazelan.ai` を使う。API キーやパスワードは `.env` から読み、値をチャット・ログ・コミットに出さない。

## セキュリティ

- `.env`, `.env.production`, `frontend/.env.local`, `frontend/.env.production` は Git 管理しない。
- APIキー、Webhook、パスワード、トークンの値は出力しない。
- テストに有料 API を使う前にコード解析を優先し、呼び出し回数を最小化する。

## 関連資料

- 引き継ぎ: `doc/handover-macbook-reset-2026-07-08.md`
- 基本設計: `doc/basic-design.md`
- 詳細設計: `doc/detailed-design.md`
- チャット機能: `doc/CHAT_FEATURES.md`
