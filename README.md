# kernel-site

[`InterfaceX-co-jp/kernel`](https://github.com/InterfaceX-co-jp/kernel) の社外向け紹介ページ。
GitHub Pages で公開。本体 (`kernel`) は private。

## 編集

`index.html` を書き換えて main に push すると GitHub Actions (`.github/workflows/pages.yml`) が走り、Pages に自動デプロイされる。

## デザイン

- Fraunces (display, Google Fonts)
- JetBrains Mono (body, Google Fonts)
- 単一 HTML / inline CSS / フレームワーク不使用

## 同期

kernel repo の `site/` が source of truth。kernel 側で更新したら手動 or 自動 (kernel 側 workflow) でここへ反映する。
