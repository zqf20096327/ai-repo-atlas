# nickna/Conduit

⭐ 15 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nickna/Conduit) · 个人维护

**面向应用团队的 LLM API 网关：统一 OpenAI 兼容接口、计费与路由**

以 .NET 实现的 LLM 网关，由 Gateway API、Admin API 与 Next.js 管理界面组成。客户端用虚拟密钥访问 OpenAI 兼容端点，通过模型别名路由到多个上游提供商与账号，支持负载分摊与自动故障转移；内置预付费余额、按请求计费与对账机制。支持聊天、嵌入、图像/视频生成、语音转文字与合成，提供 SSE 流式输出、服务端函数调用工具执行、Prometheus/Grafana 监控、IP 过滤与限流。需 PostgreSQL 与 Redis 支撑运行。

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

- OpenAI 兼容 REST API，标准 OpenAI SDK 无需修改即可接入
- 虚拟密钥管理：支出限额、预付费余额与按请求计费对账
- 模型别名到多提供商的路由、负载分摊与自动故障转移
- 内置 Prometheus 指标、Grafana 仪表盘与多层健康检查

## 适用场景

- 多个应用统一接入 LLM，集中管理密钥与预算
- 在多个 LLM 提供商之间做路由与故障转移，避免锁定
- 对团队的模型调用做成本核算与计费
- 为聊天、图像、语音等多模态调用提供统一入口

## 场景标签

 · 领域:LLM 基础设施/API 网关

## 证据(README 行号)

> L9: > An LLM gateway: one OpenAI-compatible API in front of many upstream providers, with central
> L33: - **OpenAI-compatible REST API** — a drop-in replacement for the OpenAI API; standard OpenAI SDKs
> L78: - **`Services/ConduitLLM.Gateway`** — the OpenAI-compatible REST API gateway (authentication,

## 星数曲线

```mermaid
xychart-beta
    title "nickna/Conduit 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `19df7a3b294f` · [字段定义](../../DATASET.md)*
