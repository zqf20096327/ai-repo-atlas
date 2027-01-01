# likeslines-maker/SlidingRank

⭐ 51 · C# · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/likeslines-maker/SlidingRank) · [官网](https://principium.pro) · 个人维护

**.NET 数值与表格 ML 推理加速库：查表分解替代标量循环**

面向高吞吐 .NET 服务的数值/搜索/解析/ML 原语集合，包含 SIMD 数学、零分配 UTF-8/CSV 摄取、Barrett 式快速除法、编译表达式引擎 FastCalc、嵌入矩阵的精确/kNN/ANN（LSH+重排）检索，以及基于量化哈希查表加 kNN 回退的分类器。核心无第三方运行时依赖，目标框架 .NET 8.0，通过 NuGet 分发，基准项目独立于包发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 有限域查找表 + 滑动数字块 + SIMD 累加的数值加速路径
- Random-Hyperplane LSH 候选生成 + 精确重排的嵌入 ANN 检索
- 量化哈希查表 + LSH kNN 回退的分类器，输出校准概率
- 零分配 UTF-8 行/CSV 流式解析与 HiggsFastBatchLoader

## 适用场景

- 高吞吐 .NET 服务中优化热点数值循环与 GC 压力
- 低维表格数据的分类推理与概率输出
- 嵌入向量的精确、kNN 与 ANN 相似度检索
- 直接从字节流解析 UTF-8 数值/CSV 数据

## 场景标签

 · 领域:开发库/数值计算与机器学习推理

## 证据(README 行号)

> L3: **High‑performance numeric, search, parsing and ML primitives for .NET** — SIMD math, dense embedding matrices, Rand
> L53: |`SlidingRank.ML`|`SlidingML`, `SlidingClassifier`, `SlidingLookupModel{Float,Double}`, `LshIndex`, `SlidingProject

## 星数曲线

```mermaid
xychart-beta
    title "likeslines-maker/SlidingRank 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-30 51 → 2027-01-01 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c93173b89280` · [字段定义](../../DATASET.md)*
