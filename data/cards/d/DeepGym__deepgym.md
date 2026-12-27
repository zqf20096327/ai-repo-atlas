# DeepGym/deepgym

⭐ 106 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**为团队构建可验证奖励的 RL 环境库：QA 门控评分器与 agent 轨迹记录**

DeepGym 是 Python 库与命令行工具，面向构建强化学习环境并训练/评估模型与 agent 的团队。核心机制：从自有任务生成 gym（任务+0到1评分器+参考解），训练前运行 QA 门控（参考解须通过、空答案/作弊答案/破损版本须得 0 分），在 Docker 本地或 e2b/modal 云沙箱中隔离运行，逐步记录含 token 用量与成本的轨迹，并可导出为 verl、TRL、OpenRLHF、Axolotl 的奖励函数或 Harbor 任务格式。许可为 PolyForm Noncommercial。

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

- QA 门控在训练前校验评分器：参考解通过、空答案与作弊答案得 0
- Claude Code/Codex 可从仓库历史自动写出初始 gym
- 本地容器与云沙箱（e2b/modal）隔离运行，评分器与模型代码分离
- 轨迹导出为 JSONL/Parquet/ATIF，并对接四个训练框架的奖励函数

## 适用场景

- 为自己的任务构建带可验证奖励的 RL 训练环境
- 训练前排查会被策略钻空子的评分器缺陷
- 记录并对比模型/agent 在任务上的逐步行为轨迹
- 将现有 Harbor 任务导入为 gym 或反向导出

## 场景标签

`强化学习` `模型评测` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: DeepGym is a Python library and command-line tool for teams that build reinforcement
> L28: - Exports traces for training and evaluation, and provides gyms as reward functions for
> L211: A gym's grader is also its reward. DeepGym hands it to [verl][verl], [TRL][trl],

## 星数曲线

```mermaid
xychart-beta
    title "DeepGym/deepgym 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 114
    line [22, 76, 82, 83, 82, 86, 89, 92, 95, 97, 100, 103, 106]
```

2026-11-28 22 → 2026-12-27 106（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5b97258b072c` · [字段定义](../../DATASET.md)*
