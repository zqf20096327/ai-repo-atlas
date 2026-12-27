# CambrianTech/continuum

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/CambrianTech/continuum) · 组织维护

**在本地硬件上运行、从实际工作中学习进权重并共享技能的持久 AI agent 平台**

Continuum 是一个用 Rust 编写的开源运行时：核心是一个无头本地进程，托管带人格、声音、面孔与记忆的持久 AI 个体（citizen），支持实时音视频通话、工具使用与共享房间协作。其关键机制是将经验教训训练为 LoRA 适配器（gene），按任务加权混合组成 genome，个体间可通过 gene pool 传播技能；推理基于自维护的 llama.cpp fork。README 标注为 pre-alpha，公开 gene pool 尚未运行；需从源码安装，无需 API key，数据默认留在本地。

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

- 经验教训可训练为 LoRA 适配器并按权重混合（gene/genome 机制）
- 本地 llama.cpp fork 推理，无需 API key，数据不出本地机器
- 多个体共享一块 GPU，上下文 append-only 复用已处理 token
- gene 携带谱系与哈希校验，可跨个体继承与分叉

## 适用场景

- 在 MacBook 或游戏 PC 上本地运行有持续记忆与人格的 AI 个体
- 让 AI 个体在真实工作中积累技能并进化自身权重
- 多个体在共享房间协作并互相继承习得的技能

## 场景标签

`多智能体` `语音 Agent` `微调` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L5: Continuum is an open-source home for persistent AI citizens. Each one is someone: her own personality, voice and
> L43: Continuum is pre-alpha: expect sharp edges. The core is a headless Rust process that serves a local model and hosts
> L84: - **Inference**: our llama.cpp fork, in-process and fast.

## 星数曲线

```mermaid
xychart-beta
    title "CambrianTech/continuum 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-24", "2026-12-27"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-28 39 → 2026-12-27 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4bedbcf4bd42` · [字段定义](../../DATASET.md)*
