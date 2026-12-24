# gorgonia/gorgonia

⭐ 5,926 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/gorgonia/gorgonia) · [官网](https://gorgonia.org/) · 组织维护

**Go 语言的机器学习库：基于计算图实现自动微分与神经网络构建**

一个 Go 语言机器学习库，通过构建并执行计算图（AST）来计算多维数组的数学表达式，支持自动微分、符号微分、梯度下降优化与数值稳定化，并提供构建神经网络的辅助函数。定位偏底层，风格类似 Theano，目标是让 Go 开发者在熟悉环境中构建可部署的 ML 系统。限制：不支持分支/循环（非图灵完备），API 在 1.0 前不稳定，汇编加速仅限 AMD64，CUDA 上下文按 VM 绑定。安装通过 go get，需 Go 1.25+，采用修改版 Apache 2.0 许可（限制非 Significant Contributor 直接商业化牟利）。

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
- 计算图执行模型，无分支/循环的数学函数语言
- 内置 CUDA 支持，OpenCL 尚未支持
- 支持 linux/ARM64 等多平台，纯汇编加速仅限 AMD64

## 适用场景

- 在 Go 技术栈中构建生产环境机器学习系统
- 实验非标准深度学习方法（如进化算法、neo-hebbian 学习）
- 用计算图方式定义和求值多维数组数学表达式

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: Gorgonia is a library that helps facilitate machine learning in Go. Write and evaluate mathematical equations invol
> L14: * Can perform automatic differentiation
> L57: Gorgonia works by creating a computation graph and then executing it. Think of it as a programming language, but is


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e2d0ae0883b6` · [字段定义](../../DATASET.md)*
