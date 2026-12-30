# vitali87/code-graph-rag

⭐ 5,493 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**面向开发者：将多语言代码库构建为知识图谱并支持查询与重构**

Code-Graph-RAG 用 Tree-sitter 解析多语言代码库，将函数、类、模块及其关系写入嵌入式 SQLite 图数据库，并通过 CLI（cgr）、Python SDK 和 MCP 服务提供确定性图查询、语义检索与图校验的代码重构（rename/move/extract 等）。支持单仓库多语言统一图结构，可选 Memgraph/Neo4j 后端；可通过 MCP 供 Claude Code 等外部 AI 助手调用。运行需 Python 3.12+ 与 ripgrep，原生扩展仅支持特定平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tree-sitter 解析多语言代码库并构建嵌入式知识图谱（SQLite，无需图数据库服务器）
- 通过 CLI、Python SDK 与 MCP 服务提供图查询、语义检索与 AST 安全重构
- 可选编译器级前端（libclang、go/types 等）与运行时 trace 合并调用关系
- 通过 ast-grep 支持结构性 AST 模式搜索与重写

## 适用场景

- 查询任意符号的调用者、被调用者、实现与导入关系
- 在多语言 monorepo 中做结构化代码搜索与安全重构
- 从入口点出发检测死代码与结构重复
- 让 Claude Code 等 MCP 客户端直接查询和编辑代码库

## 场景标签

`知识图谱` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L64: 2. **Query, refactoring, and MCP layer** (`codebase_rag/`). Serves deterministic Cypher and graph queries, semantic
> L122: You also need Python 3.12+ and `ripgrep`. The graph lives in an embedded SQLite file by default, so there is no da

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 5453 --> 5496
    line [5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5485, 5488, 5491, 5489, 5488, 5492, 5491, 5493]
```

2026-12-01 5,456 → 2026-12-30 5,493（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9b24e1ee77d0` · [字段定义](../../DATASET.md)*
