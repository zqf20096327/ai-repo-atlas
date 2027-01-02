# doobidoo/mcp-memory-service

⭐ 2,257 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/doobidoo/mcp-memory-service) · [官网](https://mcpmemory.services) · 个人维护

**为 AI agent 流水线与 Claude 提供自托管持久记忆服务**

自托管的 AI agent 记忆后端，通过 REST API、MCP、CLI、OAuth 与 Web dashboard 提供服务。agent 可跨会话存取决策与上下文，支持带类型边的因果知识图、X-Agent-ID 按身份隔离检索、SSE 实时事件与自主整理（聚类、压缩、遗忘）。嵌入经 ONNX 本地运行，存储后端可选 SQLite、Cloudflare、Hybrid 或 Milvus。以 PyPI 包和 Docker 镜像分发，Apache 2.0 许可。可选 LLM 功能需自行配置 provider。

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

- REST API + MCP 多通道接入，LangGraph/CrewAI/AutoGen 等框架可直接经 HTTP 调用
- 带类型边（causes/fixes/contradicts）的因果知识图与 3D 可视化
- 嵌入经 ONNX 本地运行，支持 SQLite/Cloudflare/Hybrid/Milvus 存储后端
- 自主整理：聚类、压缩、关联发现与受控遗忘

## 适用场景

- 让 Claude Code 或 Codex 跨会话记住项目决策与代码模式
- 多个 agent 之间共享带因果关系的知识图谱
- 自托管部署，避免云端记忆服务的锁定与 API 费用
- 在手机上通过 iOS 应用读取自家服务器上的记忆

## 场景标签

`Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source memory backend for AI agents — **REST API, MCP, OAuth, CLI, dashboard**. One self-hosted service, every 
> L54: - **Framework-agnostic REST API** — no MCP client library needed; the live endpoint list is at `/api/docs`
> L12: **REST API** · LangGraph · CrewAI · AutoGen · OpenClaw · Nanobot · any HTTP client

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2d260e1db6bc` · [字段定义](../../DATASET.md)*
