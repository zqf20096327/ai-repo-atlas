# benmaster82/Kwipu

⭐ 616 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/benmaster82/Kwipu) · [官网](https://benmaster82.github.io/Kwipu/) · 个人维护

**面向 Obsidian/Markdown 笔记的本地 Graph RAG 问答引擎**

把 .md/.txt/.pdf/.docx 文档夹（含 Obsidian vault）构建为属性图 RAG 索引：从 wikilink 与 YAML frontmatter 提取结构化关系，用 LLM 从文本块提取语义关系，经向量+BM25+时间元数据的混合检索生成带引用来源的回答。提供终端、3D 网页图与 MCP 三种入口，支持监听文件夹增量更新。中文以 Han 字符 bigram 参与 BM25 检索，README 明确说明非完整分词。LLM 默认经 Ollama 的 gpt-oss:20b-cloud，可切换本地模型或 Pithos 服务器。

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

- 从 wikilink 与 YAML frontmatter 提取实体关系，语义关系由 LLM 提取并保留来源块引用
- 混合检索：向量相似度 + BM25 + 时间元数据 + 可选同义词检索
- 终端、3D 网页界面与 MCP 三种访问方式，文件夹监听自动更新索引
- 支持中/英/意/法/德/西/葡等语言模式

## 适用场景

- 在终端或浏览器中用自己的笔记提问并获得带出处的回答
- 检索 Obsidian vault 中的会议决策与项目时间线
- 通过 MCP 将个人知识库接入 AI 客户端

## 场景标签

`RAG` `文档问答` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L17: Kwipu turns a folder of documents into a property-graph RAG index that you can explore and query from an interactiv
> L113: - Builds a property graph from `.md`, `.txt`, `.pdf`, and `.docx` documents.
> L116: - Grounds answers in source chunks and returns citations.

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Kwipu 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 615 --> 619
    line [616, 617, 618, 617, 616, 616]
```

2026-12-03 616 → 2027-01-01 616（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c6ddda6aa065` · [字段定义](../../DATASET.md)*
