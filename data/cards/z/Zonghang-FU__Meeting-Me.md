# Zonghang-FU/Meeting-Me

⭐ 101 · Swift · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Zonghang-FU/Meeting-Me) · [官网](https://github.com/Zonghang-FU/Meeting-Me/releases/latest) · 个人维护

**macOS 原生 AI 会议助手：实时双语翻译、转写与本地 RAG 问答**

纯 Swift 编写的 macOS 原生会议侧边应用，约 10 MB，提供三条工作模式（在线会议双轨采集、线下面谈、纯实时翻译）。核心链路为：GPU/系统级转写（Apple Speech、MLX、Core ML 或多家云 STT）→ 流式句级拼接的本地双语翻译（内置 Hy-MT3 1.8B Metal GPU 翻译模型，102 种语言）→ 可选本地 Micro-RAG（GGUF/Ollama 嵌入 + SQLite FTS5 + 3 层重排）为 AI 回答提供依据。支持 stealth 窗口保护、全局快捷键、Keychain 存密、ASR 自动降级。全栈可 100% 离线运行，无订阅费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地实时双语字幕翻译：内置 Hy-MT3 1.8B（Metal GPU，102 语言，自动源语言检测）
- 多引擎转写：Apple Speech 离线包、MLX/Core ML（Nemotron 3.5、Qwen3-ASR）、多家云 STT 与本地 whisper.cpp
- 模块化本地 Micro-RAG：本地 GGUF 嵌入 + SQLite FTS5 + vDSP 余弦检索 + 3 层重排，带引用展示
- stealth 窗口保护（屏幕共享防护、点击穿透、Dock 伪装）与 ASR 自动降级回放

## 适用场景

- 跨语言会议时获得实时双语字幕，看不懂的句子可回滚查看
- 轮到自己发言时一键让 AI 基于会议上下文和本地资料起草回答
- 将技术文档、简历、代码库索引进会议专属知识库做私有问答
- 希望会议转写、翻译、总结全部在本地离线完成，不依赖订阅服务

## 场景标签

`RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L26: Jump into a two-hour call in another language with smooth live captions, scroll back anytime you miss a sentence, a
> L28: **The entire stack can run 100% offline and free!** Pair **Apple Speech** or **MLX GPU transcription** with **nativ
> L43: - **One-Click Native `Hy-MT3 1.8B` (Metal GPU, Zero Ollama Needed):** Download, monitor progress, or remove **Hy-MT

## 星数曲线

```mermaid
xychart-beta
    title "Zonghang-FU/Meeting-Me 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6 --> 109
    line [14, 18, 21, 29, 46, 49, 59, 74, 88, 89, 101]
```

2026-12-10 14 → 2026-12-21 101（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `82a6b7372141` · [字段定义](../../DATASET.md)*
