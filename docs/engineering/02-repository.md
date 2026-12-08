# Phase 2 リポジトリ設計

- 最終更新: 2026-12-08

## 2-1 monorepo か polyrepo か

選択: **monorepo**
理由: 特徴量抽出を学習時と推論時で共有し、API の型を Web と共有するため（ADR 0003）。

## 2-2 ディレクトリ構成

```
Aoisyomei/
  apps/
    web/                   # Next.js（PWA）。検索・グラフ・地図・文体診断の UI
  services/
    api/                   # FastAPI。グラフ問い合わせと文体診断の推論
    pipeline/              # バッチ処理: 取得 → 清浄化 → NER → ジオコーディング → 特徴量 → 学習 → グラフ投入
  packages/
    core-py/               # 共有 Python: ドメインモデル、テキスト正規化、特徴量抽出
    api-client/            # OpenAPI から自動生成した TypeScript の型とクライアント
    config/                # Biome / tsconfig の共有設定
  graph/
    schema/                # Neo4j の制約・インデックス定義（Cypher）。番号付きで順に適用
    seed/                  # テストと開発用の小さなグラフデータ
  data/                    # パイプラインの入出力（.gitignore 対象。curated/ の手動 CSV だけコミット）
    curated/               # 人手で整備した CSV（作家関係の補完、旧地名の対照表）
  docs/
    product/               # Phase 0
    adr/                   # 意思決定記録
    engineering/           # Phase 1〜8 の方針
    release/               # リリースチェックリスト
    runbook/               # 障害時の手順書
    spikes/                # 試作の記録
  .github/
    workflows/
    ISSUE_TEMPLATE/
    PULL_REQUEST_TEMPLATE.md
    CODEOWNERS
    dependabot.yml
  docker-compose.yml       # ローカルの Neo4j
  README.md
  CONTRIBUTING.md
```

テンプレートの `services/db/` は、DB が Neo4j であるため `graph/` に置き換えた。テンプレートの `apps/desktop`・`apps/ios`・`apps/android` と `packages/ui` は作らない（ADR 0001。UI が Web の1種類だけのため）。

### データの置き場所の規則

| 種類 | 置き場所 | コミットするか |
| --- | --- | --- |
| 青空文庫の原文 | `data/raw/` | しない（パイプラインで取得する） |
| 中間生成物 | `data/interim/` | しない |
| 人手で整備した CSV | `data/curated/` | **する**（出典の列を必須にする） |
| 学習済みモデル | `services/api/models/` | しない（パイプラインが生成し、API イメージのビルド時に取り込む） |
| テスト用の小さなデータ | `packages/core-py/tests/fixtures/`・`graph/seed/` | する |

## 2-2a 依存の向きの規則

```
apps/web          → packages/api-client, packages/config
services/api      → packages/core-py
services/pipeline → packages/core-py
packages/*        → （何にも依存しない）
```

- `packages/core-py` は Neo4j・FastAPI・ファイル入出力に依存しない（純粋な関数とデータ型だけを置く）
- `services/api` と `services/pipeline` は互いに import しない
- CI で検査する: TypeScript は dependency-cruiser、Python は import-linter

## 2-3 ツールチェーン

| 役割 | 本プロジェクトの選択 |
| --- | --- |
| パッケージマネージャ | pnpm（TS）、uv（Python） |
| monorepo 管理 | pnpm workspaces、uv workspace。Turborepo は使わない（ADR 0003） |
| 言語とバージョン | TypeScript 5.x / Node.js 24 LTS / Python 3.12 |
| Lint / Format | Biome（TS）、Ruff（Python） |
| 型チェック | `tsc --noEmit`、mypy（strict） |
| API スキーマ | OpenAPI（FastAPI が生成）→ openapi-typescript で型を生成 |
| DB とマイグレーション | Neo4j。`graph/schema/NNNN-*.cypher` を番号順に適用する自作スクリプト |
| バージョン固定 | `pnpm-lock.yaml`・`uv.lock` をコミット、`.nvmrc`・`.python-version` |
| タスク実行 | ルートの `Makefile`（`make setup` / `make dev` / `make test` などに統一） |

## 2-4 リポジトリ初期化チェックリスト

- [x] `README.md` に「セットアップ手順」「起動コマンド」「ディレクトリの意味」を書いた（起動コマンドは実装後に確定）
- [ ] `git clone` から起動までが3コマンド以内で済む（目標: `make setup` → `make dev`。実装後に確認）
- [x] `.gitignore` にビルド成果物・`.env`・証明書・`node_modules`・`data/raw` を入れた
- [x] `.env.example` を置いた。実際の `.env` はコミットしない
- [ ] lockfile をコミットした（← 依存を入れた時点で）
- [x] 言語バージョンをファイルで固定した（`.nvmrc`・`.python-version`）
- [x] `docs/adr/` に Phase 1 の決定を記録した（0001〜0004）
- [x] LICENSE を決めた（コードは MIT。データは各出典のライセンスに従い、README に明記した）
