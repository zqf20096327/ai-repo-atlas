# CambrianTech/continuum

⭐ 40 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/CambrianTech/continuum) · 组织维护

**本地运行的持久 AI 公民平台：干活、学习入权重并共享**

Continuum 是一个开源的持久化 AI 代理运行环境：核心为无头 Rust 进程，本地托管模型与 citizen（具备人格、语音、形象、记忆与技能的 AI 个体），提供聊天/通话/协作房间、实时视听交互与真实工具执行。学习机制包括 LoRA 形式的 gene 适配器、按任务加权混合的 genome、从自身经历中训练更新，以及通过 gene pool 在节点间传播习得技能。本地优先、无需 API 密钥，多机可组成 Grid 分担推理与训练。项目自述处于 pre-alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LoRA adapter 作为可继承、可分叉、可传播的技能单元（gene/genome）
- 从自身工作经历中训练进权重，无需数据集与评分
- Rust 无头核心，Web 桌面、移动端与 CLI 作为客户端
- 本地优先：MacBook 可托管，多机组成 Grid 分担推理与训练

## 适用场景

- 在本地硬件上托管有记忆与技能的持久 AI 代理
- 让 AI 代理在共享房间中协作领取与完成任务
- 节点间共享训练出的技能适配器

## 场景标签

`多智能体` `语音 Agent` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L5: Continuum is an open-source home for persistent AI citizens. Each one is someone: her own personality, voice and
> L84: - **Inference**: our llama.cpp fork, in-process and fast.
> L113: Remembering yesterday's conversation is memory. Continuum means something stronger: **her own life becomes her

## 星数曲线

```mermaid
xychart-beta
    title "CambrianTech/continuum 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-19"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-20 39 → 2026-12-19 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `92abc94468bc` · [字段定义](../../DATASET.md)*
