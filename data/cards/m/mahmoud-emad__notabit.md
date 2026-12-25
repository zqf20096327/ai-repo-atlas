# mahmoud-emad/notabit

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mahmoud-emad/notabit) · [官网](https://mahmoud-emad.github.io/notabit/) · 个人维护

**自托管开源 NotebookLM 替代品：把资料转成课程与笔记**

自托管的 学习室：把 PDF、Office 文件、网页、YouTube 视频、音视频录音、粘贴笔记等汇入集合，生成旁白幻灯片、视频/音频概述、思维导图、学习笔记与带引用的问答，每条论断链接回原文片段。通过 Docker Compose 在本机或服务器运行，数据存自有 Postgres；接入多家 LLM 提供商或本地 Ollama/LM Studio，可按任务混用模型。另作为 MCP server 暴露工具供外部 agent 读写集合与提问。MIT 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源材料生成旁白幻灯片、视频/音频概述、思维导图与笔记
- 每条回答带原文引用，可逐条溯源
- 支持多家云 LLM 与本地 Ollama/LM Studio，按任务混用模型
- 内置 MCP server（HTTP 与 stdio），供外部 agent 调用

## 适用场景

- 把课程 PDF 与录播视频整理成带旁白的复习材料
- 基于自有文档做带引用的问答并把回答存为笔记
- 全离线环境下处理敏感资料生成学习内容
- 通过 MCP 让自己的 agent 读取集合并提引用问题

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **The open-source, self-hosted NotebookLM alternative.**
> L4: Turn PDFs, web pages, YouTube videos and recordings into narrated slide decks, video and audio overviews, mind maps 
> L44: - **Any model.** Bring your own key for OpenRouter, OpenAI, Anthropic, Gemini, Azure OpenAI, Mistral, Groq, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "mahmoud-emad/notabit 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-07", "2026-12-17", "2026-12-23", "2026-12-25"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-11-26 14 → 2026-12-25 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a6caf254fedb` · [字段定义](../../DATASET.md)*
