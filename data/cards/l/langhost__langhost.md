# langhost/langhost

⭐ 79 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/langhost/langhost) · [官网](https://github.com/langhost/langhost) · 个人维护

**自托管开源 LangGraph Agent 服务器：复用官方 SDK 与 Studio**

langhost 是一个独立维护的开源项目，用 MIT 许可的 Postgres + Redis 持久化运行时（langgraph-runtime-pg）替换官方 Agent Server 的持久化层，同时保留官方 Agent Server API 表面。已有 LangGraph 项目保留 langgraph.json 与图代码，安装 langhost 并指向自备的 Postgres 与 Redis 即可启动服务，无需许可证密钥。支持 MCP、A2A、Generative UI、webhooks 等协议接口，提供 assistants、threads、runs、store、crons、SSE 流式端点，支持多副本水平扩展与 Postgres 检查点。要求 Python 3.11+ 与 uv，Postgres/Redis 可用 Docker Compose 本地启动。项目声明与 LangChain 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保留官方 Agent Server API 与 langgraph.json 配置，零代码改动接入
- MIT 许可的 clean-room Postgres + Redis 持久化运行时，自托管无需许可证密钥
- 兼容 LangSmith Studio、langgraph-sdk、Agent Protocol、Agent Chat UI
- 多副本 claim/reclaim 水平扩展与 langgraph-checkpoint-postgres 第一方检查点

## 适用场景

- 在自有 Postgres 与 Redis 上自托管 LangGraph Agent 服务器
- 生产环境部署时替代内存持久化的本地开发服务器
- 为现有 LangGraph 项目加上持久化与多副本扩展能力

## 场景标签

 · 领域:LLM 基础设施/Agent 服务

## 证据(README 行号)

> L37: **langhost** is the open way to run a production-grade LangGraph Agent Server on **your** Postgres and Redis — no c
> L39: It keeps the stock Agent Server API and replaces its persistence runtime. Existing LangGraph projects (with a norma
> L71: - **`langgraph-runtime-pg`** — the **backbone**: clean-room Postgres + Redis runtime (`LANGGRAPH_RUNTIME_EDITION=pg

## 星数曲线

```mermaid
xychart-beta
    title "langhost/langhost 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 64 --> 80
    line [65, 71, 74, 75, 74, 76, 77, 78, 77, 79, 79]
```

2026-11-07 65 → 2026-12-07 79（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `176da8ddf014` · [字段定义](../../DATASET.md)*
