# vitali87/code-graph-rag

⭐ 5,489 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**开发者用知识图谱+RAG 查询、理解与编辑多语言代码库**

Code-Graph-RAG 用 Tree-sitter 及可选编译级前端（libclang、go/types、Roslyn 等）解析多语言代码库，将函数、类、模块及其关系存入内嵌 SQLite 图数据库，并支持 Memgraph/Neo4j 作为可选后端。交互式 CLI 将自然语言转为 Cypher 查询，检索匹配代码，驱动 AI 编辑与优化，支持 AST 补丁、diff 预览、死代码检测、运行时调用追踪合并，并可作为 MCP server 供 Claude Code 等客户端调用。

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

- Tree-sitter 解析多语言代码构建统一图结构的知识图谱
- 自然语言转 Cypher 查询，答案锚定真实代码结构
- 运行时追踪（测试 trace/eBPF）合并动态调用边
- 可作为 MCP server，供 Claude Code 等客户端查询与编辑代码

## 适用场景

- 用自然语言提问理解大型 monorepo 的代码结构
- 通过 agent 带 diff 预览地对代码做 AST 级修改
- 从入口点沿调用边查找死代码
- 让 Claude Code 直接查询和编辑已索引的代码库

## 场景标签

`编码 Agent` `知识图谱` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L67: 2. **RAG system** (`codebase_rag/`). An interactive CLI that turns natural language into Cypher queries, retrieves 
> L153: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 5387 --> 5500
    line [5396, 5406, 5442, 5449, 5451, 5450, 5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5485, 5488, 5491, 5489]
```

2026-11-24 5,396 → 2026-12-23 5,489（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c1134d05978f` · [字段定义](../../DATASET.md)*
