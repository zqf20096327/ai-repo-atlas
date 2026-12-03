# srclight/srclight

⭐ 61 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/srclight/srclight) · [官网](https://srclight.dev) · 个人维护

**为 AI 编码代理提供本地代码库索引与查询的 MCP 服务器**

Srclight 用 SQLite FTS5、tree-sitter 与嵌入向量构建代码库索引，通过 MCP 协议向 AI 编码代理提供符号搜索、调用图、影响分析、语义搜索、构建系统分析、文档抽取等工具，CLI 亦可直接调用任一工具并以 JSON 输出。索引按内容哈希增量更新，git 钩子自动重建；多仓库工作区支持跨库查询。每条结果带索引新鲜度标记与跳过文件清单。运行需 Python 3.11+ 与 Git，语义搜索为可选功能，需本地 Ollama 提供嵌入模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 个 MCP 工具：符号搜索、调用图、社区检测、影响分析、git 变更智能等
- 4 种搜索模式与 RRF 混合检索（关键词+语义）
- 每条结果携带 index_freshness 新鲜度标记与未索引扩展名统计
- 19 种语言解析、10 种文档格式抽取、可选 OCR，全本地运行无云端依赖

## 适用场景

- 让 Claude Code 或 Cursor 用一次结构化查询替代多轮 grep 搜索
- 编辑函数前用调用图查看影响范围
- 离线/隔离环境下做语义代码搜索
- 多仓库工作区中统一搜索所有项目

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **Deep code indexing for AI agents.** SQLite FTS5 + tree-sitter + embeddings + MCP.
> L35: - **MCP server** — works with Claude Code, Cursor, and any MCP client
> L146: # Install from PyPI

## 星数曲线

```mermaid
xychart-beta
    title "srclight/srclight 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-22", "2026-11-26", "2026-12-03"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-10-31 59 → 2026-12-03 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e8c06e392690` · [字段定义](../../DATASET.md)*
