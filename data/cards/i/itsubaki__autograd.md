# itsubaki/autograd

⭐ 28 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/itsubaki/autograd) · [官网](https://pkg.go.dev/github.com/itsubaki/autograd) · 个人维护 · 中文 README

**Go 语言的自动微分库，支持反向/双重反向传播**

用 Go 实现的自动微分库：通过 Variable 与函数算子（F.MulC/F.Pow/F.Sin 等）构建计算图，调用 Backward 计算梯度，示例覆盖复合函数求导、梯度下降优化、深度学习训练（含 DataLoader/批量训练）、双重反向传播、NoGrad 与 Test 模式，并可将计算图导出为 Graphviz dot 图。README 注明函数实例不可复用，双重反向传播仅支持部分函数。面向需要在 Go 中做微分/训练的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持反向传播与双重反向传播（后者仅限部分函数）
- 提供 DataLoader 与深度学习训练示例
- 计算图可导出为 Graphviz dot 可视化
- 支持 NoGrad 与 Test 模式

## 适用场景

- 在 Go 项目中计算函数梯度
- 用梯度下降求解优化问题
- 在 Go 中搭建小型深度学习训练流程

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: An automatic differentiation library in Go.
> L37: ### Deep Learning

## 星数曲线

```mermaid
xychart-beta
    title "itsubaki/autograd 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-14", "2026-12-20"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-21 27 → 2026-12-20 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `eb8158b049de` · [字段定义](../../DATASET.md)*
