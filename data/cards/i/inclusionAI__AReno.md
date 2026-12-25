# inclusionAI/AReno

⭐ 501 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/inclusionAI/AReno) · 组织维护 · 中文 README

**单节点本地运行 LLM RL 后训练的工具包**

由蚂蚁集团 ASystem 团队发起、社区维护的单节点 LLM 后训练工具包，覆盖 RL（GRPO/GSPO/PPO）、SFT/DPO、推理服务与 agentic RL。采用自包含全栈设计，训练与推理集成在同一节点内，无需外部训练框架或推理服务器。提供统一 CLI 与 Python Trainer API 两条使用路径，支持自定义算法、模型适配器与奖励函数的扩展点。安装方式为源码脚本或官方 Docker 镜像，依赖 Python 3.10+ 与 PyTorch 2.6+。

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

- 统一 CLI 与 Python Trainer API 运行 SFT、DPO、GSPO、GRPO、PPO
- 自包含训练+推理全栈，单节点运行，无外部后端
- 支持 NVIDIA GPU、Apple Silicon（MLX）与 Ascend NPU
- 提供 agent skills，可通过 npx 安装到 Claude Code/Codex/Pi

## 适用场景

- 在没有集群的条件下从基座模型训练出可服务化的模型
- 研究者本地做 RL/SFT 后训练实验并对比配置
- 通过 areno-rsi 让模型自我改进并保存 LoRA 适配器

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L15: AReno is a local LLM post-training toolkit for RL, SFT/DPO-style training, serving, and agentic RL. It was original
> L17: Built on a **self-contained, full-stack design**, AReno is optimized to extract maximum performance from a single n
> L65: - 🔌 **Plug-and-play**: Run SFT, DPO, GSPO, GRPO, and PPO through a unified CLI or the Python Trainer API.

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/AReno 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 410 --> 510
    line [418, 423, 424, 426, 431, 432, 433, 435, 443, 448, 456, 468, 493, 502, 496, 497, 498, 499, 496, 497, 499, 501, 501]
```

2026-11-26 418 → 2026-12-25 501（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `39de7246eed3` · [字段定义](../../DATASET.md)*
