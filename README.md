# Drive Rec ドキュメント

Drive Recアプリのサポートサイトです。MkDocsを使用してGitHub Pagesで公開しています。

## ローカルでの開発

### 必要なもの

- Python 3.x
- pip

### セットアップ

```bash
cd driving-doc
pip install -r requirements.txt
```

### ローカルサーバー起動

```bash
mkdocs serve
```

ブラウザで http://127.0.0.1:8000 を開いてプレビューできます。

### ビルド

```bash
mkdocs build
```

`site/` ディレクトリに静的ファイルが生成されます。

## デプロイ

`main`ブランチにプッシュすると、GitHub Actionsが自動的にGitHub Pagesにデプロイします。

## ファイル構成

```
driving-doc/
├── mkdocs.yml          # MkDocs設定ファイル
├── requirements.txt    # Python依存関係
├── docs/
│   ├── index.md           # ホームページ
│   ├── privacy-policy.md  # プライバシーポリシー
│   ├── terms-of-service.md # 利用規約
│   └── contact.md         # お問い合わせ
└── .github/
    └── workflows/
        └── deploy.yml     # GitHub Actions設定
```

## 公開URL

https://masucchi.github.io/driving-log/
