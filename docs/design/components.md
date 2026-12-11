# 主要コンポーネント

| コンポーネント | 責務 | 境界 |
| --- | --- | --- |
| `Program` | Velopack 初期化、単一インスタンス、更新確認と適用、別プロセスからの復帰通知 | Avalonia の UI 構築前に完結するプロセス制御 |
| `App` | メインウィンドウ、トレイアイコン、終了条件、購読とリソースのライフタイム | ViewModel の要求を実際のウィンドウ／アプリ操作へ変換 |
| `MainWindow` | XAML の初期化、起動時最小化、アクリルのフォールバック接続 | 表示固有の処理だけを持ち、状態は ViewModel へ委譲 |
| `MainWindowViewModel` | ジグルの開始・停止、間隔、自動解除、状態表示、コマンド、スタートアップ設定 | メイン画面とトレイメニューが共有する状態の正本 |
| `MouseJiggleHelper` | `user32!SendInput` による相対移動 `+1px` と `-1px` の送信 | Windows の入力 API だけを隠蔽 |
| `StartupRegistration` | HKCU Run キーの照会・登録・解除・更新後のパス補正 | Windows レジストリと Velopack の配置規則を隠蔽 |
| `TrayMenuController` | ViewModel の状態をネイティブメニューと tooltip へ投影 | 状態を所有せず、変更通知を購読して同期 |
| `WindowRestoreCoordinator` | UI 準備前を含むウィンドウ復帰要求の保留と受け渡し | lock 配下で要求と登録の競合を直列化 |
| `AcrylicFallbackHelper` | 透過効果無効時と RDP 時の不透明背景への切替 | Windows の表示設定を UI リソースへ変換 |
| `tests/IRUZ.Tests` | ViewModel、トレイ、復帰、レジストリ、タイマー競合、表示判定の回帰検証 | xUnit 4 / MTP v2 と Avalonia Headless を使い、UI 依存処理だけを専用 STA fixture へ渡す |
| `../vps-web/` の製品ページと中継 Worker | 案内ページと静的資産の配信 | [product-page-boundary.md](product-page-boundary.md) を参照 |

