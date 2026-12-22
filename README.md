# 🚀 Genesis Pipe

**AI Partner Sync — Google Apps Script × Gemini**

スマートフォンブラウザから使えるAI伴走者チャット＆会話ログシステムです。  
Google スプレッドシートに紐づいたGASウェブアプリとして動作します。

---

## 機能

- 💬 **AI対話モード** — Gemini APIを使ったリアルタイム会話
- 📝 **記録モード** — 会話ログをスプレッドシートへ自動保存
- 🔮 **Oracleエンジン** — 保存時にAIが自動タグ付け＆リフレーミング
- ⚗️ **蒸留レポート** — Daily / Weekly / Monthly / Yearly の自動まとめ
- ⏰ **時間トリガー対応** — GASのトリガー設定で夜間自動実行
- ⚙️ **パートナー設定** — ユーザー名・AI名をいつでも変更可能
- 🔥 **Firestore同期** — Firebase Firestoreへのリアルタイム連携（任意）
- 🎵 **BGM対応** — バックグラウンドミュージック ON/OFF

---

## セットアップ

### 1. テンプレートをコピー

[Genesis_Pipe_Public_v3](https://docs.google.com/spreadsheets/d/1o-85pbCjB0X0BO5J5ptophmczVlzNSunArhbJTcUy9w/copy) を自分の Google ドライブにコピーします。  
プログラム（Apps Script）も一緒にコピーされます。

### 2. スクリプトプロパティを設定

コピーしたシートの `拡張機能` → `Apps Script` → `プロジェクトの設定` → `スクリプト プロパティ` に追加します。

| キー | 値 |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio で取得したAPIキー |

APIキーは、このリポジトリや `index.html` には書かないでください。

### 3. ウェブアプリとしてデプロイ

`デプロイ` → `新しいデプロイ` → 種類「ウェブアプリ」、次のユーザーとして実行「自分」、アクセスできるユーザー「全員」でデプロイします。  
発行された URL（`/exec` で終わる）をコピーします。この URL を知っている人は記録を読めるため、他の人に教えないでください。

### 4. 画面につなぐ

[Genesis Pipe](https://ai-partner-sync.github.io/genesis-pipe-Public_V3/) を開き、最初に出る欄に URL を貼り付けます。  
URL はお使いのブラウザの中にだけ保存されます。

### 5. 時間トリガーを設定（任意）

自動蒸留レポートを使う場合、GASのトリガーを設定します：

| 関数 | 推奨タイミング |
|---|---|
| `autoNightlyCheck` | 毎日 深夜0〜1時 |
| `autoDistillWeekly` | 毎週月曜 深夜 |

---

## パートナー設定

UIの ⚙️ボタン、またはスプレッドシートメニューの  
`🚀 Genesis Pipe` → `⚙️ パートナー設定` から  
**あなたの名前** と **AIの名前** をいつでも変更できます。

設定はGoogleアカウント単位で保存されます。

---

## 技術スタック

- Google Apps Script (GAS)
- Gemini API
- Firebase Firestore（任意）
- Vanilla JS / HTML / CSS（フレームワーク不使用）

---

## License

MIT
