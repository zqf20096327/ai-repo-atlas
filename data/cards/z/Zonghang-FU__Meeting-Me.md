# Zonghang-FU/Meeting-Me

⭐ 74 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Zonghang-FU/Meeting-Me) · [官网](https://github.com/Zonghang-FU/Meeting-Me/releases/latest) · 个人维护 · 中文 README

**macOS 原生 Swift 会议助手：本地双语实时翻译、转录与 RAG 问答**

面向 Mac 用户的会议辅助应用，约 19 MB 原生 Swift/SwiftUI 应用包，功能包括实时双语字幕、GPU 转录、本地 Micro-RAG 知识库与联网搜索问答，全部栈可离线运行。翻译引擎基于 macOS NaturalLanguage 句边界检测与流式句拼接；转录支持 Apple Speech、MLX、Core ML 及多家云 STT；RAG 使用 SQLite3 FTS5 与 vDSP 余弦检索，支持本地 GGUF/Ollama/在线 API 三种嵌入后端，并带三层重排。翻译模型 Hy-MT3 1.8B 通过 Metal llama-server 按需加载。需要 macOS 15.0+（部分功能要求 26.0+）与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地流式翻译引擎：句拼接、子句切分、单句实时预览，Hy-MT3 1.8B 经 Metal GPU 运行
- 14 种 STT 引擎可选（Apple Speech/MLX/Core ML/whisper.cpp 及多家云服务），并带本地回退切换机制
- 模块化本地 Micro-RAG：按项目隔离的 SQLite 数据库、手动文件变更扫描、三层重排
- 隐身窗口保护（屏幕共享屏蔽、全局快捷键、Dock 图标伪装）与单 Keychain 密钥库

## 适用场景

- 参加外语会议时获取实时双语字幕与滚动回看
- 发言前基于本地文档与历史会议记录生成参考回答
- 观看外语直播/讲座时使用独立双语字幕模式
- 离线环境下进行会议转录、翻译与摘要

## 场景标签

`RAG` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **Ultra-fast, near-human local bilingual translation & AI meeting sidekick for Mac — pure native Swift, zero subscri
> L22: Jump into a two-hour call in another language with smooth live captions, scroll back anytime you miss a sentence, a
> L24: **The entire stack can run 100% offline and free!** Pair **Apple Speech** or **MLX GPU transcription** with **nativ

## 星数曲线

```mermaid
xychart-beta
    title "Zonghang-FU/Meeting-Me 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 8 --> 80
    line [14, 18, 21, 29, 46, 49, 59, 74]
```

2026-12-10 14 → 2026-12-18 74（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `067dd81c9c98` · [字段定义](../../DATASET.md)*
