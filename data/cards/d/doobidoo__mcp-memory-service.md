# doobidoo/mcp-memory-service

⭐ 2,216 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/doobidoo/mcp-memory-service) · 个人维护

**为 AI agent 与 Claude 提供自托管持久记忆的服务**

自托管的 agent 记忆后端：通过 REST API 与 MCP 两种传输方式，让 agent 存储决策、检索上下文并共享带类型边的因果知识图。核心机制包括 X-Agent-ID 按身份隔离检索、基于 ONNX 的本地嵌入、自主整合（聚类/压缩/遗忘）与矛盾检测。支持 SQLite、Cloudflare、Hybrid、Milvus 四种后端，提供 Web 仪表盘、备份与 mem0 导入迁移。Apache 2.0 许可，经 PyPI、uv 或源码安装。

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

- REST API 与 MCP 双传输，配 OAuth 2.0 与 SSE 事件
- 因果知识图与实体抽取（@mentions/#tags/URL/文件路径）
- 自主整合：聚类、压缩、关联发现与受控遗忘
- 本地 ONNX 嵌入，数据不出自建基础设施

## 适用场景

- 让 LangGraph/CrewAI/AutoGen 流水线中的多个 agent 共享记忆
- 为 Claude Desktop/Code 提供跨会话的持久记忆
- 自托管场景下替代云端记忆服务以避免 API 成本
- 用知识图维护项目决策与因果链知识

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: Open-source memory backend for AI agents — **REST API, MCP, OAuth, CLI, dashboard**. One self-hosted service, every 
> L9: **Works with LangGraph · CrewAI · AutoGen · any HTTP client · Claude Desktop · OpenCode**
> L45: - **Framework-agnostic REST API** — no MCP client library needed; the live endpoint list is at `/api/docs`

## 星数曲线

```mermaid
xychart-beta
    title "doobidoo/mcp-memory-service 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2130 --> 2223
    line [2137, 2138, 2140, 2151, 2155, 2157, 2161, 2166, 2168, 2174, 2179, 2181, 2186, 2187, 2190, 2193, 2202, 2204, 2206, 2207, 2209, 2214, 2216, 2215, 2216]
```

2026-11-21 2,137 → 2026-12-20 2,216（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ab7269c084f2` · [字段定义](../../DATASET.md)*
