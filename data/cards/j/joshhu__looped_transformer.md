# joshhu/looped_transformer

⭐ 3 · HTML · 推送 2026-12-01 · [GitHub](https://github.com/joshhu/looped_transformer) · [官网](https://josh.hu/looped_transformer/) · 个人维护 · 中文 README

**以圖解與實測數據說明 Thinking Machines 迴圈式 transformer 模型的網頁**

一個單頁 HTML 資料視覺化專案，圖解 Thinking Machines Lab 的研究模型 TML-d24-varloop-research：24 層多模態 MoE transformer，中段 12 層可重複執行。內容涵蓋迴圈機制、訓練時抽圈數方式、從 safetensors 檔頭驗算參數量、模型卡 53 項官方評測的圈數成績對比，以及作者在 NVIDIA DGX Spark 上以 llama.cpp 實測的生成速度與合成題正確率。附 CLI 工具可重新抓取資料、解析評測表並重建網頁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六章節圖解頁面，數字全部來自倉庫內 data/ 檔案，圖表可用游標交互查看
- 只讀 safetensors 檔頭即可驗算總參數、active 參數與每圈增量
- 提供 realeval.py 在真模型上按圈數量測速度與正確率（direct/think 兩種模式）
- 單一 HTML 檔、手寫 SVG 圖表、無第三方圖表函式庫

## 适用场景

- 想理解 variable-loop / 迴圈式 transformer 的運作機制
- 查看該模型在不同圈數下的評測成績與實測速度
- 在本地 llama.cpp 環境復現迴圈圈數的實測流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: 用程式與圖表說明 Thinking Machines Lab 的研究模型
> L13: 網頁是一份由上往下讀的圖解，共六個章節。所有數字都來自本庫 `data/` 裡的檔案，圖表可以用游標查看細節。
> L22: |使用前要知道的事|研究用定位、硬體需求、圈數的設定方式，以及這份實測的侷限||

## 星数曲线

```mermaid
xychart-beta
    title "joshhu/looped_transformer 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3da982da8132` · [字段定义](../../DATASET.md)*
