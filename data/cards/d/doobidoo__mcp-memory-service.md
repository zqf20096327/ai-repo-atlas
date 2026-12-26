# doobidoo/mcp-memory-service

⭐ 2,238 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/doobidoo/mcp-memory-service) · [官网](https://mcpmemory.services) · 个人维护

**AI agent 管线的自托管持久记忆服务（REST/MCP/知识图谱）**

自托管的 AI agent 记忆后端：agent 将决策、项目上下文存入本地 SQLite/ONNX 嵌入存储，通过 MCP 协议供 Claude Desktop/Claude Code 等 AI 客户端调用，或经 REST API 供 LangGraph、CrewAI、AutoGen 等任意 HTTP 客户端接入。提供带类型因果边的知识图谱、X-Agent-ID 按身份隔离检索、SSE 实时事件、自主整合（聚类压缩与遗忘）与矛盾检测，以及带八选项卡的 Web 管理面板。Apache 2.0 许可，可经 Cloudflare 或另一实例做多设备同步。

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

- 框架无关的 REST API 与 MCP 双通道，5ms 检索先前决策
- 带类型因果边（causes/fixes/contradicts）的知识图谱与实体抽取
- 嵌入经 ONNX 本地运行，记忆不出自建基础设施
- 自主整合：聚类压缩、关联发现、可控遗忘与矛盾检测

## 适用场景

- 为 agent 流水线（LangGraph/CrewAI/AutoGen）提供跨会话、跨 agent 的共享记忆
- 让 Claude Desktop/Claude Code 等客户端跨会话记住项目上下文
- 自托管替代 Redis+Pinecone 拼装的云端记忆方案
- 通过 Remote MCP + OAuth 在浏览器端为 claude.ai/ChatGPT 提供持久记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source memory backend for AI agents — **REST API, MCP, OAuth, CLI, dashboard**. One self-hosted service, every 
> L54: - **Framework-agnostic REST API** — no MCP client library needed; the live endpoint list is at `/api/docs`
> L183: - **Agent frameworks (REST):** LangGraph · CrewAI · AutoGen · OpenClaw/Nanobot · any HTTP client

## 星数曲线

```mermaid
xychart-beta
    title "doobidoo/mcp-memory-service 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2149 --> 2246
    line [2157, 2161, 2166, 2168, 2174, 2179, 2181, 2186, 2187, 2190, 2193, 2202, 2204, 2206, 2207, 2209, 2214, 2216, 2215, 2216, 2219, 2223, 2231, 2235, 2238]
```

2026-11-27 2,157 → 2026-12-26 2,238（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `23ac6cb4ffb4` · [字段定义](../../DATASET.md)*
