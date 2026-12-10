# Phase 3 GitHub 運用設定

- 最終更新: 2026-12-08
- 前提: 小規模チーム向けの最小構成（[付録A](#付録a-による省略)）。リポジトリは **public** にする（オープンソースとして公開するため。また GitHub Free では private リポジトリにブランチ保護をかけられない）

## 3-1 ブランチ戦略

trunk-based development。

| 項目 | 設定 |
| --- | --- |
| ブランチ名規則 | `feat/<issue番号>-<短い記述>` / `fix/` / `chore/` / `docs/` / `data/`（データ整備のみの変更） |
| ブランチ寿命の上限 | 3日。超えそうなら PR を分割する |
| マージ方式 | squash merge |
| マージ後 | ブランチ自動削除をオン |
| リリース | `main` にタグ `vX.Y.Z` を打つ。Web なので hotfix ブランチは作らず、`main` に修正を入れて再デプロイする |

## 3-2 branch protection（`main`）

- [ ] Require a pull request before merging をオン
- [ ] Require approvals: **0**（レビュアーが増えたら 1 以上にする。それまでも PR は必ず通す）
- [ ] Dismiss stale approvals: 対象外（承認0のため）
- [ ] Require status checks to pass: `ci.yml` のジョブ `python`・`web`・`contract` を必須にする
- [ ] Require branches to be up to date before merging をオン
- [ ] Require conversation resolution before merging をオン
- [ ] Require linear history をオン
- [ ] Do not allow bypassing the above settings をオン（管理者も含む）
- [ ] force push とブランチ削除を禁止
- [ ] タグ保護ルールで `v*` の上書きを禁止

## 3-3 CODEOWNERS

当面はメンテナーが全体を担当する（[.github/CODEOWNERS](../../.github/CODEOWNERS)）。参加者が増えたら領域ごとの担当を追加する。

## 3-4 PR テンプレート

[.github/PULL_REQUEST_TEMPLATE.md](../../.github/PULL_REQUEST_TEMPLATE.md)。テンプレートの「確認したプラットフォーム」を「確認したブラウザ・画面幅」に置き換え、本プロジェクト固有の確認項目（データの出典、モデルの評価値の変化）を追加した。

## 3-5 Issue テンプレートとラベル

[.github/ISSUE_TEMPLATE/](../../.github/ISSUE_TEMPLATE/) に4種類を置く:

| ファイル | 用途 |
| --- | --- |
| `bug_report.yml` | 不具合。必須項目: 対象領域、アプリのバージョン、ブラウザと OS、再現手順、期待される挙動 |
| `feature_request.yml` | 機能要望 |
| `task.yml` | 作業（リファクタリング・設定など） |
| `data_correction.yml` | **データの誤り**（地名の位置、作家の関係、引用の誤り）。本プロジェクト固有 |

ラベル（テンプレートの `platform:*` は Web だけなので `area:*` に置き換えた）:

| 種類 | ラベル |
| --- | --- |
| 種別 | `type:bug` `type:feat` `type:chore` `type:docs` `type:data` |
| 領域 | `area:web` `area:api` `area:pipeline` `area:ml` `area:graph` `area:infra` |
| 優先度 | `P0` `P1` `P2` `P3` |
| 状態 | `needs-repro` `blocked` `good-first-issue` |

作成コマンド（リポジトリ作成後に1回だけ実行する）:

```bash
for l in type:bug type:feat type:chore type:docs type:data area:web area:api area:pipeline area:ml area:graph area:infra P0 P1 P2 P3 needs-repro blocked good-first-issue; do gh label create "$l" --force; done
```

## 3-6 コミット規約

Conventional Commits。`<type>(<scope>): <summary>`。PR タイトルもこの形式にする（squash merge のタイトルが `main` の履歴になるため）。

| scope | 対象 |
| --- | --- |
| `web` | `apps/web` |
| `api` | `services/api` |
| `pipeline` | `services/pipeline` |
| `core` | `packages/core-py` |
| `client` | `packages/api-client` |
| `graph` | `graph/` |
| `data` | `data/curated/` |
| `docs` / `ci` | 文書 / CI |

例: `feat(web): 現在地付近のスポット一覧を表示する`、`fix(pipeline): 旧地名「牛込」の座標を修正`

## 3-7 その他の GitHub 設定

- [ ] Dependabot を有効化した（[.github/dependabot.yml](../../.github/dependabot.yml)。npm・uv・GitHub Actions を週1回）
- [ ] CodeQL（default setup）を有効化した。対象言語: Python・JavaScript/TypeScript
- [ ] Secret scanning と push protection を有効化した
- [ ] Actions の既定の権限を `contents: read` にした
- [ ] Environment `production` を作った。当面は required reviewers をかけず、`main` ブランチからのデプロイだけを許可する
- [ ] シークレットを Environment 単位に分けた（[06-ci-cd](06-ci-cd.md#6-4-シークレット一覧)）
- [ ] GitHub Projects でボードを作り、Issue を自動追加するルールを入れた（列: Backlog / This week / In progress / Done）

## 付録A による省略

| 工程 | 扱い | 理由 |
| --- | --- | --- |
| レビュー承認 | 0人（当面） | レビュアーが増えるまでの措置。代わりに PR を出して CI を通し、セルフレビューのチェックリスト（[04](04-development-cycle.md#4-3-コードレビュー観点チェックリスト)）を PR 上で埋める |
| CODEOWNERS の領域別担当 | 置かない（当面） | 参加者が増えたら追加する |
| production の required reviewers | かけない（当面） | 承認者を確保できるまでは `main` 限定のデプロイで代える |
| release ブランチ | 作らない | Web は即時にロールバックできる |
