# 採用した設計判断

## `SendInput` による往復移動

`SetCursorPos` は最終入力時刻を更新しないため、`MOUSEEVENTF_MOVE` の相対入力を二回送る。実カーソル位置を維持しながら離席判定へ作用できる一方、Windows API に依存するため対象 OS を Windows に限定している。

## タイマーと UI スレッドの分離

ジグル周期とカウントダウンには `System.Timers.Timer` を使い、UI 更新だけ Dispatcher へ渡す。UI が隠れていても動作を続けられる一方、停止済みコールバックが残り得るため、入力ロックとタイマー同一性の照合を必須としている。

## 絶対時刻による自動解除

残り tick 数ではなく期限を保持する。スリープやスケジューリング遅延に強い一方、表示更新と解除判定のたびに現在時刻との差を計算する。

## 明示終了型のトレイ常駐

ウィンドウの可視性をアプリの生存期間から切り離す。誤って閉じてもジグルを継続できる一方、終了経路で購読とネイティブ資源を明示的に解放する必要がある。

## STA を維持する同期的な更新処理

更新処理を Avalonia 起動前の STA スレッド上で完了させる。起動前に最新版へ揃えられる一方、ネットワーク待ちが起動時間へ影響するため、確認とダウンロードに個別の上限を設けている。

## Native AOT と CI 署名リリース

自己完結した win-x64 Native AOT として配布し、Velopack の成果物を Certum SimplySign のクラウド鍵で署名する。利用者側の .NET 導入を不要にできる。署名は Sigilune が Certum のクラウドへ直接接続して signtool `/dlib` で行うため SimplySign Desktop を要さず、版タグ `v<x.y.z>` の push で起動する GitHub Actions（`release.yml`、Environment `release`）が `scripts/release-local.ps1` を実行してリリースを担う。TOTP 登録情報を Secrets に置くため、それを読むのはこのワークフローだけとし、ランナーのセッションは終了時にログアウトする。ローカル実行は検証・再開に残す。

成果物は R2 の `iruz-updates` へ置き、固定 URL は upload 後に cache purge する。バージョン付き成果物は直近 2 バージョンを保持する。

## MTP v2 と Headless UI スレッドの分離

.NET 11 のテスト実行はルート `global.json` で Microsoft.Testing.Platform v2 に統一する。テスト runner の拡張 API と Avalonia の初期化を密結合させないため、`Avalonia.Headless.XUnit` は使用せず、コレクション共有の `AvaloniaDispatcherFixture` が Headless 環境を専用 STA スレッドで一度だけ初期化する。Dispatcher を必要とするテストだけをそのスレッドへ渡し、残りは通常の `Fact` / `Theory` として実行する。

この分離により xUnit の major 更新から Headless 初期化を隔離できる一方、fixture の終了時には処理キューを閉じて UI スレッドを join し、テストプロセスへバックグラウンド処理を残さない必要がある。

## アクリルの明示的フォールバック

OS がアクリル適用を報告していても、Windows の透過無効時や RDP では不透明背景へ切り替える。共有テーマブラシへ binding することで、フォールバック中も OS のライト／ダーク設定へ追従する。

## アイコン生成時の置換

`IRUZ.csproj` の `GenerateIcon`、CI、ローカルリリースは `icon/generate_icon.ps1` を使い、`icon/app_icon.png` から `icon/app.ico` を生成する。ICO は一時ファイルへ書き込み、ストリームを閉じた後で既存ファイルを `File.Replace` により原子的に置換する。ビルドや表示側に書きかけの ICO を読ませないためである。バックアップパスには PowerShell の `NullString.Value` を渡し、.NET の文字列引数へ null を渡す。
