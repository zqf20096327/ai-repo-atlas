# Miri-Labs/MoMo-Agent

⭐ 51 · Swift · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Miri-Labs/MoMo-Agent) · [官网](https://momoagent.im) · 组织维护 · 中文 README

**自托管于 Mac 的 24/7 个人代理，覆盖 Apple Watch/iPhone**

开源、local-first 的全天候个人代理：Apple Watch 与 iPhone 负责录音采集，Mac 作为后端在本地运行 Apple Silicon CoreML 语音转写、说话人分离、环境声学标注与记忆整理，宣称零推理成本。复用用户已有的 OpenAI Codex 或 Claude 订阅驱动代理任务，将对话整理为 Obsidian 风格多层知识库、提醒/日程、图文日记。数据不经第三方云端；通过 Tailscale 或加密 Relay 远程访问 Mac。需 Xcode 从源码构建，安装流程依赖 Apple 开发者账号配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mac 本地 CoreML 语音转写与说话人分离（MOSS-Transcribe-Diarize 0.9B、ReDimNet2+、Silero VAD v6）
- Obsidian 风格多层知识库，双向链接并可回跳原始语音片段
- 一键切换 Codex / Claude 或自定义 OpenAI 兼容 API 作为订阅后端
- 内置 Tailscale 组网与 E2E 加密 Relay 及 WebRTC 远程桌面

## 适用场景

- 全天候记录对话并自动整理为个人长期记忆库
- 用语音承诺自动生成 Apple 提醒事项与日历事件
- 在家外通过 Tailscale 访问家中 Mac 后端与远程桌面
- 生成带插图与足迹地图的每日生活日志

## 场景标签

`Agent 记忆` `知识库管理` `语音识别` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: **MoMo Agent** is an open-source, **local-first, Mac-as-backend** all-day personal agent built natively for **Apple
> L20: Your **Mac serves as your private personal backend**—running Apple Silicon CoreML speech transcription, speaker dia
> L56: MoMo follows a **local-first, Mac-as-backend** architecture: every audio clip, transcript, voiceprint, SQLite index

## 星数曲线

```mermaid
xychart-beta
    title "Miri-Labs/MoMo-Agent 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 23 --> 51
    line [25, 26, 27, 28, 29, 31, 32, 37, 39, 41, 42, 43, 48, 49]
```

2026-11-18 25 → 2026-12-17 49（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1b66ae14c7fd` · [字段定义](../../DATASET.md)*
