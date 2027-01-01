# inclusionAI/AReno

⭐ 537 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/inclusionAI/AReno) · 组织维护 · 中文 README

**单节点本地 LLM 强化学习后训练工具包**

由 Ant Group ASystem 团队发起、社区维护的单节点 LLM 后训练工具包，覆盖 RL（GRPO/GSPO/PPO）、SFT/DPO、推理服务与 agentic RL。采用自包含全栈设计，训练与推理集成于单机内，无需外部训练框架或推理服务器。提供统一 CLI 与 Python Trainer SDK，支持自定义算法、模型适配器与奖励函数注册。要求 Linux+NVIDIA GPU、Apple Silicon（MLX）或 Ascend NPU 硬件后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 CLI 与 Python Trainer API 运行 SFT/DPO/GSPO/GRPO/PPO
- 单节点集成训练+推理全栈，无需外部训练框架或推理服务器
- 支持 NVIDIA GPU、Apple Silicon（MLX）与 Ascend NPU
- areno-rsi 提供基于 Pi agent 的递归自我改进流程

## 适用场景

- 在单节点上从 base checkpoint 训练并部署 LLM
- 研究者在本地跑 RL/SFT 后训练实验而无需搭建集群
- 通过 coding agent 以自然语言发起和管理训练任务

## 场景标签

`强化学习` `编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L15: AReno is a local LLM post-training toolkit for RL, SFT/DPO-style training, serving, and agentic RL. It was original
> L17: Built on a **self-contained, full-stack design**, AReno is optimized to extract maximum performance from a single n
> L66: - 🔌 **Plug-and-play**: Run SFT, DPO, GSPO, GRPO, and PPO through a unified CLI or the Python Trainer API.

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/AReno 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 422 --> 547
    line [432, 433, 435, 443, 448, 456, 468, 493, 502, 496, 497, 498, 499, 496, 497, 499, 501, 503, 504, 537]
```

2026-12-03 432 → 2027-01-01 537（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `903e91dd8663` · [字段定义](../../DATASET.md)*
