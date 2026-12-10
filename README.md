# 住宅ローン返済シミュレーター

ARCHI homelife 社内用の住宅ローン返済シミュレーター。GitHub Pages で公開し、iPhone・iPad はホーム画面に追加して使う。

- `index.html` … ツール本体（金利データが読めないときは埋め込みの値で動く）
- `rates.json` … 金融機関の金利。毎月更新する（手順は UPDATE.md）
- `sw.js` / `manifest.webmanifest` / `icons/` … ホーム画面アプリ化・オフライン用
