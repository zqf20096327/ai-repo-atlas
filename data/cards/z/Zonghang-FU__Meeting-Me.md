# Zonghang-FU/Meeting-Me

⭐ 89 · Swift · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Zonghang-FU/Meeting-Me) · [官网](https://github.com/Zonghang-FU/Meeting-Me/releases/latest) · 个人维护 · 中文 README

**macOS 原生 Swift 会议助手：本地双语翻译、转录与 RAG 问答**

纯 Swift/SwiftUI 编写的 macOS 会议悬浮面板应用：系统音频+麦克风双轨采集（含 WebRTC AEC3 回声消除）、实时双语字幕与流式翻译、GPU 转录（Apple Speech/MLX/Core ML/多家云端 STT/本地 whisper.cpp）、本地 Micro-RAG（Qwen3-Embedding GGUF、Ollama 或在线 API，SQLite FTS5 + vDSP 检索、三级重排）与基于全上下文的 AI 回答草拟。会后保存分轨音频、时间戳转录与结构化摘要。含隐身窗口保护（共享屏防截获、Dock 伪装、全局快捷键）。整个栈可 100% 离线运行；约 19 MB，无 Electron、按需下载模型与依赖。面向参加双语会议、需要字幕与当场作答的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地流式翻译引擎 + Hy-MT3 1.8B Metal GPU 原生翻译（102 语言自动检测）
- 14 种 STT 引擎：Apple Speech、MLX（Nemotron/Qwen3-ASR）、Core ML、10 家云端及本地 whisper.cpp，带自动故障切换
- 模块化本地 Micro-RAG：索引本地文档与历史会议，3 级重排、按会议手动开关、引用片段可查
- 隐身模式：共享屏防截获、点击穿透、Dock 伪装、自定义全局快捷键

## 适用场景

- 跨语言会议中获取实时双语字幕，回看漏掉的句子
- 轮到自己发言时一键生成基于本地笔记和会议上下文的回答
- 将本地技术文档、简历、代码库索引进项目级知识库供会议问答
- 观看演讲或外语直播时使用独立双语字幕模式

## 场景标签

`RAG` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L22: Jump into a two-hour call in another language with smooth live captions, scroll back anytime you miss a sentence, a
> L24: **The entire stack can run 100% offline and free!** Pair **Apple Speech** or **MLX GPU transcription** with **nativ
> L43: |📚 Local Micro-RAG knowledge base|**Built-in & optional!** Index entire local folders (PDF/DOCX/MD/Code) + past mee

## 星数曲线

```mermaid
xychart-beta
    title "Zonghang-FU/Meeting-Me 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7 --> 95
    line [14, 18, 21, 29, 46, 49, 59, 74, 88]
```

2026-12-10 14 → 2026-12-19 88（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f76ce7d3eb32` · [字段定义](../../DATASET.md)*
