# vitali87/code-graph-rag

⭐ 5,484 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**面向开发者的多语言代码库知识图谱 RAG 查询与编辑 CLI**

将仓库解析为知识图谱的代码理解工具：用 Tree-sitter 与编译器级前端提取函数、类、模块及其关系，存入默认内嵌 SQLite 的图数据库（可选 Memgraph/Neo4j 后端）。交互式 CLI 将自然语言转为 Cypher 查询，支持按名称或意图取回源码、AST 级补丁编辑、死代码检测、ast-grep 结构化搜索，以及 cgr trace 将运行时调用合并进图。以 PyPI 包发布，含 MCP server 模式供 Claude Code 等 MCP 客户端接入；另提供付费的云托管与本地部署服务。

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

- Tree-sitter 解析 15+ 种语言，统一图 schema 支持混语言 monorepo
- 自然语言转 Cypher 查询内嵌 SQLite 图数据库，无需数据库服务器
- cgr trace 合并测试运行或 eBPF 生产剖析的动态调用边
- 以 MCP server 运行，供 Claude Code 等 MCP 客户端查询与编辑代码库

## 适用场景

- 在大型 monorepo 中用自然语言检索函数与类的真实结构
- 让 agent 以 AST 补丁加 diff 预览的方式修改代码
- 从入口点沿调用边查找死代码
- 将代码图接入 MCP 客户端进行问答与编辑

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L35: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L71: 2. **RAG system** (`codebase_rag/`). An interactive CLI that turns natural language into Cypher queries, retrieves 
> L157: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5345 --> 5496
    line [5357, 5379, 5384, 5393, 5392, 5396, 5406, 5442, 5449, 5451, 5450, 5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484]
```

2026-11-17 5,357 → 2026-12-16 5,484（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3d08c64caec6` · [字段定义](../../DATASET.md)*
