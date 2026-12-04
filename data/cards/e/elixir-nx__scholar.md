# elixir-nx/scholar

⭐ 499 · Elixir · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/elixir-nx/scholar) · 组织维护

**给 Elixir 开发者的传统机器学习算法库**

Scholar 是构建在 Nx 之上的 Elixir 传统机器学习库，实现分类、回归、聚类、降维、指标与预处理等算法，深度学习场景指向姊妹项目 Axon。面向 Elixir/Nx 生态开发者，通过 mix.exs 依赖或 notebook 中的 Mix.install 安装。推荐配置 EXLA 编译后端，多个算法使用循环、依赖 JIT 编译以提升内存效率，支持将客户端设为 :cuda 或 :rocm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现分类、回归、聚类、降维、指标、预处理等算法
- 构建于 Nx 之上，可配置 EXLA 等编译后端
- 客户端支持 :cuda / :rocm 配置
- 支持在代码 notebook 中通过 Mix.install 使用

## 适用场景

- 在 Elixir 项目中训练分类、回归、聚类模型
- 对 Nx 数值数据做降维、指标计算与预处理
- 在 notebook 环境中运行传统机器学习实验

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L3: Traditional machine learning tools built on top of Nx. Scholar implements
> L4: several algorithms for classification, regression, clustering, dimensionality

## 星数曲线

```mermaid
xychart-beta
    title "elixir-nx/scholar 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 496 --> 501
    line [498, 497, 498, 499, 500, 499, 499]
```

2026-11-01 498 → 2026-12-04 499（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `539898930774` · [字段定义](../../DATASET.md)*
