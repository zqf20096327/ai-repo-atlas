# svetlovtech/capsa

⭐ 46 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**给 AI agent 提供加密记忆与知识库的 MCP 服务器**

以 Go 编写的 MCP 服务器，将 OKF markdown 知识包存入 PostgreSQL + pgvector，静态内容用 AES-256-GCM 逐值加密，通过 Streamable HTTP 向 agent 提供语义搜索、整文件读取、版本化写入与作用域令牌。检索路径不含 LLM 调用：查询即向量比较与排序，嵌入可指向本地 Ollama/TEI 或云端。需自备 PostgreSQL（pgvector ≥0.7.0），提供 CLI（keygen/import/export/doctor/token 等）、管理 REST API 与审计/查询日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AES-256-GCM 静态加密：概念文本、分块、版本、原始笔记乃至搜索查询均逐值封存
- 七类 MCP 工具（search/get/list/remember/put/deprecate/whoami）+ 管理 REST API
- OKF v0.3 双向导入导出，概念按标题分块并建链接图，支持版本化
- 令牌分 read/write/admin 作用域并可限定 bundle，含审计与查询日志

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端持久化检索项目知识
- 本地部署场景下为 agent 提供不出主机的嵌入与记忆服务
- 团队将 OKF markdown 文档目录导入为可语义搜索的知识库
- 需要对 agent 记忆做加密落盘与操作审计的部署

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **capsa** is an encrypted memory and knowledge base for AI agents. It stores OKF (Open Knowledge Format) markdown bu
> L18: - **MCP server at `/mcp`** — Streamable HTTP, stateless, bearer-token protected. Seven tools: search, get, list, re
> L14: - **Local or hosted embeddings, and no LLM in the retrieval path.** Point `CAPSA_EMBEDDINGS_BASE_URL` at a local Ol

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46]
```

2026-12-04 44 → 2026-12-06 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9cd5ab48a8b1` · [字段定义](../../DATASET.md)*
