# tesla-range-map

Teslaの航続距離データを地図上に可視化するWebアプリケーションです。

## 概要

車種・気温・走行速度などの条件に応じたTesla車の実用航続距離を、インタラクティブなマップ上で確認できます。

## 機能

- 車種別の航続距離表示（Model S / Model 3 / Model X / Model Y / Cybertruck）
- 気温・エアコン使用による航続距離への影響をシミュレーション
- 充電スポット（Supercharger）のマップ表示
- 出発地点から到達可能なエリアの範囲表示

## 技術スタック

- Frontend: React + TypeScript
- Map: Mapbox GL JS / Leaflet
- Data: Tesla公式スペック + 実走行データ

## セットアップ

```bash
git clone https://github.com/sho-inoue06/tesla-range-map.git
cd tesla-range-map
npm install
npm run dev
```

## ライセンス

MIT
