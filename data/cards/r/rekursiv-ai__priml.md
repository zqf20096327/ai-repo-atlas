# rekursiv-ai/priml

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rekursiv-ai/priml) · [官网](https://rekursiv.ai) · 组织维护

**为 ML 研究实验提供强类型可配置训练组件的 Python 库**

priml 提供用于训练实验的可组合构建块，涵盖模型定义、优化器、损失函数、评估指标、训练循环与实验脚手架、数据管线和推理辅助。关键机制包括：开放关键字参数沿模块树传递的 keyword bus、基于假张量追踪模型的计算成本核算（cost），可输出 FLOPs、显存占用、roofline 强度与利用率，并检查设备放置；支持 DataParallel/FullySharded 等并行策略的每步计价。以 Python 3.12+ 库形式发布于 PyPI，Apache-2.0 许可。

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

- 模型、优化器、损失、指标、训练循环、数据管线等模块化组件
- 基于 torch dispatch 追踪的 cost 计算，自动统计 FLOPs 与显存
- 支持 dynamic 符号追踪与 utilization/occupancy 分析
- 提供 FSDP 等并行策略的每步通信与内存计价

## 适用场景

- 对 ML 训练实验做 A/B 对比
- 在训练前估算模型的计算量与显存占用
- 评估并行策略下每 rank 的通信量与峰值内存

## 场景标签

 · 领域:机器学习/研究工具

## 证据(README 行号)

> L9: ML building blocks for training experiments.
> L26: - **train** -- the training loop and experiment scaffolding.

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/priml 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-24 55 → 2026-12-23 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8417abe5e567` · [字段定义](../../DATASET.md)*
