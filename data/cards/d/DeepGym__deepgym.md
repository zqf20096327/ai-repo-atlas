# DeepGym/deepgym

⭐ 115 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**为自建任务构建可验证 RL 环境并审计评分器的 Python 工具**

DeepGym 是面向构建强化学习环境团队的 Python 库与命令行工具：从自有任务生成 gym（任务+0/1 评分器+参考解），训练前通过 QA 门检查评分器（参考解须通过，空答案、作弊答案与破坏版参考须得 0 分），在本地 Docker 或云端沙箱中隔离运行模型与 agent，并逐步记录 token 用量与成本的 trace。支持把 gym 作为奖励函数导出给 verl、TRL、OpenRLHF、Axolotl，并兼容 Harbor 任务格式。可用 Claude Code/Codex 从仓库历史自动生成初版 gym。许可为 PolyForm Noncommercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QA 门在训练前校验评分器：参考解通过、作弊/空/破坏答案得 0
- 本地 Docker 或 e2b/modal 云沙箱隔离运行，评分器与模型代码分离
- 逐步 trace 记录含 token 用量与成本，导出为 verl/TRL/OpenRLHF/Axolotl 奖励函数
- Claude Code 或 Codex 可从仓库历史生成初版 gym

## 适用场景

- 把自己的任务/仓库改写为可信任的 RL 训练环境
- 训练前检测评分器是否会被作弊答案钻空子
- 评测 coding agent 并记录逐步行为轨迹
- 为 GRPO 等训练流程提供经过审计的奖励函数

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library and command-line tool for teams that build reinforcement
> L31: - Exports traces for training and evaluation, and provides gyms as reward functions for
> L185: A policy learns whatever the grader pays for, shortcuts included. Before you train on a

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 13 --> 124
    line [22, 76, 82, 83, 82, 86, 89, 92, 95, 97, 100, 103, 106, 109, 115]
```

2026-12-01 22 → 2026-12-30 115（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3aa6b5f97455` · [字段定义](../../DATASET.md)*
