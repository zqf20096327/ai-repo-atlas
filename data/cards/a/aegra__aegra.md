# aegra/aegra

⭐ 1,383 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/aegra/aegra) · [官网](https://aegra.dev) · 组织维护

**LangSmith Deployments 的自托管开源替代：自建 Agent 后端**

基于 FastAPI 与 PostgreSQL 的自托管 AI Agent 后端，可作为 LangSmith Deployments（LangGraph Platform）的直接替代，兼容 LangGraph SDK 与 API，无需修改既有 LangGraph 代码。功能覆盖 Redis 任务队列的 Worker 架构（每实例 30 并发、租约恢复、水平扩展）、定时任务、Webhook、人机协同审批、SSE 流式（含 Agent Protocol v2）、Postgres 检查点持久化、JWT/OAuth/Firebase 认证、OpenTelemetry 追踪及 pgvector 语义存储。通过 PyPI 的 aegra-cli 或源码加 docker compose 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 LangGraph SDK 与 API，既有代码无需修改
- Worker 架构：Redis 队列、租约式崩溃恢复、多实例水平扩展
- MCP 支持：可将部署的 Agent 作为工具供 MCP 客户端使用
- OpenTelemetry 追踪与 pgvector 语义存储

## 适用场景

- 在自己的基础设施上部署 LangGraph Agent，避免供应商锁定
- 为 Agent 应用提供带认证、定时任务与 Webhook 的后端服务
- 从 LangSmith Deployments 迁移到自托管方案
- 让 Claude Desktop、Cursor 等 MCP 客户端调用已部署的 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted LangSmith Deployments alternative. Your infrastructure, your rules.
> L18: Aegra is a drop-in replacement for LangSmith Deployments. Use the same LangGraph SDK, same APIs, but run it on your

## 星数曲线

```mermaid
xychart-beta
    title "aegra/aegra 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1334 --> 1387
    line [1338, 1341, 1343, 1346, 1350, 1353, 1354, 1355, 1357, 1361, 1363, 1364, 1366, 1367, 1368, 1372, 1373, 1374, 1376, 1377, 1378, 1379, 1381, 1382, 1383]
```

2026-11-29 1,338 → 2026-12-28 1,383（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `94c25d629581` · [字段定义](../../DATASET.md)*
