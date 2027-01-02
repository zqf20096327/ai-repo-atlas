# doobidoo/mcp-memory-service

⭐ 2,253 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/doobidoo/mcp-memory-service) · [官网](https://mcpmemory.services) · 个人维护

**AI agent 管线的自托管持久记忆服务（REST+MCP+知识图谱）**

面向 AI agent 管线与 AI 客户端的自托管记忆后端：通过 REST API 与 MCP 两种接口存储、检索跨会话记忆，支持 SQLite/Cloudflare/Hybrid/Milvus 四种后端；嵌入模型经 ONNX 本地运行，语义检索结合 BM25 与向量搜索，提供类型边知识图谱、自主整理（聚类/压缩/遗忘）、矛盾检测与 Web 仪表盘。默认仅绑定 127.0.0.1；可选 LLM 功能需自行配置提供方。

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

- REST API 与 MCP 双通道，X-Agent-ID 头按 agent 身份做范围检索
- ONNX 本地嵌入 + SQLite 存储，语义检索结合 BM25
- 知识图谱带类型化因果边，支持自主整理与矛盾检测
- 可从 mem0 导出迁移，提供 JSON 导入/导出与定时备份

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端跨会话保留项目决策与上下文
- 给 LangGraph/CrewAI/AutoGen 多 agent 管线加共享记忆层
- 在本地基础设施内管理长期知识库并跨设备同步

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source memory backend for AI agents — **REST API, MCP, OAuth, CLI, dashboard**. One self-hosted service, every 
> L54: - **Framework-agnostic REST API** — no MCP client library needed; the live endpoint list is at `/api/docs`
> L117:  Agent pipelines (REST API — LangGraph, CrewAI, AutoGen, any HTTP client)

## 星数曲线

```mermaid
xychart-beta
    title "doobidoo/mcp-memory-service 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2172 --> 2260
    line [2179, 2181, 2186, 2187, 2190, 2193, 2202, 2204, 2206, 2207, 2209, 2214, 2216, 2215, 2216, 2219, 2223, 2231, 2235, 2238, 2239, 2249, 2253, 2253]
```

2026-12-03 2,179 → 2027-01-02 2,253（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `516f6a9ece76` · [字段定义](../../DATASET.md)*
