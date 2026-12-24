# aegra/aegra

⭐ 1,378 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/aegra/aegra) · [官网](https://aegra.dev) · 组织维护

**LangGraph agent 的自托管后端：兼容 LangSmith Deployments API**

基于 FastAPI 与 PostgreSQL 的自托管 agent 部署后端，声称是 LangSmith Deployments 的 drop-in 替代：沿用 LangGraph SDK 与 API，代码无需修改即可接入。提供 Redis 任务队列的 worker 架构（每实例 30 并发、租约崩溃恢复、多实例横向扩展）、定时任务、Webhooks、SSE 流式输出、JWT/OAuth/Firebase 认证、pgvector 语义存储与 OpenTelemetry 追踪。要求 Python 3.12+ 与 Docker/Podman，Apache 2.0 许可。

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

- 兼容 LangGraph SDK 与 Agent Protocol，现有代码无需改动接入
- Redis worker 架构：租约崩溃恢复与多实例横向扩展
- MCP 支持：可将部署的 agent 作为工具供 MCP 客户端调用
- pgvector 语义存储与 OpenTelemetry 多后端追踪

## 适用场景

- 在自己的服务器上部署 LangGraph agent 并管理运行
- 替代托管平台以掌控 agent 数据驻留与数据库
- 为 agent 应用添加定时任务、Webhook 与人工审批环节

## 场景标签

 · 领域:AI 基础设施/agent 运行平台

## 证据(README 行号)

> L18: Aegra is a drop-in replacement for LangSmith Deployments. Use the same LangGraph SDK, same APIs, but run it on your
> L80: - **Worker architecture** - Redis job queue with 30 concurrent runs per instance, lease-based crash recovery, and h
> L127: - LangGraph - State management & graph execution

## 星数曲线

```mermaid
xychart-beta
    title "aegra/aegra 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1329 --> 1382
    line [1333, 1335, 1336, 1337, 1338, 1341, 1343, 1346, 1350, 1353, 1354, 1355, 1357, 1361, 1363, 1364, 1366, 1367, 1368, 1372, 1373, 1374, 1376, 1377, 1378]
```

2026-11-25 1,333 → 2026-12-24 1,378（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `37126bd04cf0` · [字段定义](../../DATASET.md)*
