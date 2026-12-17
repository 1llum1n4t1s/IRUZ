# 変更履歴

Git のバージョン記録・コミット差分と既存の変更履歴をもとに、確認できた版ごとの変更点をまとめています。「Git 記録日」は公開日ではありません。番号の欠番だけから未確認のリリースは補っていません。

## 未リリース

## [1.2.1] — 2026-12-17

- ウィンドウ背景のテーマ色を濃くし、背後が透けすぎないように調整しました。
- アンインストール時に「スタートアップに登録する」の自動起動登録を自動で解除するようにしました。事前にチェックを外す必要はありません。

## [1.2.0] — 2026-12-11

- アプリアイコンを近未来的な椅子のデザインに刷新しました。実行ファイル・ウィンドウ・タスクトレイの表示が変わります。
- 画面表示の基盤（Avalonia）を 12.2 へ更新しました。画面の操作方法に変更はありません。

## [1.0.22] — 2026-11-18

- 利用者に見える変更はありません。配信の起動を release ブランチの push から、main のコミットに付けた版タグ（v1.0.22）の push へ変更しました（アプリの動作に変更なし）。

## [1.0.21] — 2026-11-18

- 実行基盤を .NET 11 へ更新しました。画面の操作方法に変更はありません。
- 配布パッケージの署名と配信の手順を整えました。

## [1.0.20] — 2026-10-31

- 依存関係と配布ツールを更新しました。画面の操作方法に変更はありません。
- インストール・アンインストール・お問い合わせの案内を整えました。
- ビルドの依存復元と回帰テストを整理しました。

## [1.0.19] — Git 記録日: 2026-08-30

- xUnit 4とMTP v2へ移行する

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/8c3b7599e01080d9a986729b92bf4a4bee673075) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/5ff059b16a559771c6fca22bc0c6c410785f85c4...8c3b7599e01080d9a986729b92bf4a4bee673075)。

## [1.0.18] — Git 記録日: 2026-08-25

- 自動解除と起動・終了時の状態管理を修正
- NuGet依存関係を更新 (#7)

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/5ff059b16a559771c6fca22bc0c6c410785f85c4) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/de2075112301e87ab2a515a557b12eb49cbae6a1...5ff059b16a559771c6fca22bc0c6c410785f85c4)。

## [1.0.17] — Git 記録日: 2026-08-21

- UIをLhamiel準拠のデザインへ刷新し、自動解除タイマーと最小化/終了ボタンを追加
- タスクトレイの右クリックメニューとアクリル背景フォールバックを追加
- Bump xunit.runner.visualstudio from 3.1.5 to 4.0.0 (#4)
- Bump the nuget-minor-patch group with 1 update (#3)
- Bump Microsoft.NET.Test.Sdk from 17.14.1 to 18.8.1 (#2)
- Bump the nuget-minor-patch group with 1 update (#1)

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/de2075112301e87ab2a515a557b12eb49cbae6a1) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/69381c0efdfab636b0d76a91dd3612dc4c22c222...de2075112301e87ab2a515a557b12eb49cbae6a1)。

## [1.0.16] — Git 記録日: 2026-08-05

- スタートアップ登録の設定を追加。
- 起動・終了時のスレッドとタイマーの管理、入力送信の失敗通知、間隔設定の異常値処理を改善。

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/69381c0efdfab636b0d76a91dd3612dc4c22c222) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/cb4ffda9e4c78b68ca42b0e0bcb681f663f1c024...69381c0efdfab636b0d76a91dd3612dc4c22c222)。

## [1.0.15] — Git 記録日: 2026-07-27

- トースト通知の識別情報と新しい配信ホストを設定し、古い配布物の管理を改善。

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/cb4ffda9e4c78b68ca42b0e0bcb681f663f1c024) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/9a229aafee7e47328d5ed232a1b71089c8d92174...cb4ffda9e4c78b68ca42b0e0bcb681f663f1c024)。

## [1.0.14] — Git 記録日: 2026-07-20

- 依存更新とリリース処理を改善
- バージョン読み取りを XPath 化 (Version 無し PropertyGroup 混在で StrictMode が throw する問題)

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/9a229aafee7e47328d5ed232a1b71089c8d92174) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/a0b88043cc977327c2ec574f72b5c65a107685dd...9a229aafee7e47328d5ed232a1b71089c8d92174)。

## [1.0.13] — Git 記録日: 2026-06-12

- 自動更新用の配布物へコード署名を導入し、Velopack と製品紹介ページを整備。

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/a0b88043cc977327c2ec574f72b5c65a107685dd) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/a722cb7ecc8379a5e1aa26874ab068273acdd495...a0b88043cc977327c2ec574f72b5c65a107685dd)。

## [1.0.12] — Git 記録日: 2026-06-01

- Velopack 配信元を Cloudflare R2 に切替

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/a722cb7ecc8379a5e1aa26874ab068273acdd495) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/6209bebb54e3128333df02b07257a61278d92439...a722cb7ecc8379a5e1aa26874ab068273acdd495)。

## [1.0.11] — Git 記録日: 2026-05-29

- 依存ライブラリ更新

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/6209bebb54e3128333df02b07257a61278d92439) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/8f7a50aae3607b9faeedca402c4225d76ece0499...6209bebb54e3128333df02b07257a61278d92439)。

## [1.0.10] — Git 記録日: 2026-04-13

- カスタムタイトルバー・アクリル背景・Actipro廃止・バグ修正
- 不要なファイル削除

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/8f7a50aae3607b9faeedca402c4225d76ece0499) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/2e315d93f69ead12194e719c06bb204067880338...8f7a50aae3607b9faeedca402c4225d76ece0499)。

## [1.0.8] — Git 記録日: 2026-02-03

- ワークフロー修正
- Change project title and update description

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/2e315d93f69ead12194e719c06bb204067880338) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/8f302e69b7e54fb3a610fa9c78f68002ed3e1fec...2e315d93f69ead12194e719c06bb204067880338)。

## [1.0.6] — Git 記録日: 2026-02-03

- NativeAOT、シングルファイル化

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/8f302e69b7e54fb3a610fa9c78f68002ed3e1fec) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/5bec8b4c582dff806316b63b324cb2a2a410e10b...8f302e69b7e54fb3a610fa9c78f68002ed3e1fec)。

## [1.0.4] — Git 記録日: 2026-02-03

- 最小化してトレイに常駐し、起動時に離席防止を開始するよう変更。動作間隔の選択肢を調整。

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/5bec8b4c582dff806316b63b324cb2a2a410e10b) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/9ce9b378bc15498174099ddf985ed70770287580...5bec8b4c582dff806316b63b324cb2a2a410e10b)。

## [1.0.3] — Git 記録日: 2026-02-03

- アプリ名設定

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/9ce9b378bc15498174099ddf985ed70770287580) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/da48abd7cf9e7f33e6df0eb0f94360405b87cbdc...9ce9b378bc15498174099ddf985ed70770287580)。

## [1.0.2] — Git 記録日: 2026-02-03

- UI修正

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/da48abd7cf9e7f33e6df0eb0f94360405b87cbdc) / [変更差分](https://github.com/1llum1n4t1s/IRUZ/compare/3ee7178eaed048bcbbf81f2a12f677464647d869...da48abd7cf9e7f33e6df0eb0f94360405b87cbdc)。

## [1.0.0] — Git 記録日: 2026-02-03

- マウス入力による離席防止、間隔設定、トレイ常駐、自動更新を備える初期アプリを追加。

出典: [版の記録](https://github.com/1llum1n4t1s/IRUZ/commit/3ee7178eaed048bcbbf81f2a12f677464647d869)。
