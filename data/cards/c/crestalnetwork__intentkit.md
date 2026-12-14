# crestalnetwork/intentkit

⭐ 6,510 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/crestalnetwork/intentkit) · [官网](https://intentcat.com/docs) · 组织维护

**自托管的 AI agent 集群服务：管理协作的多 agent 团队**

开源自托管的多 agent 运行平台：agent 可对话、调用工具、协作并执行定时任务。Go 服务器负责 HTTP、agent 执行、维护及 Telegram/WeChat/Slack/Lark 通道接入；PostgreSQL 存应用状态，Redis 协调副本，S3 兼容存储保存文件。通过 Docker Compose 本地或单服务器部署，Caddy 提供 Basic Auth 与 HTTPS，支持团队模式与向 Logfire/OTLP 导出日志、追踪、token 用量与成本指标。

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

- 多 agent 协作、工具调用与定时任务调度
- 内置 Telegram/WeChat/Slack/Lark 消息通道
- PostgreSQL+Redis+S3 兼容存储的部署架构
- OTLP/Logfire 可观测性，含 token 用量与成本追踪

## 适用场景

- 自托管一个协作 AI agent 团队并通过聊天平台交互
- 让 agent 执行定时任务与工具调用
- 团队共享部署并接入日志追踪与成本监控

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: IntentKit runs AI agents that chat, call tools, collaborate and perform scheduled work. The Go server handles HTTP, 
> L7: From the repository root, run `cp .env.example .env`. Set a model provider key in `.env`, for example `OPENROUTER_AP

## 星数曲线

```mermaid
xychart-beta
    title "crestalnetwork/intentkit 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 6507 --> 6521
    line [6519, 6520, 6519, 6518, 6514, 6515, 6514, 6513, 6512, 6511, 6510, 6509, 6508, 6509, 6510]
```

2026-11-15 6,519 → 2026-12-14 6,510（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `5ec9c220a2a1` · [字段定义](../../DATASET.md)*
