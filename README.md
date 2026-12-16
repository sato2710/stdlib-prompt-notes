# Standard Library & Prompt Recipes

Python 標準ライブラリ（`csv`, `sqlite3`, `tkinter`, `math` 等）および Excel VBA の汎用プロンプト・設計テンプレート集です。

## ファイル構成
- `index.html` : 閲覧専用ビューア（外部CDN不使用・入力フォームなし・ワンクリックコピー機能のみ）
- `prompts.md` : プロンプト本文データ（`## [カテゴリ] タイトル` で区切ると自動的にカード化されます）
- `.nojekyll` : GitHub Pages 即時反映用フラグファイル

## 初回セットアップ（GitHub Pages 公開）
1. GitHub で新規 **Public** リポジトリ（例: `stdlib-prompt-notes`）を作成する。
2. 本フォルダの 4 ファイル（`index.html`, `prompts.md`, `.nojekyll`, `README.md`）をアップロードして Commit する。
3. リポジトリの **Settings > Pages** を開き、Source を `Deploy from a branch`、Branch を `main` / `/(root)` に設定して Save する。
4. `https://<ユーザー名>.github.io/stdlib-prompt-notes/` で閲覧可能になる。

## iPhone からの日常更新（約15秒）

### 方法A：公式 GitHub iOS アプリ（推奨・トークン管理不要）
1. iPhone に公式 **GitHub** アプリをインストールしてサインインし、このリポジトリを Star または Pin する。
2. 追加したい汎用仕様プロンプトをコピーし、アプリで `prompts.md` を開く。
3. 右上の `…` から **Edit（編集）** を選び、先頭に `## [Python] タイトル` の見出しを付けてペーストし、右上の Commit ボタンを押す。
4. 約 15〜20 秒後に公開ページの「最新を再読込」を押すと反映される。

### 方法B：iPhone「ショートカット」アプリで1タップ上書き更新（上級向け）
1. GitHub の **Settings > Developer settings > Personal access tokens > Fine-grained tokens** で、対象リポジトリをこのリポジトリ 1 つだけに限定し、Repository permissions の `Contents` のみ `Read and write` にしたトークンを発行する。
2. iPhone「ショートカット」アプリで以下のアクションを組むと、クリップボードの内容で `prompts.md` を更新できる：
   - `URLの内容を取得`（GET `https://api.github.com/repos/<USER>/<REPO>/contents/prompts.md`、ヘッダ `Authorization: Bearer <TOKEN>`）から現在の `sha` を取得
   - クリップボード（または追記テキスト）を `Base64エンコード`（改行なし）
   - `URLの内容を取得`（PUT `https://api.github.com/repos/<USER>/<REPO>/contents/prompts.md`、JSONボディ `{"message":"update notes","content":"<BASE64>","sha":"<SHA>"}`）
