# 設計文書の目次

「マルチプラットフォームアプリ開発テンプレート」の Phase 0〜9 に沿って作成した。1人開発のため、**付録A（一人〜小規模チームの最小構成）** を適用している。

- 最終更新: 2026-12-08

## Phase ごとの文書と状態

| Phase | 文書 | 状態 | 残っていること |
| --- | --- | --- | --- |
| 0 プロダクト定義 | [product/00-product-definition.md](product/00-product-definition.md) | 記入済み | 一文要約を他人に読んでもらう |
| 1 技術選定と ADR | [engineering/01-tech-selection.md](engineering/01-tech-selection.md)、[adr/](adr/) | 記入済み | 地名抽出のスパイク（W1） |
| 2 リポジトリ設計 | [engineering/02-repository.md](engineering/02-repository.md) | 記入済み | lockfile のコミット |
| 3 GitHub 運用設定 | [engineering/03-github-operations.md](engineering/03-github-operations.md)、[../.github/](../.github/) | テンプレート配置済み | GitHub 上での設定（リポジトリ作成後） |
| 4 開発サイクル | [engineering/04-development-cycle.md](engineering/04-development-cycle.md) | 記入済み | — |
| 5 テスト戦略 | [engineering/05-testing-strategy.md](engineering/05-testing-strategy.md) | 記入済み | 実装とともに整備 |
| 6 CI/CD | [engineering/06-ci-cd.md](engineering/06-ci-cd.md)、[../.github/workflows/ci.yml](../.github/workflows/ci.yml) | `ci.yml` のみ配置 | 他のワークフローは対応するコードと一緒に追加 |
| 7 配布と更新 | [engineering/07-distribution.md](engineering/07-distribution.md) | 記入済み（Web 版に縮小） | — |
| 8 監視と運用 | [engineering/08-observability.md](engineering/08-observability.md)、[runbook/](runbook/incident-response.md) | 記入済み | — |
| 9 リリース | [release/RELEASE_CHECKLIST.md](release/RELEASE_CHECKLIST.md)、[release/demo-script.md](release/demo-script.md) | テンプレート配置済み | リリースごとにコピーして使う |

## ADR 一覧

| 番号 | 決定 | 状態 |
| --- | --- | --- |
| [0001](adr/0001-platform-strategy.md) | Web（PWA）単独で出す | Accepted |
| [0002](adr/0002-graph-database.md) | Neo4j を使う | Accepted |
| [0003](adr/0003-monorepo-and-toolchain.md) | Python と TypeScript の monorepo、ツールは言語ごとに1つ | Accepted |
| [0004](adr/0004-client-side-location.md) | 位置情報は端末内で処理する | Accepted |

## テンプレートから省いた・縮小したもの（理由つき）

テンプレートの原則「飛ばす場合は理由を1行書き残す」に従う。

| 項目 | 扱い | 理由 |
| --- | --- | --- |
| iOS / macOS / Windows / Android 版 | 省略 | ADR 0001 |
| コード署名・公証・ストア審査・ネイティブの自動更新 | 省略 | ネイティブアプリがない |
| デスクトップの matrix build | 省略 | デスクトップ版がない |
| レビュー承認・領域別の CODEOWNERS | 縮小 | 1人開発。PR とセルフレビューのチェックリストは残す |
| release ブランチ・段階的ロールアウト | 省略 | Web は即時にロールバックできる。利用者が少ない |
| ビジュアル回帰テスト | 省略 | 付録A |
| 機能フラグ基盤 | 縮小 | 環境変数の真偽値で代用（付録A） |
| プロダクト分析 | 省略 | プライバシーポリシーを単純に保つため |
| staging 環境 | 縮小 | AuraDB Free で DB を2つ持てない。Vercel のプレビュー + 統合テストで代える（06-ci-cd） |

付録 A-2 の「絶対に削らないもの」は全部残した: ADR、エラー収集（Sentry）、更新の仕組み（Service Worker の更新通知）、最低サポートバージョンの強制（`MIN_CLIENT_VERSION`）、データモデルの設計（グラフスキーマ）。

## 工程表（付録A-4 を10週に調整）

要件定義の8週計画に、リポジトリ整備（W2）と運用整備（W9）の週を足した。年末年始（W3〜W4）は作業量を減らす前提。

| 週 | 期間 | やること | 週の終わりに満たす条件 |
| --- | --- | --- | --- |
| W1 | 12/08–12/14 | Phase 0・1 の残り、**地名抽出のスパイク**、青空文庫の取得と清浄化 | スパイクの結果が `docs/spikes/` にある。続行か方式変更かを決めた |
| W2 | 12/15–12/21 | Phase 2・3: uv / pnpm の初期化、GitHub の設定、CI、最小構成のデプロイ（Vercel + Cloud Run + AuraDB） | `main` が緑で、「Hello」ページと `/healthz` が本番 URL で動く |
| W3 | 12/22–12/28 | Wikidata の取り込みと手動補完、グラフ API、簡単なグラフ UI | ブラウザで作家の関係をたどれる |
| W4 | 12/29–01/04 | 文体の特徴量抽出（`core-py`）、作品単位の交差検証 | 特徴量の単体テストと評価スクリプトがある |
| W5 | 01/05–01/11 | ベースラインモデル、UMAP の文体マップ | 評価値を `baseline.json` に記録した |
| W6 | 01/12–01/18 | 地名抽出 + 人手確認 + ジオコーディング（漱石・荷風） | 確認済みのスポットが `data/curated/` にある |
| W7 | 01/19–01/25 | 地図 UI、スポット詳細、現在地付近 | 散歩機能がスマートフォンで使える |
| W8 | 01/26–02/01 | 文体診断 API と UI（SHAP の説明つき）、`STYLE_SIMILAR` をグラフに投入 | 3つの機能がつながった |
| W9 | 02/02–02/08 | Sentry、死活監視、E2E 3本、PWA の更新通知、プライバシーポリシーと出典のページ | Phase 5・6・8 のチェックリストが埋まった |
| W10 | 02/09–02/15 | **v1.0 リリース**（Phase 9）、README の評価結果、Zenn の記事、デモの練習 | 公開 URL があり、3分でデモできる |
