# tbphp/gpt-load

⭐ 7,277 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tbphp/gpt-load) · [官网](https://gpt-load.com) · 个人维护

**自托管 AI 网关：统一管理多渠道多凭据的 LLM 接入**

以 Go 编写的自托管 AI 网关，将官方 API、云平台、模型服务与订阅账号统一到单一入口。应用只需一个 base URL 与 AccessKey，上游渠道、凭据、模型与路由策略在管理 UI 配置。内置多凭据调度、权重配置、重试、冷却、黑名单与会话亲和；嵌入 UI 提供健康、日志、用量与成本估算。默认经 Docker Compose 部署，后端 SQLite/MySQL/PostgreSQL，本地加密凭据。2.0 为完全重写，不能原地迁移 1.x 数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入 OpenAI/Anthropic/Gemini 原生协议客户端，管理官方 API、云平台与订阅渠道
- API key 与订阅账号共享凭据管理、调度与健康处理
- 多凭据调度：权重、重试、冷却、黑名单、会话亲和
- 嵌入管理 UI，支持 SQLite/MySQL/PostgreSQL 与本地凭据加密

## 适用场景

- 为应用提供统一入口，聚合多个 LLM 上游渠道与凭据
- 多凭据轮换调度并隔离故障渠道
- 查看请求日志、用量统计与成本估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted AI gateway for multi-channel, multi-credential setups**
> L23: Your application only needs one base URL and one AccessKey. Providers, accounts, credentials, models, and routing p
> L27: - **One gateway, native protocols** — Manage official APIs, cloud platforms, model services, and compatible relays 

## 星数曲线

```mermaid
xychart-beta
    title "tbphp/gpt-load 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7244 --> 7280
    line [7248, 7252, 7253, 7250, 7247, 7249, 7248, 7249, 7252, 7250, 7253, 7260, 7262, 7266, 7267, 7272, 7274, 7275, 7274, 7277, 7275, 7274]
```

2026-11-25 7,248 → 2026-12-24 7,274（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `7daebc1bb995` · [字段定义](../../DATASET.md)*
