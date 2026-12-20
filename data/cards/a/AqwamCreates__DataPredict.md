# AqwamCreates/DataPredict

⭐ 27 · Lua · 推送 2026-12-09 · [GitHub](https://github.com/AqwamCreates/DataPredict) · [官网](https://aqwamcreates.github.io/DataPredict/) · 个人维护

**面向 Roblox/Lua 开发者的机器学习与强化学习模型库**

以 Lua 编写的机器学习、深度学习与强化学习库（Aqwam-MDRLL），提供 110 个模型，覆盖回归、分类、聚类、深度/表格强化学习、序列建模、过滤、异常检测、推荐与生成等类型。约 92% 模型支持在线学习，默认先离线/批量训练再切换到在线/增量训练。不含降维算法与树模型，作者说明原因是其计算开销大且不适合游戏场景。维护者已将项目置于维护/暂停状态，已发布功能保持可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 110 个模型，覆盖 11 种模型类型（回归/分类/强化学习等）
- 约 92% 模型支持在线学习，首训后切换增量训练
- 使用 reverse-mode 自动微分与 lazy differentiation
- 深度学习支持卷积、池化、嵌入、dropout 与激活层

## 适用场景

- 在 Roblox 游戏中接入分类或回归预测
- 为游戏智能体训练强化学习策略
- 用异常检测模型给游戏内事件打分
- 用推荐模型做用户-物品匹配

## 场景标签

`强化学习` `推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L12: Aqwam's Machine, Deep And Reinforcement Learning Library (Aqwam-MDRLL)
> L42: |Regression|Continuous Value Prediction|23|
> L45: |Deep Reinforcement Learning|State-Action Optimization Using Neural Networks|26|

## 星数曲线

```mermaid
xychart-beta
    title "AqwamCreates/DataPredict 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-21 27 → 2026-12-20 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5f8c58024ed3` · [字段定义](../../DATASET.md)*
