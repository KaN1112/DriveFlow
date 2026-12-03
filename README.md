
# DriveFlow

好きな場所に、安心してダウンロード。

DriveFlowは、ダウンロード先を自由に指定できる
Windows向けのダウンロード管理アプリケーションです。

Microsoft Defenderとの連携によるウイルスチェックや、
ファイルの整合性確認をサポートします。

## 主な機能

### ダウンロード管理

- 任意のドライブ・フォルダーへの直接保存
- 大容量ファイルのストリーミングダウンロード
- リアルタイムの進捗率表示
- ダウンロード速度・推定残り時間の表示
- 一時停止・再開・キャンセル
- ドライブの空き容量確認
- 同名ファイルの上書き防止
- 日本語ファイル名への対応

### セキュリティ

- Microsoft Defenderによる自動ウイルスチェック
- SHA-256ハッシュ値の取得
- Authenticode電子署名の確認
- Mark of the Webの付与
- 保存済みファイルの手動検査
- ウイルス検出・検査失敗時の正式保存中止

### その他

- ダウンロード履歴の保存
- 履歴の検索・フィルター
- デフォルト保存先の設定
- 前回使用した保存先の記憶
- Windowsデスクトップ通知
- ダークテーマ

## ダウンロード

GitHub Releasesから最新版をダウンロードしてください。

[Download DriveFlow](../../releases/latest)

一般ユーザーにはEXE形式のインストーラーを推奨します。

## 動作環境

- Windows 10 / 11（64bit）
- Microsoft Edge WebView2 Runtime
- Microsoft Defender Antivirus
- インターネット接続
- ダウンロード先への書き込み権限

初期バージョンのため、すべてのWindows環境での
動作を保証するものではありません。

## インストール方法

1. GitHub Releasesを開きます。
2. EXE形式のインストーラーをダウンロードします。
3. インストーラーを実行します。
4. 画面の指示に従ってインストールします。
5. スタートメニューからDriveFlowを起動します。

現在のバージョンにはコード署名が付与されていないため、
Windows SmartScreenの警告が表示される場合があります。

配布元と公開されているSHA-256をご確認ください。

## 使用方法

1. ダウンロードURLを入力します。
2. 保存先フォルダーを選択します。
3. ダウンロード開始ボタンを押します。
4. ダウンロードおよびセキュリティ検査が完了するまで待ちます。
5. 保存結果と検査内容を確認します。

## 技術構成

- Tauri 2
- React
- TypeScript
- Rust
- Vite
- Tokio
- Reqwest
- Lucide React
- Microsoft Defender Antivirus

## 開発環境

- Node.js
- npm
- Rust
- Cargo
- Microsoft C++ Build Tools
- WebView2 Runtime

## 開発モードで起動

```powershell
npm install
npm run tauri dev
```

## ビルド

```powershell
npm run tauri build
```

## セキュリティに関する注意事項

DriveFlowによるセキュリティ検査は、
ファイルの安全性を完全に保証するものではありません。

信頼できる配布元からファイルを取得してください。

一時停止・再開機能は、
配信サーバーのHTTP RangeおよびETag対応状況に依存します。

アプリケーション終了後の途中再開には対応していません。

## プライバシー

ダウンロード履歴およびアプリケーション設定は、
原則として利用者のPC内に保存されます。

詳細は以下をご確認ください。

- [プライバシーポリシー](PRIVACY.md)
- [利用規約](TERMS.md)

## 不具合報告

不具合や改善要望はGitHub Issuesへお寄せください。

セキュリティ上の脆弱性については、
第三者が悪用可能な詳細を公開投稿しないようお願いします。

## Developer

Developed by KaN

https://kan-official.com/

Copyright (c) 2026 KaN
