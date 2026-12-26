# Tsuin-AI/shibasuke

⭐ 8 · Python · BSD-4-Clause · 推送 2026-12-25 · [GitHub](https://github.com/Tsuin-AI/shibasuke) · 个人维护

**本机自托管的个人认知 AI 分身，模拟你的思维与行为**

由两部分组成的个人 AI Twin：FastAPI + PyTorch 后端以每个开发者专属的 LoRA 适配器服务自托管模型，Electron 浮动头像桌面应用作为前端。运行于用户自托管的 3B/7B 模型（当前支持 SmolLM3 3B）。通过自研的 RLPF 训练算法，从用户纠错反馈中学习其推理与决策并持续微调自身；默认启用语音（需 ffmpeg 与 espeak-ng），支持 Discord 可选入口，后端自动检测 CUDA/MPS/CPU 设备。仅支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | BSD-4-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastAPI+PyTorch 后端以 per-developer LoRA 适配器服务自托管 3B/7B 模型
- RLPF（从个人反馈强化学习）算法：用用户纠错与理由微调自身模型
- Electron 浮动头像桌面应用，UI 托管后端进程
- 语音（STT+TTS）默认开启，支持 Discord 可选入口

## 适用场景

- 在本地训练一个学习自己知识库与思维方式的 AI 分身
- 让分身按你的风格起草面试准备等计划
- 通过 Discord 与自己的 twin 交互

## 场景标签

`AI 助手` `微调` `强化学习` · 领域:对话与助手

## 证据(README 行号)

> L3: **Shibasuke** is Tsuin's open-source Cognitive AI Twin: a personal AGI that thinks and acts like you, running entire
> L18: Shibasuke is two pieces: a FastAPI + PyTorch backend (`tsuin_server2/`) that serves your self-hosted model with a p
> L65: We created a training algorithm called **RLPF: Reinforcement Learning from Personal Feedback**.

## 星数曲线

```mermaid
xychart-beta
    title "Tsuin-AI/shibasuke 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-14 6 → 2026-12-26 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `af08582c5b25` · [字段定义](../../DATASET.md)*
