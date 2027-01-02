# DeepGym/deepgym

⭐ 124 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**为团队构建可验证奖励的 RL 训练/评测环境库**

Python 库与命令行工具，用于把自有任务构建为带 0-1 评分 grader 的 RL 环境（gym）：支持由 Claude Code/Codex 从仓库历史生成环境、训练前用 QA 门检查 grader（参考解必须通过、空答案/作弊答案/损坏版本必须失败）、在本地容器或云端沙箱中隔离运行模型与 agent、逐步记录 trace（含 token 用量与成本），并将环境导出为 verl、TRL、OpenRLHF、Axolotl 的奖励函数及 Harbor 任务格式。许可为 PolyForm Noncommercial。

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

- 训练前 QA 门：参考解、空答案、作弊答案、mutant 版本逐一校验 grader
- 沙箱隔离运行（Docker/e2b/modal/Daytona），grader 与模型代码分离
- 逐步 trace 记录，含 token 用量、判定与成本，支持 Parquet 导出
- 环境可导出为 verl/TRL/OpenRLHF/Axolotl 奖励函数与 Harbor 任务格式

## 适用场景

- 把自有任务和代码仓库变成可训练的 RL 环境
- 训练前检验奖励函数是否会被捷径钻空
- 记录并审查 agent 在环境中的逐步行为与成本

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library and command-line tool for teams that build reinforcement
> L32: - Exports traces for training and evaluation, and provides gyms as reward functions for
> L196: A policy learns whatever the grader pays for, shortcuts included. Before you train on a

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 125
    line [76, 82, 83, 82, 86, 89, 92, 95, 97, 100, 103, 106, 109, 115, 118, 121, 121]
```

2026-12-04 76 → 2027-01-02 121（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a491ab6046a8` · [字段定义](../../DATASET.md)*
