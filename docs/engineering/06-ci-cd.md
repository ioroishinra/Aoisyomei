# Phase 6 CI/CD

- 最終更新: 2026-12-08

PR では速い検査だけを回す。重い処理（E2E・パイプライン・モデル学習）は `main` マージ後・夜間・手動実行に寄せる。Web だけなので macOS / Windows の runner は使わない。

## 6-1 ワークフロー構成

| ファイル | 発火条件 | 仕事 | 実行環境 |
| --- | --- | --- | --- |
| `ci.yml` | 全 PR + `main` push | Python: lint / 型 / テスト（Neo4j の統合テストを含む）、Web: lint / 型 / テスト / ビルド、契約: OpenAPI の差分 | ubuntu |
| `e2e.yml` | `main` push + 夜間 | Playwright で本番相当の環境を3経路 | ubuntu |
| `deploy-api.yml` | `main` push（`services/api`・`packages/core-py` の変更時） | API のコンテナをビルドして Cloud Run にデプロイする | ubuntu |
| （Vercel の Git 連携） | PR / `main` push | PR ごとにプレビュー、`main` で本番デプロイ。ワークフローは書かない | Vercel |
| `pipeline.yml` | 手動実行 | パイプラインを実行し、グラフを AuraDB に投入する。モデルを学習してアーティファクトとして保存する | ubuntu |
| `healthcheck.yml` | 毎日 | 本番 API の `/healthz`（Neo4j への問い合わせを含む）を呼ぶ。AuraDB Free の一時停止を防ぐ役目も兼ねる | ubuntu |
| `release.yml` | タグ `v*` | GitHub Release を作成する（リリースノートは自動生成） | ubuntu |

v1 では `ci.yml` を先に置き、ほかのワークフローは対応するコードができた週に追加する（[工程表](../README.md#工程表付録a-4-を10週に調整)）。

### staging について

AuraDB Free では DB を2つ持てない（ADR 0002）。そのため次のように運用する:

- **PR**: Vercel のプレビュー + 本番 API。グラフは読み取り専用なので、プレビューから本番 API を参照しても本番データは壊れない
- **API の変更を含む PR**: CI の統合テスト（Testcontainers の Neo4j）で検証する。本番 API へのデプロイは `main` マージ後
- **グラフデータの更新**: `pipeline.yml` が投入前にデータ検証を通し、投入前のグラフをダンプしてアーティファクトに残す（ロールバック用）

## 6-2 `ci.yml`

[.github/workflows/ci.yml](../../.github/workflows/ci.yml)。コードがまだない段階でも失敗しないよう、各ジョブは対象の設定ファイル（`pyproject.toml`・`package.json`）があるときだけ実行する。

## 6-3 matrix build

使わない（デスクトップ版がないため）。E2E のブラウザ（Chromium / WebKit）は Playwright の `projects` 設定で切り替える。

## 6-4 シークレット一覧

すべて GitHub の Environment `production` のシークレット、または OIDC で渡す。リポジトリに入れてよいものはない。

| 名前 | 用途 | 入手先 | 使うワークフロー |
| --- | --- | --- | --- |
| `GCP_WORKLOAD_IDENTITY_PROVIDER`・`GCP_SERVICE_ACCOUNT` | Cloud Run へのデプロイ（OIDC。長期キーを置かない） | Google Cloud の Workload Identity 連携 | `deploy-api.yml` |
| `NEO4J_URI`・`NEO4J_USER`・`NEO4J_PASSWORD` | 本番グラフの読み書き | AuraDB コンソール | `pipeline.yml`。API には Cloud Run の Secret Manager 経由で渡す |
| `LLM_API_KEY` | 地名の二次判定 | LLM プロバイダ | `pipeline.yml` のみ |
| `SENTRY_AUTH_TOKEN` | ソースマップの送信 | Sentry | Vercel のビルド設定 |
| `NEXT_PUBLIC_SENTRY_DSN` | エラー送信先（公開してよい値） | Sentry | Vercel の環境変数 |

API サーバーには **読み取り専用** の Neo4j ユーザーを使う。書き込み権限があるのはパイプラインだけにする。ただし AuraDB Free でロールを分けられるかは未確認で、分けられない場合は API のリポジトリ層で読み取り専用トランザクション（`execute_read`）だけを使う。

## 6-5 チェックリスト

- [ ] PR の CI が10分以内に終わる
- [ ] `concurrency` で古い実行をキャンセルしている
- [ ] uv・pnpm のキャッシュを使っている
- [ ] `permissions` を最小にしている（既定は `contents: read`。デプロイのジョブだけ `id-token: write`）
- [ ] Actions のバージョンをタグで固定している（リリース前に SHA 固定へ移す）
- [ ] 本番デプロイは `main` ブランチからだけ実行できる
- [ ] CI のコマンドとローカルの `make` のコマンドが同じ
