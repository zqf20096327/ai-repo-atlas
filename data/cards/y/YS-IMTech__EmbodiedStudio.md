# YS-IMTech/EmbodiedStudio

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/YS-IMTech/EmbodiedStudio) · [官网](https://ys-imtech.github.io/projects/EmbodiedStudio/) · 组织维护

**机器人任务基准套件：从规格生成任务并评测 MLLM 策略**

面向机器人任务评测的工作台：用户以一个 task.yaml 描述场景、机器人、目标与规则，由编写 agent 在仿真器中构建任务，两个独立 critic 审查外观、行为与评分并由 agent 修复；任务以版本化 Runtime/Full 包保存，可用自然语言编辑出新版本。评测环节将接入的任意 MLLM 作为策略运行于单个任务或 RoboCha-40 批量任务，输出基于量表的分数、多机位回放与每次模型调用的用量记录。提供 GUI 与 CLI 两种入口，运行于单台 Linux GPU 主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编写 agent 在仿真器中构建场景、规则与评分，两个 critic 独立审查
- 任务以版本化 Runtime/Full 包保存，自然语言编辑生成新版本
- RoboCha-40：40 个任务覆盖推理/动态操作/精度/协作四个维度、三级难度
- GUI 与 CLI 调用同一服务，输出量表分数与机位回放

## 适用场景

- 为接好的 MLLM 建立机器人操作能力的评测任务
- 在 RoboCha-40 上批量评测并对比模型分数
- 用自然语言修改已保存的仿真任务并保留历史版本

## 场景标签

`模型评测` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: Embodied Studio takes a robot task from a short specification to an evaluated MLLM policy. An authoring agent build
> L26: - **Evaluation**: run any connected MLLM as the policy on one task or a RoboCha-40 batch, and watch its cameras liv
> L44:  Benchmark RoboCha-40 The 40 tasks, how to install them and how to evaluate a model on them

## 星数曲线

```mermaid
xychart-beta
    title "YS-IMTech/EmbodiedStudio 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 7 --> 22
    line [8, 13, 18, 20, 21, 21]
```

2026-12-23 8 → 2026-12-29 21（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3749e5f9af64` · [字段定义](../../DATASET.md)*
