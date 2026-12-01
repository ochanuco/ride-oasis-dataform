# ride-oasis-dataform

[ride-oasis](https://github.com/ochanuco/ride-oasis) の補給地点 mart を作る Dataform の定義です。GCP project `ochanuco` の Dataform repository が、この repo の `main` を読みます。

## 層

Collector Worker が書いた raw と ops から、次の順に作ります。

- `definitions/sources`：次の3つの表を宣言する
  - `stores_raw.store_snapshots`
  - `stores_ops.runs`
  - `stores_ops.shard_results`
- `definitions/stg`：完全な回（`complete_runs`）と、チェーンごとの店舗の view を作る
- `definitions/mart`：`supply_points_mart.supply_points` を作る

閉店の判定には、すべての shard が成功した回（完全な回）を使い、不完全な回は使いません。閉店を検知した店舗は、3か月のあいだ `closed` として mart に残ります。

## チェーンを足す

1. `definitions/stg/stores_<チェーン>.sqlx` を足す。
2. `definitions/stg/stores_all.sqlx` に `UNION ALL` を1行足す。

## 手元でのコンパイル

```bash
npx @dataform/cli@3.0.46 compile .
```

この repo の直下には `package.json` を置きません。`workflow_settings.yaml` の `dataformCoreVersion` と両立しないためです。
