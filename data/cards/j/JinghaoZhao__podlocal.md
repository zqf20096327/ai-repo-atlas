# JinghaoZhao/podlocal

⭐ 10 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/JinghaoZhao/podlocal) · [官网](https://podlocal.madvincent.app) · 个人维护 · 中文 README

**本地优先的 AI 播客客户端与知识库，转写+双语笔记+RAG 问答**

开源本地播客客户端与知识库：内置 iTunes 播客搜索与 RSS/OPML 订阅，读取 Apple Podcasts、Spotify、YouTube、小宇宙等平台的单集链接与本地音频；本地 ASR（Apple Silicon 默认 MLX，Linux/Windows/Docker 用 faster-whisper）生成转写与说话人分隔；提供 9 种语言的双语笔记、单集/全库 RAG 问答（带 [MM:SS] 时间戳跳转音频），以及 11 种导出目标（Obsidian、Notion、Logseq、Anki 等）。AI 侧支持 14 个平台，含 Ollama/LM Studio 等本地离线选项，API key 存本地文件。分发形式包括 macOS App、Docker、PWA、SwiftUI iOS 与 CLI。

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

- 本地 ASR：Apple Silicon 默认 MLX 后端，Linux/Windows/Docker 自动回退 faster-whisper
- 14 个 AI 平台接入，含 Ollama/LM Studio/vLLM/llama.cpp 等本地离线选项
- 11 种导出目标：Obsidian、Notion、Readwise、Logseq、Anki、Tana、SRT/VTT、HTML、JSON
- 单集与全库 RAG 问答，时间戳可点击跳转音频

## 适用场景

- 把播客转写为可搜索、可问答的本地知识库
- 在 Obsidian/Notion/Logseq/Anki 中沉淀播客笔记
- 基于自己的播客库做跨单集问答检索
- 为外语播客生成双语对照笔记

## 场景标签

`知识库管理` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: **Open-source, AI-native local podcast client & knowledge base — a local-first Podwise & Snipd alternative with buil
> L10: Local ASR: MLX + CoreML + faster-whisper
> L19: **PodLocal** turns any podcast into a fast, private, searchable knowledge base — **100% local and self-hosted**, wi

## 星数曲线

```mermaid
xychart-beta
    title "JinghaoZhao/podlocal 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 10, 10]
```

2026-12-13 5 → 2026-12-26 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f4c7a46cd226` · [字段定义](../../DATASET.md)*
