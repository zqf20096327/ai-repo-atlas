# Zonghang-FU/Meeting-Me

⭐ 105 · Swift · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Zonghang-FU/Meeting-Me) · [官网](https://github.com/Zonghang-FU/Meeting-Me/releases/latest) · 个人维护 · 中文 README

**macOS 原生会议助手：本地实时双语翻译与会议问答**

纯 Swift 编写的 macOS 原生会议助手，约 10 MB，提供系统声音+麦克风的分轨采集、WebRTC AEC3 回声消除、实时双语字幕、GPU 转写、本地 Micro-RAG 知识库与联网搜索问答，会后保留时间戳转写与结构化摘要。转录可选用 Apple Speech 离线包、MLX/Core ML 本地模型或多家云端 STT；翻译可选内置 Hy-MT3 1.8B（Metal GPU）、Ollama、Apple 离线翻译或云端服务；RAG 基于 Qwen3-Embedding-0.6B 与 SQLite FTS5。整个栈可完全离线运行，API key 统一存于 Keychain。面向需要跨语言会议字幕与实时应答辅助的 Mac 用户。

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

- 本地流式翻译引擎：句子边界检测、分句保护与单句实时预览
- 多引擎转录：Apple Speech、MLX/Core ML 本地模型及多家云端 STT，带自动 ASR 故障切换
- 模块化本地 Micro-RAG：索引本地文件夹与历史会议，三级重排，每会议按需开关
- 隐身窗口保护：屏幕共享防护、Dock 图标伪装、全局快捷键

## 适用场景

- 跨语言视频会议中实时查看双语字幕
- 会议中需要发言时基于本地笔记生成应答草稿
- 将技术文档、代码库与历史会议索引为可检索的知识库
- 完全离线环境下进行转写与翻译

## 场景标签

`RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: **Ultra-fast, near-human local bilingual translation & AI meeting sidekick for Mac — pure native Swift, zero subscri
> L32: Jump into a two-hour call in another language with smooth live captions, scroll back anytime you miss a sentence, a
> L34: **The entire stack can run 100% offline and free!** Pair **Apple Speech** or **MLX GPU transcription** with **nativ

## 星数曲线

```mermaid
xychart-beta
    title "Zonghang-FU/Meeting-Me 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 114
    line [14, 18, 21, 29, 46, 49, 59, 74, 88, 89, 101, 105, 105]
```

2026-12-10 14 → 2026-12-24 105（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bab05c3e73ed` · [字段定义](../../DATASET.md)*
