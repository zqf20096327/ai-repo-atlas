# vitali87/code-graph-rag

⭐ 5,493 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**开发者用知识图谱查询、理解与安全重构多语言代码库**

面向 monorepo 的代码知识图谱工具：用 Tree-sitter 解析多语言代码库（可选 libclang/go/types 等编译器前端与运行时追踪补充），将函数、类、模块及其关系存入内嵌 SQLite 图数据库，并提供确定性 Cypher 查询、语义搜索与图校验的 AST 安全重构。通过 cgr CLI、Python SDK 与 MCP server 三种接口暴露，MCP 模式下 Claude Code 等 AI 助手可直接查询和编辑代码库。需 Python 3.12+ 与 ripgrep，支持 15 种语言的完整解析。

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

- Tree-sitter 解析 15 种语言，统一图 schema 覆盖 monorepo
- 图校验的代码重构：rename/change-signature/move/extract 等
- 内嵌 SQLite 图数据库，无需数据库服务器；Memgraph/Neo4j 可选后端
- 以 MCP server 形式供 Claude Code 等 AI 助手查询与编辑代码库

## 适用场景

- 在大型 monorepo 中确定性查询符号的调用者、实现者与测试
- 让 Claude Code 通过 MCP 直接查询和编辑代码库
- 从入口点遍历调用边定位死代码与结构重复
- 追踪测试运行或 eBPF 剖析，把实际调用合并进静态图

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L64: 2. **Query, refactoring, and MCP layer** (`codebase_rag/`). Serves deterministic Cypher and graph queries, semantic
> L153: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7386d572186c` · [字段定义](../../DATASET.md)*
