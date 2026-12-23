# doobidoo/mcp-memory-service

⭐ 2,223 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/doobidoo/mcp-memory-service) · 个人维护

**为 AI agent 与 Claude 提供自托管持久记忆的后端服务**

单进程自托管记忆服务：agent 将决策与项目上下文存入共享记忆库，通过 REST API 或 MCP 协议读写，以类型化边（causes/fixes/contradicts）构建因果知识图谱，并支持自动聚类压缩与矛盾检测的定期整合。嵌入默认经 ONNX 本地运行，核心存储为 SQLite，可选 Cloudflare/Milvus/Hybrid 后端做多设备同步。提供 CLI、Web 仪表盘与 JSON 导入导出。面向构建 agent 流水线（LangGraph/CrewAI/AutoGen）与使用 Claude 等客户端的开发者。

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

- REST API 与 MCP 双通道，X-Agent-ID 按智能体身份隔离检索
- 因果知识图谱与自动整合（聚类、压缩、矛盾标记）
- ONNX 本地嵌入，核心操作不出本地基础设施
- JSON 导入导出含 mem0 迁移工具

## 适用场景

- 让多智能体流水线跨会话共享项目决策上下文
- Claude Code/Desktop 跨会话记住架构与代码约定
- 自托管环境下为团队部署共享记忆服务

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source memory backend for AI agents — **REST API, MCP, OAuth, CLI, dashboard**. One self-hosted service, every 
> L54: - **Framework-agnostic REST API** — no MCP client library needed; the live endpoint list is at `/api/docs`
> L117:  Agent pipelines (REST API — LangGraph, CrewAI, AutoGen, any HTTP client)

## 星数曲线

```mermaid
xychart-beta
    title "doobidoo/mcp-memory-service 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2132 --> 2231
    line [2140, 2151, 2155, 2157, 2161, 2166, 2168, 2174, 2179, 2181, 2186, 2187, 2190, 2193, 2202, 2204, 2206, 2207, 2209, 2214, 2216, 2215, 2216, 2219, 2223]
```

2026-11-24 2,140 → 2026-12-23 2,223（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4de7e69a8821` · [字段定义](../../DATASET.md)*
