# My Discord Bot - Gemini AI Edition

Discord 上で Gemini AI を使用できる Bot です。

## 機能

- **!ask [質問]** - Gemini AI に日本語で質問できます
- **!ping** - Bot の応答速度を確認できます

## セットアップ方法

### 1. 必要な API キーを取得

**Discord Bot Token の取得:**
- [Discord Developer Portal](https://discord.com/developers/applications) にアクセス
- 「New Application」をクリック
- 左のメニューから「Bot」を選択
- 「Add Bot」をクリック
- TOKEN をコピー

**Gemini API Key の取得:**
- [Google AI Studio](https://makersuite.google.com/app/apikey) にアクセス
- 「Create API Key」をクリック
- API Key をコピー

### 2. 環境変数を設定

`.env.example` を参考に `.env` ファイルを作成：

```
DISCORD_TOKEN=your_discord_bot_token_here
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3. 依存パッケージをインストール

```bash
pip install -r requirements.txt
```

### 4. Bot を起動

```bash
python main.py
```

## スマホでの実行方法

### Replit を使う場合（推奨）

1. [Replit](https://replit.com) にアクセス
2. 「+ Create」をクリック
3. GitHub から「Import from GitHub」を選択
4. このリポジトリをインポート
5. `.env` ファイルを作成して API キーを設定
6. 「Run」をクリック

### GitHub Codespaces を使う場合

1. このリポジトリを開く
2. 「Code」→「Codespaces」→「Create codespace on main」
3. ターミナルで以下を実行：
   ```bash
   pip install -r requirements.txt
   python main.py
   ```

## 使用例

Discord サーバーで以下のコマンドを入力：

```
!ask 日本の首都はどこですか？
!ask Python で Hello World を表示するプログラムを書いて
!ask 今日の天気は？
```

## トラブルシューティング

- **Bot がオフラインの場合**: TOKEN が正しいか確認してください
- **"Forbidden" エラーが出る場合**: Bot に必要な権限があるか確認してください
- **API エラーが出る場合**: Gemini API Key が正しいか確認してください

## ライセンス

MIT License
