# Mood Meter App

> **注意**
> このディレクトリは、Vercel移行前のソースを退避したものです。運用中のアプリは https://sd-mood-meter.vercel.app/ で、そのソースはこのリポジトリにはありません。ここを変更しても運用中のアプリには反映されません。

## 概要

チームメンバーがそれぞれの気分を10x10のムードメーター上で選び、チーム全体の平均エネルギー・平均快適度をリアルタイムに共有するアプリです。

## 機能

- **名前の登録**: 初回アクセス時に名前を入力します。名前は他のユーザーに表示され、`localStorage`（`moodMeterUserName`）に保存されます。変更するときは `localStorage` を削除してください。
- **気分の選択**: 縦軸がエネルギー（上が高い）、横軸が快適度（右が高い）の10x10グリッドから感情を1つ選びます。エネルギー・快適度はそれぞれ1〜10で表されます。
- **リアルタイム共有**: WebSocket（`wss://moodmeterwebsockt.vercel.app/api/ws`）経由で、接続中のユーザーと選択内容が同期されます。他のユーザーの選択は、グリッド上に色付きの点で表示されます。
- **チーム統計**: 全員の選択から、平均エネルギー・平均快適度とそれぞれの標準偏差を表示します。
- **統計のコピー**: チーム統計の横の「コピー」ボタンで、統計の行を太字の書式付き（`text/html`）とプレーンテキスト（`text/plain`）の両方でクリップボードにコピーします。Slack・Googleドキュメントなどには太字のまま貼り付けられます。
- **セッションの自動終了**: 30分経過するとウィンドウを閉じます（約25分経過時に予告を表示）。`localhost` / `127.0.0.1` で開いた場合は開発モードとなり、自動終了は無効です。

## 主なファイル

| ファイル | 内容 |
| --- | --- |
| `src/components/MoodMeter.jsx` | 画面全体（名前登録、グリッド、選択結果の表示） |
| `src/components/EmotionGrid.jsx` | 10x10の感情グリッド |
| `src/components/EmotionStatistics.jsx` | チーム統計とコピーボタン |
| `src/components/UserList.jsx` | 接続中のユーザー一覧 |
| `src/components/WindowManager.jsx` | 30分のセッションタイマー |
| `src/components/useMoodMeterSocket.jsx` | WebSocket接続と選択内容の同期 |

## 使用技術

- React 19
- Vite 8
- Tailwind CSS 3
- lucide-react（アイコン）

## ローカルでの確認

```bash
cd mood-meter-app/tmp
npm install
npm run dev
```

`http://localhost:3000` で開きます。

退避時にエントリの `index.html` がこのディレクトリから外れているため、そのままでは `npm run dev` / `npm run build` は動きません。動かす場合は、`public/index.html` をこのディレクトリ直下へコピーし、`<div id="root"></div>` の後に `<script type="module" src="/src/index.jsx"></script>` を追加してください。

## デプロイ

退避後はデプロイしていません。`.github/workflows/deploy.yml` はGitHub Pagesへデプロイしていた頃の設定で、このディレクトリ内にあるため実行されません。

## ライセンス

MIT
