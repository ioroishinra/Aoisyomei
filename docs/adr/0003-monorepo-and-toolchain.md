# 0003. リポジトリ構成とツールチェーン: Python と TypeScript の monorepo

- 日付: 2026-12-08
- 状態: Accepted
- 決定者: 開発者本人

## 文脈

- 構成要素は4つ: データパイプライン（Python）、API（Python）、Web フロント（TypeScript）、共有ドメインロジック
- **文体診断では、学習時と推論時に同じ特徴量抽出を使わなければならない**。別々に実装すると、学習時と推論時で特徴量がずれ（training-serving skew）、精度が黙って落ちる
- API の型と Web の型がずれると、「API を直したのにフロントが壊れた」が起きる
- 開発者は1人で、ツールの設定と保守に時間をかけられない

## 決定

1. **monorepo** にする。`apps/`（Web）、`services/`（API とパイプライン）、`packages/`（共有コード）に分ける
2. 特徴量抽出・テキスト正規化・ドメインモデルは `packages/core-py` にまとめ、パイプラインと API の両方から使う
3. API の OpenAPI スキーマから TypeScript の型を自動生成し（`packages/api-client`）、CI で生成物が最新かを検査する
4. ツールは言語ごとに1つずつに絞る:
   - Python: uv（パッケージ管理・workspace）、Ruff（lint と format）、mypy（型検査）、pytest
   - TypeScript: pnpm workspaces、Biome（lint と format）、tsc、Vitest、Playwright
   - Turborepo / Nx は入れない（Web アプリが1つしかないため）

## 検討した代替案

| 案 | 利点 | 欠点 | 採用しなかった理由 |
| --- | --- | --- | --- |
| monorepo（上記） | 特徴量抽出と API 型を1か所で管理できる。1つの PR で全体を変更できる | Python と Node の2系統のツールが同居する | **採用** |
| polyrepo（web / api / pipeline） | 各リポジトリの CI が単純 | 共有コードをパッケージとして公開・バージョン管理する手間が増える。面接官が全体像を追いにくい | 1人開発で共有が多いため |
| monorepo + Turborepo / Nx | 差分ビルドとキャッシュ | 設定と学習のコスト | Web アプリが1つでは効果が小さい |
| ESLint + Prettier | 情報が多い | 設定ファイルが2系統になる | Biome 1つで足りる |

## 依存の向きの規則

```
apps/web          → packages/api-client
services/api      → packages/core-py
services/pipeline → packages/core-py
packages/*        → （apps/ と services/ に依存しない）
services/api と services/pipeline は互いに import しない
```

- TypeScript 側は dependency-cruiser、Python 側は import-linter で CI 検査する

## 帰結

- 良くなること: 学習時と推論時の特徴量のずれが構造的に起きなくなる。API の変更がフロントの型エラーとして即座に見える
- 悪くなること: CI が Python と Node の両方をセットアップするので数十秒長くなる。開発環境の前提（uv と pnpm）が2つになる
- この決定を覆す場合のコスト: ディレクトリ単位で分かれているので、どのサービスも別リポジトリに切り出せる

## 再検討のトリガー

- Web 以外のクライアント（ネイティブアプリ）を追加した（→ TS の差分ビルドツールを検討する）
- CI の PR 検査が10分を超えた
