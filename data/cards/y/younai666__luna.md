# younai666/luna

⭐ 14 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/younai666/luna) · [官网](https://github.com/younai666/luna/releases/latest) · 个人维护 · 中文 README

**安卓开源 AI 角色聊天应用：私聊、群聊、语音通话与本地记忆**

Flutter/Rust/Kotlin 构建的 Android 应用，提供角色私聊、群聊、语音通话、照片分享通话与角色记忆功能；聊天、记忆与动态数据保存在本地手机。模型为自备（bring your own model）：用户需自行配置 OpenAI 兼容、Anthropic 或 Gemini 连接的端点、密钥与模型，语音与图像生成为可选服务。提供加密 .luna 备份/恢复机制，分发方式为 APK（arm64-v8a/armeabi-v7a/x86_64 三种架构），要求 Android 7.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 OpenAI 兼容、Anthropic、Gemini 三类模型连接方式（自备模型服务）
- 角色记忆可本地预览、逐条编辑、选择性保留
- 加密 .luna 备份与换机恢复流程
- 提供 APK 分发（arm64-v8a/armeabi-v7a/x86_64），Android 7.0+

## 适用场景

- 在安卓手机上与 AI 角色进行私聊和群聊
- 与角色进行语音通话并在通话中分享照片
- 换机时备份并恢复聊天与记忆数据

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **Luna is an open-source AI character chat app for Android.** Pick up a conversation from last week, introduce your 
> L35: 1. Open the **Luna** chat. Tap the top-right settings button, then **模型 → 文本模型**. Choose an OpenAI-compatible, Anth
> L7: Bring your own text model service. Providers may charge for requests. Voice and image generation are optional.

## 星数曲线

```mermaid
xychart-beta
    title "younai666/luna 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 8 --> 15
    line [10, 9, 10, 11, 13, 14, 14]
```

2026-12-24 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `73e74091981e` · [字段定义](../../DATASET.md)*
