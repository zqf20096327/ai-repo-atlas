# aegra/aegra

⭐ 1,357 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/aegra/aegra) · [官网](https://aegra.dev) · 组织维护

**自托管 AI Agent 后端，替代 LangSmith Deployments**

基于 FastAPI 与 PostgreSQL 的自托管 Agent 部署后端，兼容 LangGraph SDK 与 Agent Protocol，无需修改现有 LangGraph 代码即可运行。提供 Redis 任务队列的 Worker 架构、定时任务、Webhook、SSE 流式输出、人机协作审批门、pgvector 语义存储与 OpenTelemetry 追踪扇出。支持 JWT/OAuth/Firebase 认证，提供 CLI 初始化项目，可经 Docker、PaaS 或 Kubernetes 部署。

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

- 使用相同 LangGraph SDK 与 API 的自托管部署后端
- Redis 任务队列、租约式崩溃恢复与多实例水平扩展
- 定时任务、Webhook、审批门与 SSE 流式重连
- pgvector 语义存储与 OTLP 追踪扇出

## 适用场景

- 在自己的服务器上运行 LangGraph Agent 而不依赖托管云
- 给 Agent 应用配置自定义 JWT/OAuth 认证
- 为 Agent 运行设置定时触发与完成回调
- 将追踪数据发送到 Langfuse、Phoenix 等 OTLP 后端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted LangSmith Deployments alternative. Your infrastructure, your rules.
> L18: Aegra is a drop-in replacement for LangSmith Deployments. Use the same LangGraph SDK, same APIs, but run it on your
> L84: - **Persistent state** - PostgreSQL checkpoints via LangGraph

## 星数曲线

```mermaid
xychart-beta
    title "aegra/aegra 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1306 --> 1359
    line [1310, 1315, 1316, 1319, 1321, 1323, 1324, 1326, 1327, 1326, 1327, 1329, 1330, 1332, 1333, 1335, 1336, 1337, 1338, 1341, 1343, 1346, 1350, 1353, 1354, 1355, 1355]
```

2026-11-08 1,310 → 2026-12-08 1,355（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `31714b65c448` · [字段定义](../../DATASET.md)*
