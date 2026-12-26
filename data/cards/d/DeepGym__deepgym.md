# DeepGym/deepgym

⭐ 103 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**给构建 RL 环境的团队：可验证奖励的 gym 构建与 QA 门控工具**

DeepGym 是一个 Python 库与命令行工具，面向构建强化学习环境并在其上训练或评估模型与 agent 的团队。它将任务打包为 gym（任务 + 0/1 打分器 + 参考解答），训练前通过 QA 门控检验打分器（参考解答须得满分，空答案、作弊答案、变异版本须得零分），模型答案在本地容器或云沙箱中隔离运行，打分器与模型代码分离。运行以逐步 trace 记录（token 用量、判定、成本），可导出为 verl/TRL/OpenRLHF/Axolotl 的奖励函数与训练数据。PolyForm Noncommercial 许可，商用需商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练前 QA 门控：参考解答须通过，空/作弊/变异答案须得零分
- 模型与 agent 在本地或云沙箱隔离运行，打分器与模型代码分离
- 运行以逐步 JSONL trace 记录，含 provenance、token 用量与成本
- 提供 verl/TRL/OpenRLHF/Axolotl 奖励函数集成与 Harbor 任务格式互转

## 适用场景

- 把自己的任务封装成带可验证奖励的 RL 训练环境
- 训练前检验打分器是否会被 shortcut 策略钻空子
- 导出 agent 运行 trace 作为 RL 训练数据
- 与 Harbor 任务格式互转复用现有评测任务

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library and command-line tool for teams that build reinforcement
> L26: - Exports traces for training and evaluation, and provides gyms as reward functions for
> L159: A gym's grader is also its reward. DeepGym hands it to [verl][verl], [TRL][trl],

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14 --> 111
    line [22, 76, 82, 83, 82, 86, 89, 92, 95, 97, 100, 103]
```

2026-11-27 22 → 2026-12-26 103（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `723ef1305c5b` · [字段定义](../../DATASET.md)*
