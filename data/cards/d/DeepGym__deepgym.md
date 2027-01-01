# DeepGym/deepgym

⭐ 121 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**为团队从自有任务构建可验证 RL 环境并训练评测模型**

DeepGym 是 Python 库与命令行工具，用于构建带可验证奖励的 RL 环境（gym：任务+0到1打分的 grader+参考解）。核心机制是训练前的 QA 门：参考解必须满分，空答案、作弊答案与损坏变体必须得 0 分；模型与 agent 在本地或云端沙箱隔离运行，并记录带 token 用量与成本的逐步 trace。可将 gym 导出为 verl、TRL、OpenRLHF、Axolotl 的奖励函数，支持 Harbor 任务格式互导。许可为 PolyForm Noncommercial，限非商业使用。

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

- QA 门校验 grader：参考解须满分、空答案/作弊答案/损坏变体须得 0
- 本地 Docker 或 e2b/modal 云端沙箱隔离运行，grader 与模型代码分离
- 逐步 agent trace 记录，含 token 用量、判定与成本
- gym 可作为 verl/TRL/OpenRLHF/Axolotl 的奖励函数导出

## 适用场景

- 把自有仓库的任务转成可训练的 RL 环境
- 训练前检测 grader 是否会被捷径答案刷分
- 评测 agent 在多轮或桌面任务上的逐步表现并记录 trace
- 为 GRPO 等训练框架提供经过质检的奖励函数

## 场景标签

`GUI 自动化` `模型评测` `强化学习` · 领域:效率与自动化

## 证据(README 行号)

> L11: DeepGym is a Python library and command-line tool for teams that build reinforcement
> L32: - Exports traces for training and evaluation, and provides gyms as reward functions for
> L33:  verl, TRL, OpenRLHF and Axolotl.

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 72 --> 125
    line [76, 82, 83, 82, 86, 89, 92, 95, 97, 100, 103, 106, 109, 115, 118, 121]
```

2026-12-03 76 → 2027-01-01 121（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5f84e1335952` · [字段定义](../../DATASET.md)*
