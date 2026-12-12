# mindspore-ai/hyper-rl

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/mindspore-ai/hyper-rl) · 组织维护 · 中文 README

**面向 LLM 与工具使用 agent 的强化学习训练框架**

Hyper-RL 是一个用于大语言模型和工具使用 agent 的强化学习框架：HyperParallel 负责并行训练，vLLM 负责采样，框架将任务、轨迹、学习与策略发布串联为显式的采样-发布循环。支持 GRPO、GSPO、PPO 等算法，提供 OPD/MOPD 蒸馏路由与任务 RL 联合优化；训练流程由 SyncTrainer 组织采样、学习、权重发布、评估与恢复。面向 Ascend（ARM64/NPU）环境设计，通过 git clone 源码并在运行时镜像内以 torchrun 启动；多模态与多节点训练尚在规划中。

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

- 支持 GRPO、GSPO、PPO 与单节点异步 GRPO 训练算法
- HyperParallel 并行训练 + vLLM 采样的最小依赖组合，同步训练无需 Ray
- 面向 Ascend 设计：FSDP/TP/EP 组合、NPU IPC 或 HCCL 权重发布与流式权重同步
- 任务、工具与奖励以 Python 定义，算法与编排解耦支持注册扩展

## 适用场景

- 在 Ascend 环境下对 Qwen3 系列模型做 GRPO/PG 强化学习训练
- 训练使用工具的 agent（如 Search-R1、SWE-Smith 仓库 agent）
- 基于真实调用轨迹对 Codex/DeepSeek harness 执行 episode GRPO
- 用 OPD/MOPD 做教师蒸馏或蒸馏与任务 RL 联合优化

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L10: Hyper-RL is a reinforcement learning framework for large language models and tool-using agents. HyperParallel provi
> L21: - **Minimal stack:** HyperParallel handles training and parallelism; vLLM handles sampling. Synchronous training us
> L60: Clone the standalone repository and use a compatible Linux ARM64 / Ascend runtime. The pinned HyperParallel wheel i

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-rl 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 48]
```

2026-12-02 45 → 2026-12-12 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `be57df90f153` · [字段定义](../../DATASET.md)*
