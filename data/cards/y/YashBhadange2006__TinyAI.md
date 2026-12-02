# YashBhadange2006/TinyAI

⭐ 53 · Kotlin · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/YashBhadange2006/TinyAI) · 个人维护

**Android 端完全离线运行本地 LLM 的聊天应用**

一款 Kotlin/Jetpack Compose 编写的 Android 应用，通过 MediaPipe GenAI 与 LiteRT-LM 两个本地推理引擎在手机 CPU/GPU 上运行大语言模型，支持 .task、.litertlm 与 GGUF 格式，可从内置精选列表或 Hugging Face 浏览并下载模型。推理完全离线、无需 API key；提供流式输出（可中断）、视觉模型图片输入、推理链（<think>）分离展示、按模型系统提示词、本地 Room 数据库多会话历史及 Markdown/LaTeX 渲染。需 Android 7.0+ 设备，模型文件约 600 MB–2.6 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双本地推理引擎（MediaPipe GenAI / LiteRT-LM）自动选择运行时
- CPU/GPU 后端按模型切换并可记忆
- Hugging Face 模型浏览下载，支持 GGUF 格式
- 流式响应、可中断生成、视觉模型支持

## 适用场景

- 在手机上无网络、无服务器地离线使用本地大模型聊天
- 在移动设备上试验推理型模型（DeepSeek-R1、Qwen3）的思维链展示
- 测试同一模型在 CPU 与 GPU 后端下的表现

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: **TinyAI** is an Android app for running large language models entirely on-device. No API keys, no servers, no data
> L13: It runs on two local inference engines (Google's MediaPipe GenAI and LiteRT-LM), lets you pull additional compatibl

## 星数曲线

```mermaid
xychart-beta
    title "YashBhadange2006/TinyAI 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-23", "2026-11-28", "2026-12-02"]
    y-axis "stars" 45 --> 54
    line [47, 46, 50, 51, 52, 53, 53]
```

2026-10-30 47 → 2026-12-02 53（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `06e0e00981ed` · [字段定义](../../DATASET.md)*
