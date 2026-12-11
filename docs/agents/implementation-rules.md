# 実装規約の詳細


- UI とトレイは同じ `MainWindowViewModel` を状態の正本として共有する。設定や状態を別系統で保持するときは、ViewModel の変更通知から同期する。
- `System.Timers.Timer` のコールバックから UI 状態を変更するときは `Dispatcher.UIThread` へ渡す。停止・再開と競合する処理は現在のタイマー参照を照合する。
- ジグル停止では `_jiggleGate` 配下で入力許可を先に落としてからタイマーを破棄し、停止完了後に `SendInput` が漏れない契約を維持する。
- 自動解除は絶対時刻で判定する。解除時はジグルを停止し、解除予定を破棄して、選択を `AutoStopOption.None` へ戻す。
- 最小化とタイトルバーの閉じる操作はトレイ格納として扱う。プロセス終了は明示的な「終了」操作または OS のシャットダウン要求から行う。
- 単一インスタンスのイベントを mutex より先に作る。UI の `Loaded` 前や更新再起動をまたぐ復帰要求は `WindowRestoreCoordinator` と `--restore-window` で保持する。
- Velopack のブートストラップは多重起動判定より先に実行する。更新失敗やタイムアウト時は現行バージョンで起動を継続する。
- スタートアップ登録は `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` の `IRUZ` 値を使う。Velopack 配下では更新で差し替わらないルートのスタブ exe を優先し、テストホストから登録パスを書き換えない。
- Windows API、タイマー、イベント購読、トレイアイコンは終了時に解放する。`Dispose` は複数回呼ばれても安全な形を維持する。
- アクリル背景は OS の透過無効時とリモートセッションで不透明背景へ切り替える。テーマ色は共有リソースへバインドしてライト／ダーク切替に追従させる。
- .NET 11 のテスト runner はルート `global.json` で Microsoft.Testing.Platform に統一する。`Avalonia.Headless.XUnit` は使わず、Dispatcher を必要とするテストは `AvaloniaDispatcherFixture` の専用 STA スレッド上で実行する。
- コード内コメントとテスト名は既存に合わせて日本語で記述する。警告とビルド時コードスタイル違反はエラーとして扱う。

