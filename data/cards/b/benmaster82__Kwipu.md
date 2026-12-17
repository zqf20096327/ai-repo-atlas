# benmaster82/Kwipu

⭐ 616 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/benmaster82/Kwipu) · [官网](https://benmaster82.github.io/Kwipu/) · 个人维护

**面向 Obsidian 笔记的本地 Graph RAG 问答工具**

将 Markdown/TXT/PDF/DOCX 文档夹构建为属性图 RAG 索引：从 wikilink 与 YAML frontmatter 抽取结构化关系，用 LLM 抽取语义关系，并以向量+BM25+时间元数据的混合检索返回带引用的回答。提供终端、3D Web 界面与 MCP server 三种访问方式，支持多语言模式与文件夹监听增量更新。LLM 通过 Ollama（嵌入必需）或 Pithos（OpenAI 兼容端点）本地运行，默认云模型模式会外发数据，需用户在建索引前选择。安装依赖 Python 3.12+、Git，Web 界面另需 Node.js。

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

- 从 wikilink 与 YAML frontmatter 抽取结构关系，LLM 抽取语义关系并保留来源链接
- 向量+BM25+时间元数据混合检索，回答附带引用
- 终端、3D Web 图谱与 MCP server 三种访问入口
- 支持英/意/法/德/西/葡语的关系抽取模式

## 适用场景

- 在终端里对自己的 Obsidian vault 提问并获得带出处的回答
- 在 3D 图谱中浏览笔记实体、关系与回链
- 通过 MCP 客户端把本地笔记知识接入 AI 工具
- 索引会议与项目笔记后重建决策时间线

## 场景标签

`RAG` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: Kwipu turns a folder of documents into a property-graph RAG index that you can explore and query from an interactiv
> L97: - Builds a property graph from `.md`, `.txt`, `.pdf`, and `.docx` documents.
> L100: - Grounds answers in source chunks and returns citations.

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Kwipu 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-17"]
    y-axis "stars" 612 --> 617
    line [613, 614, 615, 616, 616]
```

2026-11-18 613 → 2026-12-17 616（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3ac3e87972ae` · [字段定义](../../DATASET.md)*
