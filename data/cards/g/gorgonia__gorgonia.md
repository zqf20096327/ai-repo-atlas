# gorgonia/gorgonia

⭐ 5,926 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/gorgonia/gorgonia) · [官网](https://gorgonia.org/) · 组织维护

**Go 语言的机器学习库：计算图+自动微分**

面向 Go 开发者的机器学习库，通过构建并执行计算图来编写和求解涉及多维数组的数学表达式。支持自动微分、符号微分、梯度下降优化与数值稳定化，并提供构建神经网络的辅助函数。定位偏底层（类似 Theano），目标是让熟悉 Go 技术栈的开发者在同一环境中构建生产级机器学习系统。通过 go get 安装，兼容 Go modules，要求 Go 1.25+。许可证为 Apache 2.0 的变体，对直接商业盈利有限制条款。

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

- 支持自动微分与符号微分
- 支持梯度下降优化与数值稳定化
- 内置 CUDA/GPGPU 计算支持（OpenCL 尚未支持）
- 支持 linux/ARM64 等多平台运行

## 适用场景

- 在 Go 技术栈中直接构建机器学习系统而无需切换语言
- 训练和部署神经网络模型
- 探索非标准深度学习方法（如进化算法、neo-hebbian 学习）

## 场景标签

 · 领域:机器学习框架/深度学习

## 证据(README 行号)

> L10: Gorgonia is a library that helps facilitate machine learning in Go. Write and evaluate mathematical equations invol
> L14: * Can perform automatic differentiation
> L57: Gorgonia works by creating a computation graph and then executing it. Think of it as a programming language, but is

## 星数曲线

```mermaid
xychart-beta
    title "gorgonia/gorgonia 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5925 --> 5928
    line [5926, 5927, 5926, 5926]
```

2026-12-24 5,926 → 2026-12-27 5,926（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c7afbf4544e8` · [字段定义](../../DATASET.md)*
