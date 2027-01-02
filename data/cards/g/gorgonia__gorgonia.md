# gorgonia/gorgonia

⭐ 5,923 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/gorgonia/gorgonia) · [官网](https://gorgonia.org/) · 组织维护

**Go 语言的机器学习计算图库：自动微分与神经网络构建**

一个用于 Go 环境的机器学习库，通过构建和执行计算图来编写和求解多维数组数学表达式，支持自动微分、符号微分、梯度下降优化与数值稳定化。提供静态图（TapeMachine）与 define-by-run（EagerMachine）两种执行模式，后者仅支持 CPU。内置 CUDA 支持，支持多平台（linux/windows/darwin/freeBSD 多架构）。面向熟悉 Go 技术栈、想在熟悉环境中构建生产级机器学习系统的开发者；API 在 1.0 版前不稳定，需 Go 1.25+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 支持自动微分、符号微分与梯度下降优化
- 提供静态图（TapeMachine）与 define-by-run（EagerMachine）两种执行模式
- 内置 CUDA/GPGPU 计算支持
- 跨多平台运行：linux/windows/darwin/freeBSD 多架构

## 适用场景

- 在 Go 技术栈中构建生产级机器学习系统
- 探索非标准深度学习与神经网络方法（进化算法等）
- 用计算图方式编写和求解多维数组数学表达式

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: Gorgonia is a library that helps facilitate machine learning in Go. Write and evaluate mathematical equations invol
> L14: * Can perform automatic differentiation
> L18: * Provides a number of convenience functions to help create neural networks

## 星数曲线

```mermaid
xychart-beta
    title "gorgonia/gorgonia 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5922 --> 5928
    line [5926, 5927, 5926, 5924, 5923, 5923]
```

2026-12-24 5,926 → 2027-01-02 5,923（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e2a26b07c291` · [字段定义](../../DATASET.md)*
