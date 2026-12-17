# vitali87/code-graph-rag

⭐ 5,485 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**面向开发者：将代码库构建为知识图谱并用自然语言查询与编辑**

Code-Graph-RAG 用 Tree-sitter 解析多语言代码库，将函数、类、模块及其关系存入内嵌 SQLite 图数据库（默认无需数据库服务器），并经交互式 CLI 将自然语言转为 Cypher 查询、检索代码并驱动 AI 编辑与优化。支持编译级前端增强（libclang、go/types 等）与运行时追踪（cgr trace）。以 PyPI 包分发，需 Python 3.12+ 与 ripgrep，原生扩展仅支持特定平台。另提供 MCP 服务器模式及托管/本地化部署的企业服务。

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

- Tree-sitter 解析多语言代码库并构建内嵌 SQLite 知识图谱，无需图数据库服务器
- 自然语言转 Cypher 查询，检索函数/类/方法的真实源码
- AST 级补丁编辑代码并预览 diff，支持死代码检测与运行时追踪合并
- 可作为 MCP 服务器供 Claude Code 等 MCP 客户端查询与编辑代码库

## 适用场景

- 用自然语言提问理解大型 monorepo 的代码结构
- 通过 Agent 做 AST 级精准代码编辑并预览差异
- 从调用边定位死代码
- 在 MCP 客户端中直接查询和编辑自己的代码库

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L35: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L70: 2. **RAG system** (`codebase_rag/`). An interactive CLI that turns natural language into Cypher queries, retrieves 
> L156: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5369 --> 5494
    line [5379, 5384, 5393, 5392, 5396, 5406, 5442, 5449, 5451, 5450, 5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5484]
```

2026-11-18 5,379 → 2026-12-17 5,484（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ebb60e74ca11` · [字段定义](../../DATASET.md)*
