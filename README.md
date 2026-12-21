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
    └── dist/index.html      # 旧URL。Vercel版へリダイレクト
```

- ムードメーターはVercelへ移行済みです。GitHub Pages側の旧URL（`/mood-meter-app/`、`/mood-meter-app/dist/`）は、Vercel版へリダイレクトします。
- ムードメーターのソースはこのリポジトリにはありません（Vercel側で管理）。

## デプロイ

`main` ブランチの内容がそのままGitHub Pagesで公開されます（ビルド工程はありません）。
