# 花粉予兆 配信コントローラー

花粉飛散予測データに基づいて、デジタル広告の配信量を自動最適化するダッシュボードツール。

## デモ

GitHub Pagesにデプロイ後、以下のURLでアクセスできます:
```
https://{your-username}.github.io/{repo-name}/
```

## 機能

### 週間シーズナリティ
- 7都市（東京・大阪・名古屋・福岡・仙台・広島・札幌）の花粉飛散実績を週単位で表示
- 飛散量に応じて自動で配信ティア（OFF→STANDBY→BOOST→MAX→SURGE）を判定
- 基準予算 × 配信係数で週間デジタル配信予算を自動算出
- 動画広告 / ディスプレイ広告 / リスティング広告の配分を自動最適化

### 24時間デイパート
- エリア × 週を選択して、その期間の実際の24時間飛散パターンを表示
- 時間帯別（深夜・早朝・午前・昼午後・夕方・夜）の配信予算を自動配分
- 都市ごとに異なる飛散パターン（東京は午後集中型、仙台は終日型など）に対応

## データソース

| データ | ソース | コスト |
|--|--|--|
| 花粉飛散量（1時間単位） | ポールンロボ API | 無料 |
| 週間天気予報 | 気象庁 JSON | 無料 |

- ポールンロボ: `https://wxtech.weathernews.com/opendata/v1/pollen`
- 気象庁: `https://www.jma.go.jp/bosai/forecast/data/forecast/{エリアコード}.json`

## デプロイ方法

### GitHub Pages

1. このリポジトリをGitHubにpush
2. Settings → Pages → Source: `main` branch, `/ (root)` を選択
3. Save → 数分後にURLが発行される

```bash
git init
git add .
git commit -m "花粉予兆 配信コントローラー"
git remote add origin https://github.com/{your-username}/{repo-name}.git
git push -u origin main
```

### ローカルで確認

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .
```

`http://localhost:8000` でアクセス。

## 技術スタック

- React 18 (CDN)
- Recharts (CDN)
- Babel Standalone (CDN)
- 単一HTMLファイル（サーバー不要）

## 配信ティア基準

| ティア | 週間飛散量 | 配信係数 | 動画 | Display | Listing |
|--|--|--|--|--|--|
| OFF | 0-3 | ×0.3 | 15% | 35% | 50% |
| STANDBY | 4-10 | ×0.5 | 25% | 40% | 35% |
| BOOST | 11-30 | ×0.8 | 40% | 35% | 25% |
| MAX | 31-60 | ×1.0 | 50% | 30% | 20% |
| SURGE | 61+ | ×1.2 | 55% | 30% | 15% |

## ライセンス

MIT
