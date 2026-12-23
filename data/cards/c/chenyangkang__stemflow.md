# chenyangkang/stemflow

⭐ 26 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/chenyangkang/stemflow) · [官网](https://chenyangkang.github.io/stemflow/) · 个人维护

**面向生态科研的时空自适应建模与预测 Python 工具包**

stemflow 实现 AdaSTEM（自适应时空探索模型）的 Python 工具包：按 split-apply-combine 思路，用 Quadtree/球面四叉树切分数据，对各时空子块（stixel）分别训练后聚合集成预测，支持二分类、回归与 Hurdle 任务，底座模型兼容 sklearn 风格 BaseEstimator（含 XGBoost、Maxent）。典型用途是基于 eBird 公民科学调查数据做物种日丰度估计。提供懒加载与数据库查询以降低并行计算的内存占用，含执行监控、校准调优包装器与交互式网格可视化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Quadtree/球面四叉树时空切分 + 集成聚合预测
- 支持二分类、回归、Hurdle 任务与 sklearn 风格自定义底座模型
- 懒加载/数据库查询/memmap 后端降低内存占用
- plotly 交互式球面网格图与时空动态可视化

## 适用场景

- 基于 eBird 调查数据估计物种日丰度并绘制动态地图
- 时空点值的分类/回归/Hurdle 预测
- 大数据量下的低内存并行模型训练

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L48: **stemflow** is a toolkit for Adaptive Spatio-Temporal Exploratory Model (AdaSTEM \[1, 2\]) in Python. Typical usag
> L64: |:white_check_mark: Spatiotemporal modeling & prediction|:white_check_mark: User-defined 2D spatial indexing (CRS)|
> L66: |:white_check_mark: Plot spatiotemporal dynamics|:white_check_mark: User-defined temporal indexing|:white_check_mar

## 星数曲线

```mermaid
xychart-beta
    title "chenyangkang/stemflow 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-24 26 → 2026-12-23 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7dcb9f78201e` · [字段定义](../../DATASET.md)*
