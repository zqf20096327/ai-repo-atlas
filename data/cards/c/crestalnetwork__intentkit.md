# crestalnetwork/intentkit

⭐ 6,505 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/crestalnetwork/intentkit) · [官网](https://intentcat.com/docs) · 组织维护

**自托管 AI agent 集群服务器：管理协作型 agent 团队**

以 Go 服务器为核心的自托管 agent 集群：运行可聊天、调用工具、互相协作并执行定时任务的 AI agent，负责 HTTP、agent 执行、维护及 Telegram/WeChat/Slack/Lark 渠道连接。状态存于 PostgreSQL，Redis 协调多副本，S3 兼容存储保存文件。支持 Docker Compose 本地与单服务器部署（Caddy 提供 TLS 与 Basic Auth）、团队模式部署，并可通过 Logfire 或标准 OTLP 导出日志、追踪与运行时指标（含 token 用量与成本估算）。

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

- Go 服务器统一处理 HTTP、agent 执行与 Telegram/WeChat/Slack/Lark 连接
- PostgreSQL + Redis + S3 兼容存储的部署架构，支持多副本
- 单服务器 Docker Compose 部署，Caddy 提供 TLS 与 Basic Auth
- OTLP/Logfire 可观测性：追踪含模型、token 用量与成本估算

## 适用场景

- 自托管运行一支协作型 AI agent 团队
- 通过 Telegram/Slack 等聊天渠道接入 agent
- 团队共享数据库与 Redis 部署多用户 agent 服务

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: IntentKit runs AI agents that chat, call tools, collaborate and perform scheduled work. The Go server handles HTTP, 
> L42: Run `intentkit -mode team` with your authentication settings and a shared database and Redis instance. The UI in th

## 星数曲线

```mermaid
xychart-beta
    title "crestalnetwork/intentkit 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6504 --> 6513
    line [6512, 6511, 6510, 6509, 6508, 6509, 6510, 6509, 6510, 6509, 6510, 6509, 6508, 6509, 6510, 6508, 6506, 6505, 6505]
```

2026-12-04 6,512 → 2027-01-02 6,505（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `1b13f0f40e17` · [字段定义](../../DATASET.md)*
