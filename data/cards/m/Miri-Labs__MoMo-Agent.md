# Miri-Labs/MoMo-Agent

⭐ 39 · Swift · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Miri-Labs/MoMo-Agent) · 组织维护 · 中文 README

**自托管的 Apple 三端个人 Agent：本地语音转写与自组织记忆**

面向 Apple Watch/iPhone/Mac 的本地优先个人 Agent：Mac 作为后端在 Apple Silicon 上运行 CoreML 语音转写、说话人分离、环境声标注与记忆整理，手表与手机负责采集并经加密链路同步到 Mac。通过复用用户已有的 Codex 或 Claude 订阅，把对话提炼为 Obsidian 风格多层知识库、晨间简报、Apple 提醒事项与插画风日记；内置 Tailscale 与 E2E 加密 Relay 提供外网连接与远程桌面。安装需 Xcode 从源码构建并配置开发者团队与 Bundle ID；源码采用 AGPL-3.0，Mac 应用发布于 GitHub Releases。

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

- Mac 端本地运行 MOSS-Transcribe-Diarize 0.9B、ReDimNet2+、Silero VAD 等语音/声学模型
- Obsidian 风格多层知识库，笔记可跳转回原始音频片段
- 复用已有 Codex/Claude 订阅，可一键切换 Provider
- 内置 Tailscale 或 E2E 加密 Relay 与 WebRTC 远程桌面

## 适用场景

- 用手表全天免提录音并自动整理成长期记忆
- 把口头承诺自动写入 Apple 提醒事项与日历
- 数据不出本地的个人生活日志与晨间简报

## 场景标签

`Agent 记忆` `知识库管理` `语音识别` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: **MoMo Agent** is an open-source, **local-first, Mac-as-backend** all-day personal agent built natively for **Apple
> L20: Your **Mac serves as your private personal backend**—running Apple Silicon CoreML speech transcription, speaker dia
> L29: - **Native Apple Silicon CoreML Speech & Dual-Engine Acoustic Life Context**: Runs `MOSS-Transcribe-Diarize 0.9B`, 

## 星数曲线

```mermaid
xychart-beta
    title "Miri-Labs/MoMo-Agent 星数(近 11 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 8 --> 41
    line [10, 17, 25, 26, 27, 28, 29, 31, 32, 37, 39]
```

2026-11-11 10 → 2026-12-09 39（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0d06259925d0` · [字段定义](../../DATASET.md)*
