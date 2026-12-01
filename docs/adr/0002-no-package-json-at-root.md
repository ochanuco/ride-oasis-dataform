---
status: accepted
date: 2026-12-01
decision-makers:
  - ochanuco
---

# この repo は Dataform の定義だけを持ち、直下に package.json を置かない

## 要約

Dataform の core の版をどう固定するかに対して、`workflow_settings.yaml` の `dataformCoreVersion` で固定し、直下に `package.json` を置かない形を選び、`package.json` に `@dataform/core` を書く案を退けた。Dataform の CLI と Dataform repository が、依存を入れずにそのままコンパイルできるようにするためで、この repo に Dataform の定義のほかの道具を置けないことは受け入れる。

## 背景と課題

Dataform の core の版は、`workflow_settings.yaml` の `dataformCoreVersion` か、直下の `package.json` のどちらかで決める。`dataformCoreVersion` を指定すると、CLI は直下に `package.json` や `node_modules` があるとコンパイルを拒む。

## 判断の決め手

- 依存を入れずに、そのままコンパイルできること
- core の版を1か所で固定できること

## 検討した選択肢

1. `dataformCoreVersion` で固定し、直下に `package.json` を置かない
2. 直下の `package.json` に `@dataform/core` を書く

## 決定

選択肢 1 を選ぶ。core の版は `workflow_settings.yaml` の `dataformCoreVersion` で固定する。CI と手元のコンパイルは、`npx @dataform/cli@<同じ版> compile .` で行う。

### 結果

- 良い点: 依存の lock を持たずに、そのままコンパイルできる。
- 良い点: core の版が `workflow_settings.yaml` の1か所にまとまる。
- 悪い点: 直下に `package.json` を置けないので、Node の道具（lint や整形）を足すときは別のディレクトリに置く必要がある。
- 悪い点: CI の CLI の版と `dataformCoreVersion` を、手で合わせる必要がある。
