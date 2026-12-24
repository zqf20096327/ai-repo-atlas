# vitali87/code-graph-rag

⭐ 5,488 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**给开发者的代码库知识图谱 RAG：用自然语言查询与编辑多语言代码**

面向开发者的代码理解工具：用 Tree-sitter 解析多语言仓库，在默认嵌入 SQLite 的图数据库中构建代码结构知识图谱（可选 Memgraph/Neo4j 后端），并通过交互式 CLI 将自然语言转为 Cypher 查询、检索代码、驱动 AI 驱动的编辑与优化。支持 AST 精准补丁、死代码检测、ast-grep 结构化重写，以及通过 cgr trace 将运行时调用合并进图。以 PyPI 包形式发布，要求 Python 3.12+ 与 ripgrep，仅支持特定平台（依赖 cgr-graph-rs 原生扩展）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tree-sitter 解析 15 种语言，统一图 schema 覆盖 monorepo 混合语言
- 自然语言转 Cypher 查询，答案基于真实代码结构
- AST 精准补丁编辑代码并预览 diff
- 可作为 MCP server 供 MCP 客户端查询与编辑代码库

## 适用场景

- 用自然语言提问理解陌生的大型代码库
- 让 agent 基于代码图谱做结构化编辑与优化
- 从入口点沿调用边查找死代码
- 将代码图谱暴露给 Claude Code 等 MCP 客户端使用

## 场景标签

`编码 Agent` `知识图谱` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L65: 2. **RAG system** (`codebase_rag/`). An interactive CLI that turns natural language into Cypher queries, retrieves 
> L151: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5398 --> 5499
    line [5406, 5442, 5449, 5451, 5450, 5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5485, 5488, 5491, 5489, 5489]
```

2026-11-25 5,406 → 2026-12-24 5,489（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `53550a48186e` · [字段定义](../../DATASET.md)*
