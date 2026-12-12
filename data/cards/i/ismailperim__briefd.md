# ismailperim/briefd

⭐ 31 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ismailperim/briefd) · 个人维护

**自托管上下文编译器：为编码 agent 提供预算内的团队知识包**

自托管的知识编译服务：团队知识以 Markdown 存于 git 仓库，briefd 索引后经 MCP 或 REST 按需返回带 token 预算的去重上下文包。检索用 SQLite FTS5（BM25）与纯 Go 嵌入模型（默认 multilingual-e5-small，支持 100+ 语言）混合融合，无需外部向量库；agent 通过 propose_update 以分支/PR 提案修改知识，人工合并后才生效。单二进制 + SQLite，支持 docker compose 部署与 stdio 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- compile_bundle 返回不超过 max_tokens 预算的去重上下文包
- 混合检索：SQLite FTS5 (BM25) + 纯 Go 嵌入，无 Postgres/向量库/CGO
- agent 提案经 git 分支/PR 人工合并后才写入知识源
- 7 个 MCP 工具 + REST API，支持 Jira/Confluence 可选集成

## 适用场景

- 为团队多个项目维护统一的术语、业务规则与架构决策知识库
- 让编码 agent 按任务动态拉取预算内的上下文，降低每轮 token 消耗
- 知识修改经 PR 评审后生效，保持文档与代码同步

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L6:  A self-hosted context compiler for AI coding teams: git-backed knowledge, served to coding agents
> L92: Then open the dashboard, or point an agent at it: `claude mcp add --transport http briefd http://127.0.0.1:7788/mcp
> L79: - **Hybrid retrieval, no external services.** SQLite FTS5 (BM25) + multilingual embeddings

## 星数曲线

```mermaid
xychart-beta
    title "ismailperim/briefd 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-13 31 → 2026-12-12 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ced512260407` · [字段定义](../../DATASET.md)*
