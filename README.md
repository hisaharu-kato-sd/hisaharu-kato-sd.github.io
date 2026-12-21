# hisaharu-kato-sd.github.io

GitHub Pages（https://hisaharu-kato-sd.github.io/）で公開しているリポジトリです。

## 公開中のアプリ

| アプリ | URL | 備考 |
| --- | --- | --- |
| ムードメーター | https://sd-mood-meter.vercel.app/ | チームの気分をリアルタイムに共有するアプリ。Vercelで運用中 |

## ディレクトリ構成

```
.
├── index.html               # トップページ（ムードメーターへのリンク）
└── mood-meter-app/
    ├── index.html           # 旧URL。Vercel版へリダイレクト
    ├── dist/index.html      # 旧URL。Vercel版へリダイレクト
    └── tmp/                 # Vercel移行前のソース一式（退避用）
```

- ムードメーターはVercelへ移行済みです。GitHub Pages側の旧URL（`/mood-meter-app/`、`/mood-meter-app/dist/`）は、Vercel版へリダイレクトします。
- `mood-meter-app/tmp/` は移行前のソースを退避したものです。詳細は [mood-meter-app/tmp/README.md](mood-meter-app/tmp/README.md) を参照してください。

## デプロイ

`main` ブランチの内容がそのままGitHub Pagesで公開されます（ビルド工程はありません）。
