# 起動・更新・復帰フロー

1. `Program.Main` は AppUserModelID を設定し、Velopack のブートストラップを最初に実行する。
2. `--restore-window` をアプリ引数から取り除き、復帰要求として `WindowRestoreCoordinator` に保留する。
3. 名前付き復帰イベントを作成してから名前付き mutex を取得する。二つ目以降のプロセスはイベントを signal して終了する。
4. 最初のプロセスは復帰イベントの監視を開始し、受け取った復帰処理を Avalonia UI スレッドへ post する。
5. Velopack の `win` channel を `https://iruz.kagayoi.com` へ問い合わせる。更新確認は 10 秒、ダウンロードは 60 秒で打ち切り、失敗時は現行版の起動を続ける。
6. 更新を適用して再起動するとき、保留中の復帰要求があれば `--restore-window` を次のプロセスへ渡す。
7. Avalonia 起動後に `App` が ViewModel と MainWindow を一つずつ作り、ウィンドウをトレイへ最小化した状態でジグルを自動開始する。`Loaded` 後に復帰処理を登録し、それ以前の保留要求を消化する。

この順序により、Velopack 専用引数を正常に処理しつつ、二重起動直後や更新再起動中の「表示」要求も失わない。

