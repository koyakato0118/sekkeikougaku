# 設計工学1 過去問対策 - Vercel配布用

このフォルダは、ビルド不要の静的サイトです。`index.html`、授業資料PDF、過去問PDFを同じ構成のまま配置しています。

## 最も簡単な公開方法

1. `vercel-upload-progress.zip` を用意する（同じ場所に作成済み）。
2. [Vercel Drop](https://vercel.com/drop) を開く。
3. ZIPを画面へドロップする。
4. プロジェクト名を決めて `Deploy` を選ぶ。

## Vercel CLIを使う場合

このフォルダをカレントディレクトリにして、次を実行します。

```powershell
vercel --prod
```

静的HTML/CSS/JavaScriptだけで構成しているため、Framework Presetは `Other`、Build Commandは空欄で問題ありません。

## ファイル構成

- `index.html`: サイト本体
- `過去問PDF/`: ページ内に埋め込む過去問PDF
- `*.pdf`: 授業資料
- `vercel.json`: Vercel用設定
