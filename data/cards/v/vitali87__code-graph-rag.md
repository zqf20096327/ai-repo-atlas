# vitali87/code-graph-rag

⭐ 5,456 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**为开发者解析代码库构建知识图谱，用自然语言查询与编辑代码**

基于 Tree-sitter 多语言解析器读取代码仓库，抽取函数、类、方法及其关系，存入内嵌 SQLite 图数据库（无需服务器），并通过交互式 CLI 将自然语言转为 Cypher 查询，检索代码并驱动 AI 编辑与优化。支持 AST 手术式补丁、diff 预览、死代码检测、运行时 trace 叠加，以及作为 MCP server 供 Claude Code 等客户端调用。需 Python 3.12+ 与 ripgrep，原生扩展仅支持特定平台架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tree-sitter 解析 15 种语言并构建统一图 schema 的知识图谱
- 内嵌 SQLite 图数据库，无需 Docker、cmake 或数据库服务器
- 自然语言转 Cypher 查询，AST 补丁与 diff 预览编辑
- 可作为 MCP server 供 Claude Code 等客户端接入

## 适用场景

- 在多语言 monorepo 中用自然语言查询代码结构与实现
- 通过 AI agent 定位并编辑代码，改动前预览 diff
- 从入口点沿调用边检测死代码
- 让 Claude Code 等工具直接查询和编辑自己的代码库

## 场景标签

`编码 Agent` `知识图谱` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L35: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L72: 2. **RAG system** (`codebase_rag/`). An interactive CLI that turns natural language into Cypher queries, retrieves 
> L158: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 5262 --> 5473
    line [5288, 5293, 5297, 5303, 5306, 5279, 5345, 5347, 5350, 5351, 5354, 5355, 5357, 5379, 5384, 5393, 5392, 5396, 5406, 5442, 5449, 5451, 5450, 5456]
```

2026-10-28 5,288 → 2026-11-30 5,456（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e9517ac66318` · [字段定义](../../DATASET.md)*
