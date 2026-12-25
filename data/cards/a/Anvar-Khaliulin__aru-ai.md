# Anvar-Khaliulin/aru-ai

⭐ 10 · JavaScript · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Anvar-Khaliulin/aru-ai) · [官网](https://chat.aru-lab.space) · 个人维护

**本地优先、注重隐私的个人 AI 助手（Vanilla JS PWA）**

在用户本地设备上运行的自主聊天机器人，名字来自哈萨克语 Aru（美）。以 Vanilla JS 构建并提供可离线的 PWA，聊天、历史、任务、健康记录等存于本地 SQLite。接入三种 LLM 通道：Gemini API、OpenRouter、以及 Ollama/LM Studio 本地模型；内置本地嵌入模型的语义记忆、启发式情绪引擎、儿童/青少年/成人三级安全过滤、Canvas 小应用与插件（看板、技能工作流、健康管理），并支持 Google Drive/WebDAV 端到端加密同步与 WebRTC P2P 数据共享。GPLv3 许可，品牌与形象版权另计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 LLM 接入方式：Gemini API、OpenRouter、本地 Ollama/LM Studio
- 本地 SQLite 存储与端到端 AES-GCM 加密云同步（Google Drive/WebDAV）
- 本地嵌入模型驱动的语义记忆核心与启发式情绪引擎
- 三级安全模式（Kids/Teens/Adult）与 WebAuthn 生物识别解锁

## 适用场景

- 在不联网上传数据的前提下用本地模型聊天
- 在手机/平板/桌面上使用统一的个人助手与看板
- 用技能工作流编排多步 AI 任务（Relay/Council/审查循环）
- 通过 QR 码在设备间 P2P 同步聊天与数据

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L21: > **Aru** (from Kazakh: *beauty*) is a cute fox mascot and an autonomous chatbot operating directly on the user's l
> L45: 1. **Gemini API**: Fast & simple setup with free tier support.

## 星数曲线

```mermaid
xychart-beta
    title "Anvar-Khaliulin/aru-ai 星数(近 3 点)"
    x-axis ["2026-10-21", "2026-12-18", "2026-12-25"]
    y-axis "stars" 7 --> 11
    line [8, 10, 10]
```

2026-10-21 8 → 2026-12-25 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7defcd340019` · [字段定义](../../DATASET.md)*
