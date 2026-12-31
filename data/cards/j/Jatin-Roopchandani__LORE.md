# Jatin-Roopchandani/LORE

⭐ 339 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Jatin-Roopchandani/LORE) · [官网](https://lore.jrvn.site) · 个人维护

**电子书 AI 阅读器：知识图谱问答，每句附引用且不剧透**

开源电子书阅读器，支持在电脑或手机上阅读自有 EPUB/PDF。点击句子提问，回答基于书籍文本并逐句引用出处，且不检索当前章节之后的内容以防剧透。核心机制：LLM 抽取人物/地点/事件构建知识图谱（Kuzu）+ 向量库（LanceDB），问答前按阅读进度做预过滤。支持 Gemini/Claude/OpenAI 或本地模型，嵌入默认经 Ollama 本地运行；提供 MCP server 供 Claude 类客户端调用。可用 Docker 或源码自托管，需无 DRM 的书籍。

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

- 逐句引用出处并做二次校验，剔除书中不支持的陈述
- 按阅读进度做章节上限预过滤，检索不到后续章节
- 为每本书构建知识图谱，支持人物档案、时间线与关系路径探索
- MCP server 供 claude.ai/Claude Desktop/Claude Code 检索书库

## 适用场景

- 边读电子书边对看不懂的句子提问而不被剧透
- 跨系列追问角色从第一册到第五册的变化
- 自托管私人书库并接入 Claude 使用

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L20: LORE is an open-source reader for your own e-books. Read an EPUB or PDF in it,
> L22: and ask: LORE answers **from the text itself**, cites the passage behind every
> L41: - **Never a spoiler.** LORE asks how much you've read, then follows you from chapter to chapter. Answers, the graph

## 星数曲线

```mermaid
xychart-beta
    title "Jatin-Roopchandani/LORE 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 250 --> 347
    line [258, 273, 287, 292, 293, 296, 298, 316, 322, 325, 326, 327, 328, 329, 332, 333, 334, 336, 337, 338, 339]
```

2026-12-02 258 → 2026-12-31 339（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4b17b85e1b5d` · [字段定义](../../DATASET.md)*
