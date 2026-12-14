# 住宅ローン返済シミュレーター

ARCHI homelife 用の住宅ローン返済シミュレーター（岡山版）。GitHub Pages で公開し、iPhone・iPad はホーム画面に追加して使う。

- `index.html` … ツール本体（全エリア共通。銀行名や地名は入れない）
- `rates.json` … 載せる金融機関と金利、店舗・担当の初期値。毎月更新する（手順は UPDATE.md）
- `sw.js` / `manifest.webmanifest` / `icons/` … ホーム画面アプリ化・オフライン用
- `HANDOFF.md` … 別エリア版の作り方と、使う人に必要な設定
