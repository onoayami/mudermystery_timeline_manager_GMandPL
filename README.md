# マーダーミステリー進行ツール

GM用とPL用の、ブラウザで動くHTMLツールです。インストールは不要です。

## どちらを使う？

| ファイル | 使う人 | できること |
| --- | --- | --- |
| [`GM用.html`](releases/v1/GM用.html) | ゲームマスター | シナリオ準備、情報・投票・質問の登録、配布パックの作成 |
| [`PL用.html`](releases/v1/PL用.html) | プレイヤー | 配布パックの読込、合言葉での解錠、メモ・投票・質問への回答 |

## 基本の使い方

1. [v1リリース](https://github.com/onoayami/mudermystery_timeline_manager_GMandPL/releases/tag/v1)から、自分が使うHTMLをダウンロードします。
2. HTMLをChrome・Safari・Firefoxなどで開きます。
3. GMは配布パックを書き出し、PLへ渡します。
4. PLは「配布パック」からファイルを読み込み、担当と合言葉を入力します。

## 大切な注意

- **GM用HTMLはプレイヤーへ渡さないでください。**
- データはブラウザ内に保存されます。大切なデータは「書き出し」でバックアップしてください。
- iPhoneではファイルアプリのプレビューでは動きません。HTTPSで配信し、Safariで開いてください。
- 本ツールは外部サーバーへゲーム内容を送信しません。

## 最新版

- バージョン：**v1**
- GM：GM_D19
- PL：PL_C23
- ハッシュ：[`releases/v1/MANIFEST.sha256`](releases/v1/MANIFEST.sha256)
