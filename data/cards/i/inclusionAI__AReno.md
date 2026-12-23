# inclusionAI/AReno

⭐ 501 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/inclusionAI/AReno) · 组织维护 · 中文 README

**单节点本地 LLM 强化学习后训练工具包**

由 Ant Group ASystem 团队发起的开源工具包，面向研究者与开发者，在单节点上完成 LLM 后训练全流程：统一 CLI 与 Python Trainer API 支持 SFT、DPO、GSPO、GRPO、PPO 及 agentic RL，训练与推理栈内置，无需外部训练框架、推理服务器或集群。另提供可安装到 Claude Code、Codex 等 coding agent 的技能包，通过自然语言驱动训练、性能剖析等任务。支持 NVIDIA GPU、Apple Silicon（MLX）与 Ascend NPU，源码或官方 Docker 镜像安装。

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

- 统一 CLI 与 Python Trainer API 支持 SFT/DPO/GSPO/GRPO/PPO
- 单节点自包含全栈设计，无外部训练或推理后端
- 支持 NVIDIA GPU、Apple Silicon（MLX）与 Ascend NPU
- 可安装 Agent skills，由 coding agent 以自然语言驱动训练流程

## 适用场景

- 在单台机器上从 base checkpoint 训练并部署模型
- 对 Qwen 等开源模型做 RL/SFT 后训练实验
- 在 coding agent 中用自然语言发起训练与性能剖析
- 注册新算法、模型适配器与自定义奖励函数做扩展开发

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L15: AReno is a local LLM post-training toolkit for RL, SFT/DPO-style training, serving, and agentic RL. It was original
> L17: Built on a **self-contained, full-stack design**, AReno is optimized to extract maximum performance from a single n
> L51: - 🔌 **Plug-and-play**: Run SFT, DPO, GSPO, GRPO, and PPO through a unified CLI or the Python Trainer API.

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/AReno 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 391 --> 512
    line [401, 408, 418, 423, 424, 426, 431, 432, 433, 435, 443, 448, 456, 468, 493, 502, 496, 497, 498, 499, 496, 497, 499, 501]
```

2026-11-24 401 → 2026-12-23 501（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `24657429f8b2` · [字段定义](../../DATASET.md)*
