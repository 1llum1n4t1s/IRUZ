# IRUZ リポジトリ作業規約

このファイルはリポジトリ全体に適用する。実装の構造と設計上の理由は [DESIGN.md](DESIGN.md) を正本とし、変更前に関連箇所を確認する。

## 技術構成と配置

- Windows x64 向けの .NET 11 / Avalonia 12 / CommunityToolkit.Mvvm / Velopack による Native AOT デスクトップアプリ。各ファイル・フォルダーの責務は [docs/design/components.md](docs/design/components.md) を参照する。
- `tests/IRUZ.Tests/` は xUnit 4 / MTP v2 と Avalonia Headless の回帰テスト。製品ページと中継 Worker は隣接する `../vps-web/` で独立して管理する。

## 実装規約

- UI とトレイは同じ `MainWindowViewModel` を状態の正本として共有する。
- タイマーコールバックからの UI 変更は `Dispatcher.UIThread` へ渡し、停止後に `SendInput` が漏れない契約を維持する。
- Windows API、タイマー、イベント購読、トレイアイコンは終了時に解放し、`Dispose` は複数回呼ばれても安全に保つ。
- コード内コメントとテスト名は日本語で記述する。警告とビルド時コードスタイル違反はエラーとして扱う。
- タイマー・自動解除・ウィンドウ・起動・更新・スタートアップ登録・テストを変更する前に [docs/agents/implementation-rules.md](docs/agents/implementation-rules.md) を読む。

## 依存関係とバージョン

- 製品バージョンの正本は `Directory.Build.props` の `<Version>` だけとする。通常の修正では変更せず、リリース時に `/vava` の手順で更新する。
- NuGet の更新時はルートとテストプロジェクト双方の `packages.lock.json` を同期し、locked restore が通る状態にする。
- Native AOT と trimming の互換性を維持し、動的コード生成や未注釈のリフレクションを追加するときは AOT publish まで検証する。

## 必須検証

- デスクトップアプリの変更後は、アイコン生成・locked restore・Release build・test・`git diff --check` を実行する。コマンドと追加条件は [docs/agents/verification.md](docs/agents/verification.md) を参照する。

## 配布境界

- 署名付きリリースは版タグ `v<x.y.z>` の push で起動する `.github/workflows/release.yml` で行い、署名は Sigilune、配信は R2 `iruz-updates` を使う。リリース・LP 更新・ローカルリリースの前に [docs/agents/release-process.md](docs/agents/release-process.md) を読む。
- `iruz.kagayoi.com` の Worker route、Velopack の `velopack.IRUZ` 識別子、更新 URL は既存利用者との互換性のため維持する。
