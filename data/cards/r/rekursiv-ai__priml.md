# rekursiv-ai/priml

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/rekursiv-ai/priml) · [官网](https://rekursiv.ai) · 个人维护

**为 ML 研究者提供强类型可配置的训练实验构建块**

面向 A/B 测试式 ML 研究的 Python 库（要求 Python 3.12+，Apache-2.0），按模块划分提供模型定义、优化器、损失函数、评估指标、训练循环与实验脚手架、数据管线及推理工具。所有模块通过关键字参数总线向下传递配置；内置理论计算成本分析，可按设备 roofline 输出 FLOPs/字节/利用率表；附 nanochat、sudoku 等基线实验示例。通过 uv 或 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型/优化器/损失/指标/训练循环/数据管线等模块化构建块
- 关键字参数总线在模块树中传递配置
- 理论计算成本分析：按设备 roofline 输出强度与利用率（如 H100 BF16）
- 内置基线实验（nanochat、sudoku）可直接加载配置

## 适用场景

- 搭建可对比的训练实验做 A/B 测试
- 训练前估算模型的 FLOPs 与内存占用
- 复用类型化的训练循环与数据管线搭建新模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: ML building blocks for training experiments.
> L22: - **optimizers** -- optimizer implementations for training.
> L26: - **train** -- the training loop and experiment scaffolding.

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/priml 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-26", "2026-12-07"]
    y-axis "stars" 51 --> 57
    line [52, 55, 56, 56]
```

2026-11-07 52 → 2026-12-07 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `465792635d33` · [字段定义](../../DATASET.md)*
