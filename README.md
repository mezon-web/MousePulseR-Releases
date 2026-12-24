# MousePulseR　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=TW91c2VQdWxzZVI)</sup></sub>

Windowsの通知領域で使えるマウスタイマーです。タイマーの実行中に60秒以上操作がないと、マウスポインターを1ピクセル動かしてすぐ元に戻します。

**v1.0.0　｜　Windows 10 / 11 x64**

| 配布形式 | 使い方 | ファイルの確認 |
| --- | --- | --- |
| **[インストーラー版 EXE（約2.5 MB）](https://github.com/mezon-web/MousePulseR-Releases/releases/download/v1.0.0/MousePulseR-v1.0.0-Setup.exe)** | スタートメニューに登録し、サインイン時の自動起動を選べます。 | [SHA-256](https://github.com/mezon-web/MousePulseR-Releases/releases/download/v1.0.0/MousePulseR-v1.0.0-Setup.exe.sha256) |
| **[ポータブル版 ZIP（約262 KB）](https://github.com/mezon-web/MousePulseR-Releases/releases/download/v1.0.0/MousePulseR-v1.0.0.zip)** | インストール不要。展開して起動します。自動起動の設定はありません。 | [SHA-256](https://github.com/mezon-web/MousePulseR-Releases/releases/download/v1.0.0/MousePulseR-v1.0.0.zip.sha256) |

<sup>[使い方](GUIDE.md)　｜　[更新内容](https://github.com/mezon-web/MousePulseR-Releases/releases/tag/v1.0.0)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/MousePulseR-Releases/releases)</sup>

## 画面イメージ

| 時間を選ぶ | 残り時間を確認する |
| :---: | :---: |
| ![15分・30分・60分・120分から選ぶ画面](images/main.png) | ![残り時間と終了予定時刻を表示する実行画面](images/running.png) |

## インストーラー版

1. `MousePulseR-v1.0.0-Setup.exe` を実行します。現在のWindowsユーザー用にインストールされます。
2. 「サインイン時に自動起動」と「デスクトップにショートカットを作成する」は、必要なものだけ選びます。初期状態では両方ともオフです。
3. スタートメニューから MousePulseR を開きます。自動起動を選んだ場合も、時間を選ぶまでタイマーは停止しています。

## ポータブル版

1. `MousePulseR-v1.0.0.zip` を右クリックして「すべて展開」を選び、書き込み可能なフォルダーに展開します。
2. 展開したフォルダーの `MousePulseR.exe` を起動します。使い方は同梱の `使い方.txt` でも確認できます。

設定は EXE と同じ場所の `UserData` フォルダーに保存されます。別の場所へ移すときは、アプリを終了してから `UserData` も一緒に移してください。

## 使い方

- **開始**　15分・30分・60分・120分から選びます。「分数を指定」や「時刻を指定」で、今から120分以内の終了時刻を決めることもできます。
- **残り時間の確認**　初期設定では開始すると画面が閉じます。通知領域のアイコンを左クリックすると、残り時間と終了予定時刻が表示されます。
- **リセットと停止**　画面またはアイコンの右クリックメニューで「リセット」を選ぶと、最初に選んだ時間で計り直します。「今すぐ停止」でタイマーを止め、「終了」でアプリを閉じます。

ロック、スリープ、セッションの切断時にはタイマーが停止します。ほかのアプリの在席表示やPCのスリープ防止は保証しません。

## ファイルの確認

上の表で選んだ配布形式の「SHA-256」から確認用ファイルをダウンロードします。保存先のフォルダーでPowerShellを開き、該当するコマンドの結果を確認用ファイルの先頭の値と照合してください。

```powershell
Get-FileHash .\MousePulseR-v1.0.0-Setup.exe -Algorithm SHA256
Get-FileHash .\MousePulseR-v1.0.0.zip -Algorithm SHA256
```

GitHubの「Source code」にはこのページの説明書と画像が入っています。アプリ本体は上の表のインストーラー版 EXE またはポータブル版 ZIP から入手してください。

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。
