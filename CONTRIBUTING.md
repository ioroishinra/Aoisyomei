# 開発の進め方

メンテナーもコントリビューターも、以下の手順に従う。詳細は [docs/engineering/](docs/engineering/) を参照。

## 1機能の流れ

1. Issue を作る。「やりたいこと」と「完了条件」を書く
2. `main` からブランチを切る: `feat/<issue番号>-<短い記述>`
3. テストを先に書く（少なくとも `packages/core-py` と `services/api` のロジック）
4. 実装する。`make lint typecheck test` を通す
5. PR を出す。タイトルは Conventional Commits 形式（例: `feat(web): 作家詳細ページを追加`）
6. PR テンプレートのセルフレビュー欄を埋め、CI が緑になってから squash merge する

## ルール

- PR の差分が 400行を超えたら分割を検討する
- バグを直すときは、再現するテストを先に追加する
- `data/curated/` の CSV を変えるときは、出典の列を必ず埋める
- 秘密情報（API キー・パスワード）をコミットしない。`.env.example` に変数名だけを書く
- 設計判断を変えたら、既存の ADR を編集せず、新しい ADR を追加する
