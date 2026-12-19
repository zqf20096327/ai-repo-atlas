# louvain-ai/louvain-engine

⭐ 26 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/louvain-ai/louvain-engine) · [官网](https://louvain.ai/engine) · 组织维护

**企业 AI agent 的带权限围栏混合检索引擎**

自托管的检索引擎：对企业文档做关键词（BM25 sidecar）与向量（pgvector）混合搜索，每条查询在 SQL WHERE 子句内先行执行权限围栏，避免检索后过滤导致的 top-k 缺失与计数/片段泄露。文档经文件读取器解析为 passage 后索引进 Postgres + pgvector；以 MCP 工具（search/lookup/read 三个）和 HTTP、浏览器界面三种方式暴露，插件以普通函数形式在 engine.config.ts 中声明，可替换读取器、来源、重排器等部件。依赖 Docker Compose、Node 22、pnpm 10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权限围栏写入每条 SQL 语句的 WHERE 子句，隐藏文档不参与排序/计数/返回
- 关键词与向量混合检索，可选重排器（本地 BAAI/bge-reranker-v2-m3 或 Cohere API）
- 通过 MCP 三工具（search/lookup/read）向 agent 提供带来源的文档
- 插件式架构：文件读取器、来源、redact 步骤、重排器均可在 config 中声明替换

## 适用场景

- 给企业内部 agent 接入带权限控制的文档搜索
- 搭建自托管 RAG 检索层，把召回结果交给自己的 agent 生成答案
- 按读者授权隔离文档集合的企业搜索

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: The open retrieval engine behind Louvain: it finds the right document in your company’s files, behind a permission
> L27: **Fits your stack.** MCP tools for your agents, plugins as plain functions, and Postgres underneath. Open source,
> L131: - **Three ways in.** MCP tools for your agent at `/mcp`, an HTTP door for ingest (off unless configured), and

## 星数曲线

```mermaid
xychart-beta
    title "louvain-ai/louvain-engine 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 36
    line [6, 7, 8, 10, 15, 17, 18, 19, 21, 22, 33, 34, 27, 26, 26]
```

2026-11-20 6 → 2026-12-19 26（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c7131b57c266` · [字段定义](../../DATASET.md)*
