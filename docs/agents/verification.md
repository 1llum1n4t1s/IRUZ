# 必須検証

デスクトップアプリの変更後はリポジトリルートで次を実行する。

```powershell
pwsh -NoProfile -File icon/generate_icon.ps1
dotnet restore IRUZ.slnx --locked-mode
dotnet build IRUZ.slnx --configuration Release --no-restore
dotnet test --solution IRUZ.slnx --configuration Release --no-build --verbosity normal
git diff --check
```

起動、Windows API、依存関係、publish 設定、更新処理へ影響する変更では Native AOT も検証する。

```powershell
dotnet publish IRUZ.csproj --configuration Release --runtime win-x64 --no-restore -p:OS=Windows_NT
```

- タイマーやライフタイムを変更した場合は正常系に加え、停止／再開、古いコールバック、並行実行、複数回 `Dispose` の回帰テストを追加または更新する。
- スタートアップ登録のテストは既存値を復元し、利用者のレジストリ状態を残さない。
- PR の `.NET ビルド` workflow は Windows 上でアイコン生成、restore、Release build、test を実行する。ローカルでも同じ範囲を完了してから渡す。

