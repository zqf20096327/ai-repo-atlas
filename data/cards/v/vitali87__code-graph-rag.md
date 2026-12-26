# vitali87/code-graph-rag

⭐ 5,492 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**给开发者用知识图谱+RAG 索引和查询多语言代码库**

解析多语言代码库并用 Tree-sitter 及编译器级前端构建知识图谱，默认存于嵌入式 SQLite（无需数据库服务器），Memgraph/Neo4j 为可选后端。通过 cgr CLI、Python SDK 与 MCP server 提供确定性图查询、语义检索与图校验重构（rename/move/extract 等），支持死代码检测与运行时 trace 合并。需 Python 3.12+ 与 ripgrep，原生扩展仅支持特定平台。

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

- Tree-sitter 解析 15 种语言并统一建图，编译器前端补充精确事实
- 图校验的安全重构：rename、change-signature、move、extract、AST 补丁
- 以 MCP server 形式供 Claude Code 等 AI 助手查询和编辑代码库
- cgr trace 将测试运行或 eBPF 采样的实际调用合并进图

## 适用场景

- 在 monorepo 中确定性查询任意符号的调用者/实现/测试
- 让 Claude Code 通过 MCP 直接查询和修改代码库
- 从入口点遍历调用边定位死代码与结构重复
- 重命名/移动函数时基于图验证避免破坏引用

## 场景标签

`知识图谱` `RAG` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L63: 2. **Query, refactoring, and MCP layer** (`codebase_rag/`). Serves deterministic Cypher and graph queries, semantic
> L150: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5445 --> 5496
    line [5449, 5451, 5450, 5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5485, 5488, 5491, 5489, 5488, 5492]
```

2026-11-27 5,449 → 2026-12-26 5,492（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6b62aa7f4e61` · [字段定义](../../DATASET.md)*
