# dnotitia/akb

⭐ 170 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/dnotitia/akb) · 组织维护

**供 AI agent 读写组织知识的 MCP 知识库**

AKB 是一个 PostgreSQL 原生的知识库服务，通过 Model Context Protocol 向 AI agent 提供文档、表格、文件的读写接口，以 URI 图组织资源，支持混合检索（稠密向量 + BM25，RRF 融合）、版本历史、按 vault 的权限隔离（PG ACL）与 Redis 事件外发。提供 MCP 工具集（akb_put/akb_search 等）、REST API、Web UI，以及面向 Claude Code 与 Codex 的插件。以 BSL 1.1 许可发布，可自托管，另有公开演示站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP（HTTP 与 stdio 代理）供 agent 直接读写文档、表格、文件
- 混合检索：dense + BM25 经 RRF 融合，单次调用返回
- 基于 PostgreSQL ACL 的 vault 级权限隔离与版本修订历史
- 提供 Claude Code / Codex 的 agent 插件与 Claude Code 生命周期桥

## 适用场景

- 让编码 agent 把会话笔记、决策、经验写入团队知识库并在后续会话读取
- 为 Claude Code / Cursor 等 MCP 客户端提供带引用的文档问答
- 自托管一个供多 agent 多用户共用的权限化组织知识库

## 场景标签

`知识库管理` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: > **Organizational memory for AI agents.** PostgreSQL-native knowledge base served
> L8: > graph. Drop-in alternative to Confluence / Notion for Claude Code, Cursor,
> L93: tools (`akb_put`, `akb_search`, `akb_browse`, `akb_relations`, …) over a

## 星数曲线

```mermaid
xychart-beta
    title "dnotitia/akb 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-23", "2026-12-03", "2026-12-17"]
    y-axis "stars" 166 --> 171
    line [167, 168, 169, 170, 170]
```

2026-11-10 167 → 2026-12-17 170（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d12f649a4f3c` · [字段定义](../../DATASET.md)*
