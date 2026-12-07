# vitali87/code-graph-rag

⭐ 5,469 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**为多语言代码库建知识图谱，用自然语言查询与编辑代码**

以 Tree-sitter 解析多语言代码库，结合 libclang、go/types 等编译器级前端与运行时 trace，把函数、类、模块及其关系写入内嵌 SQLite 图数据库，无需图数据库服务。CLI 将自然语言转为 Cypher 查询，支持问答、按意图取源码、AST 精准补丁编辑（带 diff 预览）、死代码检测与调用链追踪。支持 Python、TypeScript、Go、Rust 等 15 种语言。通过 MCP server 供 Claude Code 等客户端调用。需 Python 3.12+ 与 ripgrep，平台限 Linux/macOS/Windows x64。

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

- Tree-sitter + 编译器级前端构建统一 schema 的代码知识图谱
- 自然语言转 Cypher 查询与 AI 驱动的 AST 手术式代码编辑
- 默认内嵌 SQLite 图存储，无数据库服务器；Memgraph/Neo4j 为可选后端
- 可作 MCP server 供 Claude Code 等客户端查询与编辑代码库

## 适用场景

- 在大型 monorepo 中用自然语言问答定位代码结构
- 索引后查找死代码并按最佳实践优化代码
- 让 Claude Code 通过 MCP 直接查询和编辑代码库
- 用 cgr trace 将运行时调用合并进静态图分析

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L35: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L70: 2. **RAG system** (`codebase_rag/`). An interactive CLI that turns natural language into Cypher queries, retrieves 
> L156: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5260 --> 5488
    line [5279, 5345, 5347, 5350, 5351, 5354, 5355, 5357, 5379, 5384, 5393, 5392, 5396, 5406, 5442, 5449, 5451, 5450, 5456, 5457, 5461, 5465, 5467, 5469]
```

2026-11-07 5,279 → 2026-12-07 5,469（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `bf305c3ca6a1` · [字段定义](../../DATASET.md)*
