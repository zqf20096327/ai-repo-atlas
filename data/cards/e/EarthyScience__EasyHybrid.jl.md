# EarthyScience/EasyHybrid.jl

⭐ 29 · Julia · MIT · 推送 2026-12-14 · [GitHub](https://github.com/EarthyScience/EasyHybrid.jl) · [官网](https://earthyscience.github.io/EasyHybrid.jl/stable/) · 组织维护

**为科研者提供神经网络与过程模型耦合的混合建模 Julia 框架**

EasyHybrid.jl 是一个 Julia 语言的混合建模框架，将神经网络与基于过程的机理模型集成：神经网络从环境协变量预测机理模型的参数，机理模型输出最终预测结果。支持部分参数全局学习、部分参数逐样本预测，自动处理两者集成。包已注册于 Julia General registry，通过 Pkg.add 安装；README 提供生态系统呼吸 Q10 模型的完整训练示例，projects/ 目录含更多示例。标注 Work in progress。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 神经网络预测机理模型参数、机理模型产出预测的混合建模路径
- 支持参数全局学习与逐样本预测两种模式
- 训练过程可配合 WGLMakie 生成交互式 train_board 图
- 注册于 Julia General registry，Pkg 一行安装

## 适用场景

- 构建生态呼吸等带机理约束的数据驱动模型
- 用神经网络从环境协变量学习过程模型参数
- 参考 projects/ 中的混合建模示例开展研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L20: `EasyHybrid.jl` provides a simple and flexible framework for hybrid modeling, enabling the integration of neural ne
> L80: The framework automatically handles the integration between neural networks and mechanistic models, making it easy 

## 星数曲线

```mermaid
xychart-beta
    title "EarthyScience/EasyHybrid.jl 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-26 29 → 2026-12-25 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `66fa044a9a48` · [字段定义](../../DATASET.md)*
