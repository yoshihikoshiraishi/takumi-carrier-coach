# AIキャリアコーチ — デプロイ手順

## フォルダ構成

```
career-coach/
├── api/
│   └── chat.js        ← APIキーを隠すサーバー側コード
├── public/
│   └── index.html     ← 息子さんが見る画面
├── package.json
├── vercel.json
└── README.md（このファイル）
```

---

## ステップ1: GitHubにアップロード

1. https://github.com にアクセスしてアカウント作成（無料）
2. 右上の「+」→「New repository」をクリック
3. Repository name: `career-coach`
4. 「Create repository」をクリック
5. 「uploading an existing file」をクリック
6. このフォルダ内のファイルをすべてドラッグ＆ドロップ
   ※ フォルダ構成を保ったままアップロードすること
7. 「Commit changes」をクリック

---

## ステップ2: AnthropicのAPIキーを取得

1. https://console.anthropic.com にアクセス
2. アカウント作成（またはログイン）
3. 左メニュー「API Keys」→「Create Key」
4. キーをコピーして手元に保管（`sk-ant-...` で始まる文字列）

※ APIは使った分だけ課金。1回の会話コストは約1〜3円程度。

---

## ステップ3: Vercelにデプロイ

1. https://vercel.com にアクセス
2. 「Sign up」→「Continue with GitHub」でGitHubアカウントと連携
3. 「Add New Project」をクリック
4. GitHubの `career-coach` リポジトリを選択
5. 「Import」をクリック

**環境変数の設定（重要）:**
6. 「Environment Variables」セクションで以下を入力:
   - Name: `ANTHROPIC_API_KEY`
   - Value: ステップ2でコピーしたキー（`sk-ant-...`）
7. 「Add」をクリック
8. 「Deploy」をクリック

---

## ステップ4: URLを息子さんに送る

デプロイ完了後、Vercelが自動的にURLを発行します。
例: `https://career-coach-abc123.vercel.app`

このURLを息子さんに送るだけで完了です。

---

## 注意事項

- APIキーは絶対にGitHubの公開ファイルに書かない（今回の構成では安全）
- Vercelの無料プランで十分動作する
- 会話履歴はブラウザを閉じるとリセットされる
