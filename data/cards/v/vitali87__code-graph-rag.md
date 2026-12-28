# vitali87/code-graph-rag

⭐ 5,491 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**为多语言代码库构建知识图谱，供 AI 助手查询与安全重构**

Code-Graph-RAG 用 Tree-sitter 解析多语言代码库（可选编译器级前端与运行时 trace），将函数、类、模块及其关系存入嵌入式 SQLite 图数据库，无需数据库服务器。通过 cgr CLI、Python SDK 与 MCP 服务器提供确定性图查询、语义搜索和图验证的 AST 重构（rename、change-signature 等），支持死代码检测与结构重复检测。可作为 MCP 服务器接入 Claude Code 等外部 AI 助手直接查询和编辑代码库。需 Python 3.12+ 与 ripgrep，仅支持特定平台的预编译原生扩展。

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

- Tree-sitter 解析 + 嵌入式 SQLite 图数据库，无需服务器或 Docker
- 提供 cgr CLI、Python SDK 与 MCP 服务器三种访问方式
- 图验证的 AST 安全重构：rename、change-signature、move、extract 等
- 支持运行时 trace（测试运行或 eBPF profile）合并动态调用边

## 适用场景

- 让 Claude Code 等 AI 助手通过 MCP 直接查询和编辑代码库
- 在 monorepo 中按符号查询调用者、被调用者、实现与测试
- 查找死代码与结构重复
- 对多语言代码库做图验证的安全重构

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L60: 2. **Query, refactoring, and MCP layer** (`codebase_rag/`). Serves deterministic Cypher and graph queries, semantic

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5446 --> 5496
    line [5450, 5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5485, 5488, 5491, 5489, 5488, 5492, 5491, 5491]
```

2026-11-29 5,450 → 2026-12-28 5,491（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ca8ff88e8b82` · [字段定义](../../DATASET.md)*
