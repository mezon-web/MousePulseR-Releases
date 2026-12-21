# MousePulseR

Windowsの通知領域で使えるマウスタイマーです。タイマーの実行中に60秒以上操作がないと、マウスポインターを1ピクセル動かしてすぐ元に戻します。

**[インストーラー版をダウンロード](https://github.com/mezon-web/MousePulseR-Releases/releases/download/v1.0.0/MousePulseR-v1.0.0-Setup.exe)**　｜　v1.0.0・Windows 10 / 11 x64・EXE・約2.5 MB

[使い方](GUIDE.md)　｜　[更新内容](https://github.com/mezon-web/MousePulseR-Releases/releases/tag/v1.0.0)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/MousePulseR-Releases/releases)　｜　[SHA-256](https://github.com/mezon-web/MousePulseR-Releases/releases/download/v1.0.0/MousePulseR-v1.0.0-Setup.exe.sha256)

## 画面イメージ

| 時間を選ぶ | 残り時間を確認する |
| :---: | :---: |
| ![15分・30分・60分・120分から選ぶ画面](images/main.png) | ![残り時間と終了予定時刻を表示する実行画面](images/running.png) |

## インストールと起動

1. `MousePulseR-v1.0.0-Setup.exe` を実行します。現在のWindowsユーザー用にインストールされます。
2. 「サインイン時に自動起動」と「デスクトップにショートカットを作成する」は、必要なものだけ選びます。初期状態では両方ともオフです。
3. スタートメニューから MousePulseR を開きます。自動起動を選んだ場合も、時間を選ぶまでタイマーは停止しています。

## 使い方

- **開始**　15分・30分・60分・120分から選びます。「分数を指定」や「時刻を指定」で、今から120分以内の終了時刻を決めることもできます。
- **残り時間の確認**　初期設定では開始すると画面が閉じます。通知領域のアイコンを左クリックすると、残り時間と終了予定時刻が表示されます。
- **リセットと停止**　画面またはアイコンの右クリックメニューで「リセット」を選ぶと、最初に選んだ時間で計り直します。「今すぐ停止」でタイマーを止め、「終了」でアプリを閉じます。

ロック、スリープ、セッションの切断時にはタイマーが停止します。ほかのアプリの在席表示やPCのスリープ防止は保証しません。

## ファイルの確認

上の「SHA-256」から確認用ファイルをダウンロードします。インストーラーを保存したフォルダーでPowerShellを開き、次のコマンドで表示される値を確認用ファイルの先頭の値と照合してください。

```powershell
Get-FileHash .\MousePulseR-v1.0.0-Setup.exe -Algorithm SHA256
```

GitHubの「Source code」にはこのページの説明書と画像が入っています。アプリ本体は上の「インストーラー版をダウンロード」から入手してください。

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。
