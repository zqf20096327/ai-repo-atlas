# mindspore-ai/hyper-rl

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mindspore-ai/hyper-rl) · 组织维护 · 中文 README

**面向 LLM 与工具型 agent 的强化学习训练框架**

Hyper-RL 是运行于 Ascend 超节点的强化学习框架，用于大语言模型与工具使用型 agent 的训练：HyperParallel 负责并行训练，vLLM 负责采样，框架本身串联任务、轨迹、学习与策略发布。训练流程由 SyncTrainer 组织采样、学习、权重发布、评估与恢复，同步训练无需 Ray。算法（优势估计与策略损失）可注册扩展，任务、工具与奖励用 Python 定义。要求 Linux ARM64 / Ascend 运行时，MoE 目前仅支持同址 GRPO，多模态与多节点训练尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 GRPO、GSPO、PPO 及单节点异步 GRPO 训练算法
- 同步训练由 HyperParallel 编排、vLLM 采样，无需 Ray
- 内置 Codex / DeepSeek harness，可在真实逐次调用轨迹上执行 episode GRPO
- 保留生成 token、logprobs 与动作掩码，避免重分词导致策略偏移

## 适用场景

- 在 Ascend NPU 上对 Qwen3 系列模型做数学/代码任务 RL 训练
- 训练使用搜索、代码执行等工具的多轮 agent
- 基于 GSM8K 示例自定义奖励函数与任务扩展

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: Hyper-RL is a reinforcement learning framework for large language models and tool-using agents. HyperParallel provid
> L59: Clone the standalone repository and use a compatible Linux ARM64 / Ascend runtime. The pinned HyperParallel wheel i

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-rl 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 44 --> 50
    line [45, 46, 47, 48, 49, 49]
```

2026-12-02 45 → 2027-01-01 49（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d709a1593b5b` · [字段定义](../../DATASET.md)*
