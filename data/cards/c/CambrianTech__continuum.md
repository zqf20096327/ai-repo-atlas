# CambrianTech/continuum

⭐ 41 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/CambrianTech/continuum) · 组织维护

**本地运行的持久 AI 公民平台：工作学习并共享技能**

以 Rust 核心进程托管本地模型与多个持久化 AI「公民」，每个公民具备人格、语音、记忆与技能，在房间中通过文字、通话与工具协作。核心机制是以 LoRA 适配器为「基因」的学习体系：公民从自身工作中生成课程、训练自身权重，可通过基因池按哈希校验分发与继承他人技能。推理基于自维护的 llama.cpp fork。README 自述处于 pre-alpha，公共基因池尚未上线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从自身工作、Academy 课程与 Dreaming 三条路径学习并训练自身权重
- 基因即 LoRA 适配器，带权重混合路由、生命周期与血统追踪
- 本地 llama.cpp fork 推理，多心智共享单 GPU，无需 API key
- 基因分发按哈希逐字节校验，数据默认留在本地

## 适用场景

- 在 MacBook 或游戏 PC 上运行具备持久记忆与技能的本地 AI 角色
- 让 AI 公民在共享房间中协作完成通话、看板等任务
- 把一个公民从工作中习得的技能分发给其他公民复用

## 场景标签

`多智能体` `语音 Agent` `微调` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L43: Continuum is pre-alpha: expect sharp edges. The core is a headless Rust process that serves a local model and hosts
> L84: - **Inference**: our llama.cpp fork, in-process and fast.

## 星数曲线

```mermaid
xychart-beta
    title "CambrianTech/continuum 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-24", "2027-01-02"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-12-03 39 → 2027-01-02 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ad944aca6599` · [字段定义](../../DATASET.md)*
