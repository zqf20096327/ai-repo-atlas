# Zonghang-FU/Meeting-Me

⭐ 115 · Swift · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Zonghang-FU/Meeting-Me) · [官网](https://github.com/Zonghang-FU/Meeting-Me/releases/latest) · 个人维护 · 中文 README

**macOS 本地 AI 会议助手：实时双语翻译、转录与本地 RAG 问答**

原生 Swift 编写的 macOS 浮动面板会议助手：提供双轨系统音频/麦克风捕获、WebRTC AEC3 回声消除、流式双语字幕、实时 GPU 转录、本地 Micro-RAG 知识库与联网搜索问答，会议结束后在本机保留分段音频、时间戳转录与结构化摘要。转录引擎覆盖 Apple Speech、MLX/Core ML 本地模型与多家云 STT；翻译可走本地 Hy-MT3 1.8B（Metal）、Ollama、Apple 离线翻译或云服务。应用约 10 MB，模型按需下载，整栈可完全离线运行；窗口共享防护不能保证在所有共享场景下隐身。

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

- 本地流式翻译引擎：句子边界检测、分句拼接、单句实时预览
- 多引擎转录：Apple Speech、MLX（Nemotron 3.5/Qwen3-ASR）、Core ML、whisper.cpp 及多家云 STT，含自动 ASR 故障切换
- 模块化本地 Micro-RAG：Qwen3-Embedding-0.6B + SQLite FTS5 + vDSP 余弦检索，按项目隔离数据库
- 隐身窗口保护：屏幕捕获防护、点击穿透、Dock 图标伪装、全局热键

## 适用场景

- 参加外语会议时获得实时双语字幕并回看遗漏内容
- 轮到自己发言时基于本地笔记和过往会议生成可口头使用的回答
- 将本地文档与历史会议建为隐私知识库，在会中按需引用
- 完全离线环境下进行转录与翻译，不产生 API 费用

## 场景标签

`知识库管理` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L9: Near-human local live translation · Real-time GPU transcription · Local Micro-RAG · Web-search AI Q&A · Free Cluely 
> L32: Jump into a two-hour call in another language with smooth live captions, scroll back anytime you miss a sentence, a
> L34: **The entire stack can run 100% offline and free!** Pair **Apple Speech** or **MLX GPU transcription** with **nativ

## 星数曲线

```mermaid
xychart-beta
    title "Zonghang-FU/Meeting-Me 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 124
    line [14, 18, 21, 29, 46, 49, 59, 74, 88, 89, 101, 105, 106, 109, 111, 112, 113, 114, 114]
```

2026-12-10 14 → 2027-01-02 114（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0643dc302e01` · [字段定义](../../DATASET.md)*
