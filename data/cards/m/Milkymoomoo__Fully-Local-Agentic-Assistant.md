# Milkymoomoo/Fully-Local-Agentic-Assistant

⭐ 4 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Milkymoomoo/Fully-Local-Agentic-Assistant) · [官网](https://milkymoomoo.github.io/Fully-Local-Agentic-Assistant/) · 个人维护

**无 Google 服务的全离线 Android 语音 AI 助手**

面向 Android 的完全本地化语音助手：唤醒词、本地语音识别、llama.cpp 小模型对话（0.5B–4B，23 个 JSON 工具）、本地 TTS 语音、加密 SQLite 长期记忆、可编辑多助手人格、2D/3D 头像小组件与 EPUB/PDF 听书模式；照片→3D 头像（Pixal3D 管线）仍在开发中且尚未在真机上验证。安装为 APK，支持 Android 10–17，无账号、无云端、无 API key，照片转 3D 需 8GB+ 内存与 5.3GB 模型下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 端上全离线运行：唤醒词、语音识别、LLM 对话、TTS、记忆均在手机本地
- llama.cpp GGUF 模型（Qwen 2.5/Llama 3.2/Dolphin）配合 JSON 工具语法执行 23 种手机操作
- 照片→3D 头像管线：Pixal3D + TRELLIS.2 + DINOv3 等 18 个 ONNX 文件（5.29 GB），支持断点续跑
- 可选联网问答（Brave/DuckDuckGo/SearXNG/Wikipedia），默认关闭

## 适用场景

- 在一台无 Google 服务的 Android 手机上获得可对话的语音助手
- 为自定义角色照片生成可在桌面小组件上说话的 3D 头像
- 把 EPUB/PDF 书籍离线转为语音朗读
- 离线执行打电话、定闹钟、记事等手机操作

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **A private, offline Android voice assistant with no Google services.** Wake word, local AI chat, natural voices,
> L74: llama.cpp GGUF models (Qwen 2.5, Llama 3.2, Dolphin; 0.5B–4B) with a JSON tool grammar (23 tools), KV-prefix reuse,
> L11: Everything runs on your phone. No account, no cloud, no API keys, no analytics, no Google Play Services.

## 星数曲线

```mermaid
xychart-beta
    title "Milkymoomoo/Fully-Local-Agentic-Assistant 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f8dae81f9b48` · [字段定义](../../DATASET.md)*
