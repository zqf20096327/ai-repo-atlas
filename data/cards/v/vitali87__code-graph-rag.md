# vitali87/code-graph-rag

⭐ 5,496 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**给开发者用知识图谱查询、理解与重构多语言代码库的工具**

面向 monorepo 的代码知识图谱工具：用 Tree-sitter（辅以 libclang、go/types 等编译器前端）解析多语言代码库，将函数、类、模块及调用关系存入内嵌 SQLite 图数据库，无需图数据库服务器。通过 cgr CLI、Python SDK 和 MCP 服务器提供确定性的图查询（调用者/被调用者/实现者）、语义检索与图校验的 AST 安全重构，并支持死代码检测、运行时调用追踪合并、消息主题追踪与数据库模式溯源。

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

- Tree-sitter 多语言解析，15 种语言完全支持，另有多语言结构级支持
- 内嵌 SQLite 图存储，Memgraph/Neo4j 为可选后端
- 图校验的代码重构（rename/change-signature/move/extract/inline）
- 以 MCP 服务器形式向 Claude Code 等 AI 助手暴露查询与编辑工具

## 适用场景

- 在 monorepo 中查找符号的调用者、实现者与相关测试
- 通过 AI 助手（MCP 客户端）直接查询和编辑代码库
- 从入口点追踪调用边以发现死代码与结构重复
- 追踪 SQL/ORM 读写到数据库列并跨服务比对迁移

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L66: 2. **Query, refactoring, and MCP layer** (`codebase_rag/`). Serves deterministic Cypher and graph queries, semantic
> L124: You also need Python 3.12+. The graph lives in an embedded SQLite file by default, so there is no database server 

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5463 --> 5495
    line [5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5485, 5488, 5491, 5489, 5488, 5492, 5491, 5493, 5492, 5493, 5493]
```

2026-12-04 5,465 → 2027-01-02 5,493（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `89284939afcd` · [字段定义](../../DATASET.md)*
