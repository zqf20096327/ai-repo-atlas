# benmaster82/Kwipu

⭐ 617 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/benmaster82/Kwipu) · [官网](https://benmaster82.github.io/Kwipu/) · 个人维护 · 中文 README

**本地 Graph RAG 引擎：让 Markdown 笔记可被自然语言提问**

将 Markdown 文档文件夹（含 Obsidian vault）构建为属性图 RAG 索引：从 wikilink 与 YAML frontmatter 抽取结构化关系，用 LLM 抽取语义关系，检索融合向量相似度、BM25 与时间元数据，答案附来源引用。提供终端、3D Web 界面与 MCP 三种入口，支持 .md/.txt/.pdf/.docx，默认经 Ollama 使用嵌入模型，LLM 可选云端或本地（Pithos/Ollama）。默认云端 LLM 会外发文档片段，需在索引前选择模式。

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

- 属性图构建：wikilink/frontmatter 结构关系 + LLM 语义关系抽取
- 混合检索：向量 + BM25 + 时间元数据 + 可选同义词检索
- 三种访问入口：交互终端、3D Web 图谱界面、MCP 服务
- 中文 Han 字符二元组参与 BM25 检索，无需额外分词依赖

## 适用场景

- 对我的 Obsidian 笔记直接用自然语言提问并查看出处
- 从会议记录中重建决策时间线与责任人
- 对比不同笔记中的人物、角色与关联文档
- 通过 MCP 客户端把知识库接入 AI 助手

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L16: Kwipu turns a folder of documents into a property-graph RAG index that you can explore and query from an interactiv
> L113: - Combines vector similarity, BM25, temporal metadata, and optional synonym retrieval.
> L114: - Grounds answers in source chunks and returns citations.

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Kwipu 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 615 --> 619
    line [616, 617, 618, 617, 617]
```

2026-12-01 616 → 2026-12-30 617（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `fccf4e5eb1cd` · [字段定义](../../DATASET.md)*
