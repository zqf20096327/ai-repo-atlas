# DevEmperor/DictateKeyboard

⭐ 369 · Kotlin · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/DevEmperor/DictateKeyboard) · [官网](https://dictatekeyboard.com) · 个人维护

**Android AI 键盘：任意应用内语音转写与 AI 改写**

Android 端输入法应用，核心功能是按下麦克风后在任意应用中实时输出带标点的转写文本，同时兼具完整键盘能力（滑行输入、联想词、自动纠错）。语音引擎可选：OpenAI Whisper 等云端 API、自建服务器、设备本地模型（支持 Whisper、Parakeet、Canary、Dolphin 等，含离线翻译）或预付费额度，可设主备回退；另支持 AI 改写提示词、悬浮按钮听写、Wear OS 表盘端、转写历史、语音消息转写等。安装途径为 Google Play（付费）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可选多语音引擎：云 API、自建服务器、本地离线模型或预付费额度
- 设备端转写支持 Whisper/Parakeet/Canary/Dolphin 等，含 105–140MB 级模型
- 任意应用可用的悬浮听写按钮与系统级语音输入注册
- AI 改写/翻译/摘要提示词与社区提示词库

## 适用场景

- 在任意应用里用语音代替打字输入文本
- 无网络环境下用本地模型离线听写
- 把聊天语音消息转成可搜索的文字
- 对选中文本做翻译、正式化或摘要改写

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A powerful AI keyboard for dictation, real-time transcription and typing — with Whisper and many
> L53: **Dictate** is an easy-to-use keyboard for transcribing and dictating. The speech engine is
> L82: - **On-device transcription — now live, too** — dictate completely offline with a downloadable model: no internet n

## 星数曲线

```mermaid
xychart-beta
    title "DevEmperor/DictateKeyboard 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 320 --> 372
    line [324, 327, 330, 332, 334, 336, 339, 342, 344, 345, 351, 355, 356, 359, 360, 361, 365, 367, 368, 368]
```

2026-11-20 324 → 2026-12-19 368（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3e4859e6bac8` · [字段定义](../../DATASET.md)*
