# tmlr-group/AlphaHebe

⭐ 96 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/tmlr-group/AlphaHebe) · [官网](https://alphahebe.org/) · 组织维护 · 中文 README

**从任务反馈优化 agent harness 与模型权重的研究系统**

AlphaHebe 面向 LLM agent 开发者提供反馈驱动的迭代优化流程：运行时产出轨迹与反馈后，系统执行诊断、提出 harness 编辑（提示词、技能、工作流、源码）或模型更新（SFT/DPO/GRPO 等训练配置）、评估候选并在预算内选择下一版本，全程保留带版本、分数与血缘的运行历史，支持多节点分布式训练（经 verl）。安装需 Conda 与 Python 3.10+，依赖锁定到精确提交，示例任务为 ALE-Bench 与三个数学任务。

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

- 优化目标覆盖提示词、技能、工作流、源码与模型 checkpoint
- harness 优化方法含 GEPA/ComBEE、TextGrad、SkillOpt、Meta-Harness、AFlow
- 模型优化提供 SFT/DPO/GRPO/CoDaPO/RewardFlow/OPD 训练配置
- 经 verl 支持多节点 SFT 与 GRPO 分布式训练

## 适用场景

- 对已有 agent harness 做提示词与工作流的自动化迭代优化
- 用偏好优化方法（DPO/GRPO 等）从任务轨迹更新模型
- 在固定预算内跟踪候选版本的评估分数与版本血缘

## 场景标签

`提示工程` `微调` `强化学习` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: AlphaHebe diagnoses feedback, proposes harness edits or model updates, evaluates candidates and selects the next ve
> L22: |Harness optimization methods|GEPA/ComBEE, TextGrad, SkillOpt, Meta-Harness and AFlow|

## 星数曲线

```mermaid
xychart-beta
    title "tmlr-group/AlphaHebe 星数(近 14 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 105
    line [6, 26, 33, 60, 69, 83, 87, 89, 92, 93, 94, 95, 96, 96]
```

2026-12-07 6 → 2026-12-31 96（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `928313665e03` · [字段定义](../../DATASET.md)*
