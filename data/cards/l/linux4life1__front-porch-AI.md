# linux4life1/front-porch-AI

⭐ 96 · Dart · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/linux4life1/front-porch-AI) · [官网](https://frontporchai.app) · 个人维护

**本地优先的角色扮演聊天桌面应用，自带 TTS 与图像生成**

基于 Flutter 的开源桌面应用（Windows/macOS/Linux），面向角色聊天与 roleplay 用户，默认完全离线运行。核心机制是 Porch Life 真实感引擎：按回合为对话打分更新 bond/trust/mood，故事时钟驱动七项需求衰减，每个聊天独立日志（Journal）与长期 RAG 记忆，所有状态变化可随 regenerate 精确回退。应用自动下载并配置 KoboldCpp，按 GPU 选择构建；TTS（Kokoro/Piper）与 Whisper 语音输入在应用内运行；桌面端通过局域网/Tailscale 提供手机与网页端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Porch Life 引擎：bond/trust/mood 评分、故事时钟、七项需求与可回退的状态变更
- 本地长期记忆（RAG）与按聊天隔离的 Journal/Growth Rings
- 自动管理 KoboldCpp 后端，按 GPU（NVIDIA/ROCm/Vulkan/Metal）选择构建
- 内置 TTS 语音、Whisper 按键说话与 Image Studio 图像生成

## 适用场景

- 在本地离线运行角色扮演聊天，不依赖云端服务
- 把 Backyard AI 的 .byaf 角色档案迁移到开源替代应用
- 用群组场景和 Director 模式编排多角色互动故事
- 把聊天内容整理成小说并导出 EPUB 或有声书

## 场景标签

`聊天机器人` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L11: Front Porch AI is a free, open-source desktop app (Windows, macOS, Linux) for character chat and roleplay. It runs 
> L68: The app downloads KoboldCpp, picks the right build for your GPU (NVIDIA, AMD ROCm, Vulkan, Metal, or a build for ol
> L95: - **Backends:** KoboldCpp, oMLX (Apple Silicon), LM Studio, OpenRouter, Nano-GPT, xAI, or any OpenAI-compatible URL

## 星数曲线

```mermaid
xychart-beta
    title "linux4life1/front-porch-AI 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28"]
    y-axis "stars" 78 --> 97
    line [79, 80, 81, 82, 83, 79, 89, 90, 91, 92, 93, 95, 96, 96]
```

2026-10-26 79 → 2026-11-28 96（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2541912466fa` · [字段定义](../../DATASET.md)*
