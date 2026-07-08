# MacBook 初期化前 引き継ぎメモ（2026-07-08）

このメモは、現在の MacBook を初期化・売却した後でも Mazelan (`claudia`) を復旧できるようにするための入口です。機密値は Git に残さず、変数名・保存場所・確認手順だけを記録します。

## リポジトリとブランチ

- リポジトリ: `https://github.com/soushu/mazelan.git`
- 引き継ぎブランチ: `feature/handover-macbook-reset-2026-07-08`
- 作成元: `origin/develop`
- 本番ブランチ: `main`
- ステージングブランチ: `develop`
- 今後の入口: `AGENTS.md`

このブランチは `main` に未マージです。必要なら `develop` へレビュー後に取り込み、ステージング確認後、ユーザーの明示指示がある場合だけ `main` へ進めます。

## 復旧手順

```bash
git clone https://github.com/soushu/mazelan.git claudia
cd claudia
git fetch --all --prune
git switch feature/handover-macbook-reset-2026-07-08
```

## 環境ファイル

Git に含めないもの:

- `.env`
- `.env.production`
- `frontend/.env.local`
- `frontend/.env.production`
- `node_modules/`
- `frontend/node_modules/`
- `frontend/.next/`
- `venv/`

ローカルテストで使う代表的な変数名:

- `TEST_EMAIL`
- `TEST_PASSWORD`
- `SLACK_WEBHOOK_URL`
- `SCRAPEDO_TOKEN`

値は新しい PC 側で安全な保管場所から再設定します。値を Git、チャット、スクリーンショットに残さないでください。

## 初期セットアップ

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

## デプロイ運用

- 本番: `main` push で GitHub Actions 自動デプロイ。
- ステージング: `develop` push で GitHub Actions 自動デプロイ。
- `main` へのマージはユーザーの明示指示があるまで行わない。
- 機能修正は `feature/*` から `develop` へ `--no-ff` マージ。
- ステージング確認は `https://dev.mazelan.ai`。

## 今回の整理内容

- `AGENTS.md` を追加し、今後の Codex 入口を明確化。
- ローカル Playwright 検証スクリプトと `test-screenshots/` を `.gitignore` に追加。
- `CLAUDE.md` はレガシー比較元として残すが、今後の更新先は `AGENTS.md` / `doc/`。

## 注意

未追跡だった `test-image-upload.mjs`, `test-prod-check.mjs`, `test-staging.mjs`, `test-screenshots/` は手元検証用です。共有する場合は `tests/e2e/` へ整理し、スクリーンショット出力先を Git 管理外にしてからコミットします。
