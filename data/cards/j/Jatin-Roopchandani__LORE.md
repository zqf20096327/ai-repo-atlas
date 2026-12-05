# Jatin-Roopchandani/LORE

⭐ 292 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Jatin-Roopchandani/LORE) · [官网](https://lore.jrvn.site) · 个人维护

**面向自有电子书的 AI 阅读器：知识图谱问答且句句引用、不剧透**

LORE 是开源 AI 阅读器，将 EPUB/PDF 书籍处理为角色、地点、事件的知识图谱（Kuzu + LanceDB），问答时每次检索都施加阅读进度章节上限以避免剧透，生成的每句话附带原文引用并经第二遍校验删去文本不支持的表述。可通过 Web 界面、CLI（lore ingest/ask）或 MCP 服务器从 Claude 客户端使用；支持 Gemini/Claude/OpenAI 密钥或 llama.cpp/vLLM/LM Studio/Ollama 本地模型。提供托管 beta 与 Docker 自托管两种运行方式，当前处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每句回答引用原文段落并做二次校验，可点击跳到书中位置
- 按阅读进度在检索层强制章节上限，防止模型看到后续内容
- 跨系列提问与角色/时间线/关系图谱探索
- MCP 服务器接入 Claude 桌面端/网页端/CLI

## 适用场景

- 边读书边向自己藏书提问且不担心剧透
- 追问角色跨卷的变化与世界观设定
- 在 Claude 中直接检索自己的电子书库
- 自托管私有书库保证数据在本机

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L19: LORE is an open-source AI reader for your e-books. It turns each book into a
> L29: - **Spoiler-safe.** Set your reading progress per book. Answers, the graph, character profiles and timelines all st
> L33: - **Bring your own model.** Gemini (the free tier works), Claude or OpenAI for reading and writing; embeddings run 

## 星数曲线

```mermaid
xychart-beta
    title "Jatin-Roopchandani/LORE 星数(近 15 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 319
    line [14, 19, 25, 38, 47, 52, 55, 56, 186, 226, 244, 258, 273, 287, 292]
```

2026-11-14 14 → 2026-12-05 292（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `02d4f7296113` · [字段定义](../../DATASET.md)*
