# 立志LP - Cloudflare Pages デプロイ手順

## 前提
- 前回作ったLPのHTML/CSS/JSをこのフォルダに置く
- `index.html` がルートにあること（必須）

---

## Step 1: LPファイルを配置

1. 前回Claude Codeで作ったLPの `index.html` をこのフォルダにコピー
2. CSS/JS/画像がある場合は同じフォルダに配置
3. `index.html` 内のパスが正しいか確認

---

## Step 2: GitHubリポジトリを作成・プッシュ

### 2-1. ターミナルでこのフォルダに移動

```bash
cd "/Users/makotoshirai/Library/Mobile Documents/iCloud~md~obsidian/Documents/MyBrain/03 Projects/00_Products/01_コンテンツビジネスの立志/lp-立志-pages"
```

### 2-2. Git初期化＆初回コミット

```bash
git init
git add .
git commit -m "Initial: 立志LP"
```

### 2-3. GitHubで新規リポジトリ作成

1. https://github.com/new にアクセス
2. リポジトリ名を入力（例：`risshi-lp`）
3. **Public** を選択
4. **Create repository** をクリック（README等は追加しない）

### 2-4. リモート追加＆プッシュ

```bash
git remote add origin https://github.com/【あなたのユーザー名】/【リポジトリ名】.git
git branch -M main
git push -u origin main
```

※ `【あなたのユーザー名】` と `【リポジトリ名】` を実際の値に置き換える

---

## Step 3: Cloudflare Pages でデプロイ

### 3-1. Cloudflareダッシュボードへ

1. https://dash.cloudflare.com にアクセス
2. 左メニュー **Workers & Pages** をクリック
3. **Create** → **Pages** → **Connect to Git**

### 3-2. GitHub連携

1. **GitHub** を選択
2. 必要に応じてGitHub認証
3. **リポジトリを選択** → 先ほど作成したリポジトリ（例：risshi-lp）を選ぶ
4. **Begin setup** をクリック

### 3-3. ビルド設定（静的HTMLの場合）

| 項目 | 設定値 |
|------|--------|
| **Project name** | `risshi-lp` など（URLの `xxx.pages.dev` になる） |
| **Production branch** | `main` |
| **Framework preset** | `None` |
| **Build command** | 空欄 |
| **Build output directory** | `/` または `dist`（index.htmlがある場所） |

※ index.html がリポジトリルートにある場合 → **Build output directory** は `/`

### 3-4. デプロイ実行

1. **Save and Deploy** をクリック
2. 1〜2分待つ
3. 完了後、`https://プロジェクト名.pages.dev` でアクセス可能

---

## 今後の更新

LPを修正したら：

```bash
git add .
git commit -m "LP更新"
git push
```

プッシュするたびにCloudflare Pagesが自動で再デプロイされます。
