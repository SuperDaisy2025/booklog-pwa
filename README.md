# 積ん読ログ / BookLog PWA

カメラで本の表紙・バーコードを撮影して記録する読書ログPWA。

## ファイル構成

```
reading-log-pwa/
├── index.html      ← メインアプリ（これ1ファイルで動く）
├── manifest.json   ← PWAマニフェスト
├── sw.js           ← Service Worker（オフライン対応）
├── icon-192.png    ← アプリアイコン（別途用意）
└── icon-512.png    ← アプリアイコン（別途用意）
```

## GitHub Pagesへのデプロイ手順

1. GitHubで新しいリポジトリを作成（例: `booklog-pwa`）
2. 上記ファイルをすべてリポジトリのルートにpush
3. Settings → Pages → Branch: main / root → Save
4. `https://あなた.github.io/booklog-pwa/` でアクセス可能に

## 設定

アプリの⚙設定タブで以下を入力：

| 項目 | 内容 |
|------|------|
| Anthropic API Key | `sk-ant-...` (console.anthropic.com で取得) |
| GitHub Token | `ghp_...` (repo スコープ必要) |
| GitHub Repo | `username/booklog-data`（CSVを保存するリポジトリ） |
| CSV Path | `data/booklog.csv`（デフォルト） |

> ⚠️ APIキーはブラウザのlocalStorageに保存されます。
> 共有端末では使用しないでください。

## 機能

- 📷 **表紙撮影** → Claude APIが書名・著者・出版社を自動抽出
- ▦ **バーコード撮影** → ISBN認識 + Open Library APIで書籍情報補完
- 📍 位置情報の自動記録
- 📅 撮影日時の自動記録
- 📝 メモ入力
- 🐙 GitHub APIでCSVを直接コミット（自動同期）
- ⬇️ CSVローカルエクスポート
- 🌐 日英切替UI
- 📱 PWA（ホーム画面追加・オフライン対応）

## CSVフォーマット

```csv
id,date,mode,title,author,isbn,publisher,memo,lat,lng
```

## 将来の拡張（Phase 2）

ページ撮影 → OCRでテキスト抽出 → Claude APIでまとめ
→ `f-memo` フィールドにそのまま追加できる設計になっています。
