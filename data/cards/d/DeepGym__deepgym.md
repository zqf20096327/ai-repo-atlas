# DeepGym/deepgym

⭐ 124 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/DeepGym/deepgym) · [官网](https://deepgym.io) · 组织维护

**为团队构建可验证奖励的 RL 环境库与 QA 审查工具**

DeepGym 是 Python 库与命令行工具，用于从自有任务构建强化学习环境（gym：任务+0到1评分器+参考解），训练前通过 QA 门检查评分器：参考解必须通过，空答案、作弊答案与参考解的破损变体必须失败。支持单答案、多轮 agent 会话与桌面任务三类 gym，可用 Claude Code 从仓库历史自动生成初始版本，在沙箱中隔离运行模型与 agent，逐步记录 token 用量与评分轨迹，并以奖励函数形式导出给 verl、TRL、OpenRLHF、Axolotl。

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

- QA 门：参考解通过、空答案/作弊答案/破损变体必须失败，支持 --mutants 变异测试
- 支持 Claude Code 或 Codex 从仓库历史生成 gym 初版
- 沙箱隔离运行（本机 Docker 或 e2b/modal 云沙箱），评分器与模型代码分离
- 轨迹导出为训练数据，gym 作为 verl/TRL/OpenRLHF/Axolotl 的奖励函数

## 适用场景

- 训练前审查自建 RL 环境的评分器是否可被作弊
- 从自己的代码仓库历史构建代码修复类训练任务
- 测量任务难度并记录 agent 的逐步执行轨迹
- 为 verl/TRL/OpenRLHF 等训练框架提供可验证奖励函数

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: DeepGym is a Python library and command-line tool for teams that build reinforcement
> L32: - Exports traces for training and evaluation, and provides gyms as reward functions for
> L33:  verl, TRL, OpenRLHF and Axolotl.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7023c4002b7f` · [字段定义](../../DATASET.md)*
