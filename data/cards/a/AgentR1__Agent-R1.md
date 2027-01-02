# AgentR1/Agent-R1

⭐ 1,738 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AgentR1/Agent-R1) · 组织维护 · 中文 README

**训练多步 LLM Agent 的端到端强化学习框架**

面向 Agentic RL 的模块化训练框架：以 step 级 MDP 转移为基本交互单元，把工具调用、环境状态、上下文管理、奖励分配与策略优化纳入同一训练循环，覆盖 rollout→reward→replay→update。提供分层抽象（AgentFlowBase/AgentEnvLoop/AgentEnv/ToolEnv/BaseTool），附 GSM8K、HotpotQA、ALFWorld、WebShop 等任务配方与处理好的数据集（发布在 ModelScope）。依赖 verl==0.7.0，克隆仓库即可使用，无单独安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- step 级 MDP 轨迹表示，保留动作边界
- 分层抽象支持新任务复用 trainer
- 内置 ToolEnv/BaseTool 的多轮工具调用训练
- GRPO/PPO/REINFORCE/RLOO 等算法配方

## 适用场景

- 训练会调用工具的多轮 LLM Agent
- 在自定义环境中做强化学习策略优化
- 复用现成配方跑 GSM8K/ALFWorld/WebShop 等任务基准

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L11: **Agent-R1** is a unified, modular framework for **Agentic Reinforcement Learning**. It trains multi-step LLM agent
> L37: Modern LLM infrastructure already has strong serving systems such as vLLM and SGLang, and strong distributed traini
> L175: This work is conducted at the **State Key Laboratory of Cognitive Intelligence, USTC**. We gratefully acknowledge 

## 星数曲线

```mermaid
xychart-beta
    title "AgentR1/Agent-R1 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1726 --> 1739
    line [1727, 1728, 1729, 1730, 1729, 1730, 1731, 1733, 1734, 1735, 1737, 1736, 1737, 1738, 1738]
```

2026-12-04 1,727 → 2027-01-02 1,738（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0a5f85b4fcf3` · [字段定义](../../DATASET.md)*
