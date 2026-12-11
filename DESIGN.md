# IRUZ 設計

## 目的と範囲

IRUZ は Windows の最終入力時刻を定期的に更新し、Teams などの離席判定をリセットする常駐型マウスジグルアプリである。相対マウス移動、自動解除、タスクトレイ操作、ログイン時起動、Velopack による自己更新を Windows x64 の Native AOT アプリとして提供する。ランディングページは同じホスト名で配信するが、独立した Cloudflare Worker と Static Assets で構成する。作業規約は [AGENTS.md](AGENTS.md) を参照する。

## 詳細

- [docs/design/components.md](docs/design/components.md): 主要コンポーネントの責務と境界。
- [docs/design/startup-update-flow.md](docs/design/startup-update-flow.md): 起動・Velopack 更新・単一インスタンスと復帰要求の順序。
- [docs/design/jiggle-data-flow.md](docs/design/jiggle-data-flow.md): ジグル送信、自動解除、ウィンドウと終了のライフタイム。
- [docs/design/design-decisions.md](docs/design/design-decisions.md): `SendInput`、タイマー分離、絶対時刻、トレイ常駐、Native AOT と署名リリース、テスト runner、アクリル、アイコン生成の判断と代償。
- [docs/design/product-page-boundary.md](docs/design/product-page-boundary.md): 製品ページ用中継 Worker と更新配信の境界。

## 重要な不変条件

- 停止完了後は、既に発火していたタイマーからもマウス入力を送らない。
- 現在のタイマー以外の入力結果は UI 状態を上書きしない。
- タイマーのバックグラウンドコールバックから Avalonia のプロパティを直接更新しない。
- 自動解除の期限到達後は `IsRunning == false`、`AutoStopAt == null`、自動解除の選択は「なし」とする。
- ウィンドウを隠す操作とプロセスを終了する操作を分離し、トレイ常駐中もジグルを継続する。
- メイン画面とトレイメニューは一つの ViewModel を状態の正本とする。
- 復帰要求は UI の `Loaded` 前、二重起動、更新再起動のいずれでも失わない。
- 更新、シェル連携、スタートアップ照会の失敗だけではアプリ起動を妨げない。
- スタートアップ登録は文字列値として扱い、IRUZ 本体以外のプロセスから利用者の登録パスを書き換えない。
