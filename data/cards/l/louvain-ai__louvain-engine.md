# louvain-ai/louvain-engine

⭐ 26 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/louvain-ai/louvain-engine) · [官网](https://louvain.ai/engine) · 组织维护

**企业 AI agent 的权限感知混合检索引擎，自托管，经 MCP 提供**

面向 agent 与 RAG 的自托管检索引擎：对文件夹、记录或 HTTP 来源做摄取，在 Postgres+pgvector 中建立关键词（BM25 sidecar）与向量（嵌入 sidecar）双索引，每条查询在 WHERE 子句内执行权限围栏，避免后置过滤的 top-k 饥饿与计数/摘要泄漏。插件以普通函数配置（readers、retrievers、reranker、redact 等），支持 profile 多配置切换。需 Docker Compose、Node 22、pnpm 10；首次构建需访问 Hugging Face 下载约 0.7GB 包与嵌入模型。无账号体系，权限以 collection 为粒度。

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

- 每次查询在 SQL WHERE 内执行权限围栏，隐藏文档不参与排序/计数/返回
- 关键词+向量混合检索，可插拔 reranker（本地 BGE sidecar 或 Cohere API）
- 经 MCP 提供三个工具（search/lookup/read），支持 `claude mcp add` 接入
- 插件架构：七类插件均可通过 ./engine plugin new 一键生成带测试的包

## 适用场景

- 给企业内部 agent 接入带权限检查的文档检索
- 让不同读者只能检索到各自有权访问的文档集合
- 自托管 RAG 检索层，文档不出本机

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: fence, and hands it to your agent with its source, self-hosted, over MCP and HTTP.
> L138: Gives an agent the three tools over MCP, with the token the server wrote. The server listens at
> L27: **Fits your stack.** MCP tools for your agents, plugins as plain functions, and Postgres underneath. Open source,

## 星数曲线

```mermaid
xychart-beta
    title "louvain-ai/louvain-engine 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-28"]
    y-axis "stars" 18 --> 35
    line [19, 21, 22, 33, 34, 27, 26, 26]
```

2026-11-29 19 → 2026-12-28 26（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e5a4ac435d18` · [字段定义](../../DATASET.md)*
