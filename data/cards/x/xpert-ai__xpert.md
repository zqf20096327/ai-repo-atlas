# xpert-ai/xpert

⭐ 466 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/xpert-ai/xpert) · [官网](https://xpertai.cn/en/) · 组织维护 · 中文 README

**构建与治理多 Agent 团队的开源平台，附桌面端 Bosi**

Xpert 是插件化的 NestJS 平台，用于构建、运行和治理 AI Agent 团队：Agent 定义编译为 LangGraph 状态图，支持多 Agent 协作、工作流编排、RAG/GraphRAG 知识检索、审批与审计等治理机制。桌面应用 Xpert Bosi 作为入口，可连接托管或自托管平台并执行本地 Shell 命令。平台以 Docker Compose 自托管，最低要求 2 核 CPU、4 GiB 内存；社区版采用 AGPL-3.0，另提供商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 编译为 LangGraph 状态图，支持分支、并行、迭代与检查点中断恢复
- 插件系统覆盖模型、工具/MCP、中间件、Skills、数据/RAG 与存储扩展点
- PostgreSQL + pgvector、Redis 持久化，内置审批、审计与用量追踪
- ChatKit/SDK 支持在 React、Vue、Angular 等前端嵌入聊天组件

## 适用场景

- 搭建企业级多 Agent 团队并通过审批与审计进行治理
- 通过语义模型和受管工具对业务数据做 Agentic BI 查询
- 将 Agent 聊天与工具界面嵌入自有前端产品
- 自托管一套可扩展的 Agent 运行平台

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Xpert is the open-source platform for building and governing AI teams.
> L45: Build and publish the AI teams used in Bosi, Xpert Web, or your own product. Xpert provides the runtime, permission
> L102: - **AI Agents & workflows:** Agent definitions compile into LangGraph state graphs. The model–tool loop combines c

## 星数曲线

```mermaid
xychart-beta
    title "xpert-ai/xpert 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 464 --> 470
    line [469, 468, 467, 466, 465, 466, 466]
```

2026-12-03 469 → 2027-01-01 466（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `041db642ee76` · [字段定义](../../DATASET.md)*
