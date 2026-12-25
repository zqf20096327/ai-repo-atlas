# AMAP-ML/LoopArena

⭐ 158 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AMAP-ML/LoopArena) · [官网](https://amap-ml.github.io/LoopArena/) · 组织维护 · 中文 README

**评测 LLM 作为运行时控制器引导编码 agent 能力的基准**

阿里 AMAP DreamX 团队发布的基准，测量模型指导独立编码 agent 的运行时控制能力：被测模型作为 Controller 阅读 Reporter 汇总的进度证据，决定 Worker 下一步动作并判断何时停止。含三类设置：160 道单选 Loop Contract 题目、80 个精简与 80 个完整编码任务（跨 SCBench/BeyondSWE/LoopsBench），以合同准确率与严格成功率计分，附带八款 Controller 的排行榜。Apache-2.0 许可，要求 Python 3.10+。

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

- 三类评测设置：Type I 单选决策、Type II/III Controller-Worker 编码任务
- 覆盖 SCBench、BeyondSWE、LoopsBench 共 80 组配对任务
- 提供八款 Controller 模型的排行榜与成本估算
- Controller-Worker-Reporter 三角色 harness 与源生终端评估

## 适用场景

- 评测不同 LLM 作为编码 agent 运行时控制器的表现
- 对比各模型在 Loop 工程任务上的成功率与推理成本
- 复现论文中的基准实验并扩展任务集

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **LoopArena** measures how well a model can guide a separate coding agent.
> L37: |Setting|Controller task|Scope|Size|Metric|
> L60: We evaluated eight Controllers on all 160 Type I questions and 80 paired

## 星数曲线

```mermaid
xychart-beta
    title "AMAP-ML/LoopArena 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 154 --> 159
    line [155, 156, 157, 158, 158]
```

2026-11-26 155 → 2026-12-25 158（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0d52ca703993` · [字段定义](../../DATASET.md)*
