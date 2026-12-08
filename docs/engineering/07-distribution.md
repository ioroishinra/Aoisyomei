# Phase 7 配布と更新（Web のみ）

- 最終更新: 2026-12-08

Web 単独（ADR 0001）なので、テンプレートの大半（コード署名・公証・ストア審査・Sparkle などの自動更新）は**対象外**。代わりに PWA の更新と、古いクライアントへの対処を決める。

## 7-1 必要なもの

| 対象 | 必要なもの | 配布経路 | 準備期間 |
| --- | --- | --- | --- |
| Web（フロント） | Vercel アカウント。ドメインは `*.vercel.app` で始め、独自ドメインは任意 | Vercel | 即日 |
| Web（API） | Google Cloud プロジェクト、Artifact Registry、Cloud Run | Cloud Run | 1日 |
| グラフ DB | Neo4j AuraDB Free | — | 即日 |
| iOS / macOS / Windows / Android | — | **作らない** | — |

独自ドメインは、ポートフォリオの URL として覚えやすいので取得を推奨する（年に数千円程度。料金は事前に確認する）。

## 7-2 更新の仕組み

| 対象 | 仕組み | 準備 |
| --- | --- | --- |
| Web | デプロイすれば反映される | Service Worker の更新を検知したら「新しいバージョンがあります — 再読み込み」を表示する UI |
| API | Cloud Run のリビジョンが切り替わる | 前のリビジョンへのトラフィック切り戻し手順（[runbook](../runbook/incident-response.md)） |
| グラフデータ | `pipeline.yml` で再投入 | 投入前のダンプを保存する |

### 古いクライアントへの対処（テンプレート付録 A-2 の「最低サポートバージョンの強制」）

Web でも、Service Worker がキャッシュした古いフロントが残ることがある。次の仕組みを入れる:

1. フロントはビルド時にバージョン（`NEXT_PUBLIC_APP_VERSION`）を埋め込み、すべての API リクエストに `X-Client-Version` ヘッダーとして付ける
2. API は `MIN_CLIENT_VERSION` 環境変数より古いバージョンからのリクエストに `426 Upgrade Required` を返す
3. フロントは 426 を受け取ったら Service Worker を更新して再読み込みを促す

API の破壊的変更を出すときは、`MIN_CLIENT_VERSION` を上げる。

## 7-3 公開前の準備物

テンプレートの「ストア審査の準備物」のうち、Web に必要なものだけを残した。

- [ ] アプリ名と説明文（README とトップページ、OGP）
- [ ] アイコン（PWA マニフェスト用 192px・512px、maskable、favicon、apple-touch-icon）
- [ ] OGP 画像（SNS やチャットで URL を共有したときの見え方）
- [ ] プライバシーポリシーのページ（位置情報を端末の外に出さないこと、診断の入力文を保存しないこと、エラー収集に Sentry を使うことを書く）
- [ ] データの出典とライセンスのページ（青空文庫・Wikidata・国土地理院・地図タイル）
- [ ] 連絡先（GitHub の Issue へのリンク）
- [ ] 面接用のデモ手順（3分）: [docs/release/demo-script.md](../release/demo-script.md)

## 7-4 配布設定

| 項目 | 設定 |
| --- | --- |
| Bundle ID / Application ID | 対象外（ネイティブアプリなし） |
| バージョン番号 | semver。タグ `vX.Y.Z` から CI が `NEXT_PUBLIC_APP_VERSION` と API の `APP_VERSION` に注入する |
| ビルド番号 | コミット SHA の先頭7文字（フッターに表示する） |
| テスト配布先 | Vercel のプレビュー URL。友人 3〜5人に v1.0 前に触ってもらう |
| 最低サポートバージョンの方針 | API の破壊的変更を出すときだけ `MIN_CLIENT_VERSION` を上げる |

## 対象外にした項目とその理由

| テンプレートの項目 | 理由 |
| --- | --- |
| コード署名・公証・Provisioning Profile | ネイティブアプリを作らない（ADR 0001） |
| ストア審査、デモアカウント | ストアに出さない。ログインもない |
| Sparkle / Squirrel / Tauri updater | 自前配布のデスクトップアプリがない |
| 段階的リリース（1% → 10% → 100%） | 利用者が少ないため効果が小さい。Cloud Run のトラフィック分割で必要になれば行える |
