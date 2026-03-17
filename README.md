# FastAPI Alembic App

FastAPI + SQLAlchemy + Alembic による非同期 Web API テンプレート。

## 技術スタック

| パッケージ | バージョン | 用途 |
| --- | --- | --- |
| Python | 3.14 | ランタイム |
| FastAPI | 0.135+ | Web フレームワーク |
| SQLAlchemy | 2.0+ | ORM (非同期) |
| Alembic | 1.18+ | DBマイグレーション |
| asyncpg | 0.31+ | PostgreSQL ドライバ |
| Pydantic | 2.x | バリデーション / 設定管理 |
| uv | 0.10+ | パッケージ管理 |
| Poe the Poet | 0.42+ | タスクランナー |
| pre-commit | 4.5+ | Git フック管理 |

## プロジェクト構成

```text
fastapi-alembic-app/
├── app/
│   ├── api/routes/       # API エンドポイント
│   ├── core/config.py    # 環境変数・設定
│   ├── db/
│   │   ├── base.py       # DeclarativeBase
│   │   └── session.py    # 非同期セッション
│   ├── models/           # SQLAlchemy モデル
│   └── schemas/          # Pydantic スキーマ
├── alembic/              # マイグレーション
├── tests/                # テスト
├── main.py               # アプリケーションエントリポイント
├── pyproject.toml        # プロジェクト設定
└── .env                  # 環境変数 (git 管理外)
```

## セットアップ

### 前提条件

- Python 3.14+
- [uv](https://docs.astral.sh/uv/)
- PostgreSQL

### インストール

```bash
git clone <repository-url>
cd fastapi-alembic-app
uv sync
uv run pre-commit install
```

### 環境変数

`.env` ファイルを編集して DB 接続先を設定する。

```dotenv
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/app_db
DEBUG=true
```

### データベース準備

```bash
# データベース作成
createdb app_db

# マイグレーション作成・適用
uv run poe migrate:new "initial"
uv run poe migrate
```

## 開発

### サーバー起動

```bash
uv run poe dev
```

起動後、以下の URL でアクセスできる。

- API: <http://localhost:8000>
- Swagger UI: <http://localhost:8000/docs>
- ReDoc: <http://localhost:8000/redoc>

### API エンドポイント

| メソッド | パス | 説明 |
| --- | --- | --- |
| GET | `/health` | ヘルスチェック |
| GET | `/api/v1/items/` | アイテム一覧 |
| POST | `/api/v1/items/` | アイテム作成 |
| GET | `/api/v1/items/{id}` | アイテム取得 |
| DELETE | `/api/v1/items/{id}` | アイテム削除 |

## 開発コマンド (Poe the Poet)

```bash
uv run poe dev              # サーバー起動 (--reload)
uv run poe test             # テスト実行
uv run poe test:cov         # テスト + カバレッジ
uv run poe lint             # リント
uv run poe lint:fix         # リント自動修正
uv run poe format           # フォーマット
uv run poe format:check     # フォーマットチェック
uv run poe typecheck        # 型チェック
uv run poe check            # 全チェック一括実行
uv run poe fix              # フォーマット + リント自動修正
uv run poe migrate          # マイグレーション適用
uv run poe migrate:new "msg"  # マイグレーション作成
uv run poe migrate:downgrade  # 1つ前にロールバック
```

## pre-commit

Git コミット時に ruff (lint + format) と基本チェックが自動実行される。

```bash
# 手動で全ファイルに実行
uv run pre-commit run --all-files
```

## ライセンス

MIT
