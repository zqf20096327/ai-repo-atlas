# vitali87/code-graph-rag

⭐ 5,489 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vitali87/code-graph-rag) · [官网](https://code-graph-rag.com) · 个人维护

**面向开发者的代码库知识图谱 RAG 工具：自然语言查询与编辑代码**

Code-Graph-RAG 用 Tree-sitter 及编译器级前端解析多语言代码库，把函数、类、模块及其关系构建为知识图谱，默认存于内嵌 SQLite，无需数据库服务器。交互式 CLI 将自然语言转为 Cypher 查询，检索代码并驱动 AI 编辑与优化；支持 AST 精准补丁、死代码检测、运行时 trace 叠加。可运行于 monorepo 的混合语言统一图谱。通过 PyPI 发布，需 Python 3.12+ 与 ripgrep，仅提供 CPython 3.12+ 的原生扩展，且仅限特定平台。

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

- Tree-sitter 多语言解析构建代码知识图谱，支持 15 种语言的完整支持
- 自然语言转 Cypher 查询，答案基于真实代码结构
- 内嵌 SQLite 图数据库，默认无需数据库服务器或 Docker
- 可作为 MCP server 供 Claude Code 等 MCP 客户端调用

## 适用场景

- 用自然语言提问来理解大型 monorepo 的代码结构
- 让 agent 通过 AST 补丁以 diff 预览方式修改代码
- 从入口点遍历调用边查找死代码
- 把测试运行或生产 eBPF profile 的实际调用轨迹叠加进图谱

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L32: Code-Graph-RAG parses a multi-language codebase with Tree-sitter, sharpened by compiler-grade frontends and runtime
> L53: - Ask questions about the codebase in natural language and get answers grounded in the real structure.
> L152: Code-Graph-RAG runs as an MCP server so Claude Code and other MCP clients can query and edit your codebase directl

## 星数曲线

```mermaid
xychart-beta
    title "vitali87/code-graph-rag 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5398 --> 5499
    line [5406, 5442, 5449, 5451, 5450, 5456, 5457, 5461, 5465, 5467, 5469, 5471, 5478, 5476, 5477, 5478, 5481, 5484, 5485, 5488, 5491, 5489, 5489]
```

2026-11-25 5,406 → 2026-12-24 5,489（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e3834e2e9de9` · [字段定义](../../DATASET.md)*
