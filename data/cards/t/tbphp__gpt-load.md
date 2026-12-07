# tbphp/gpt-load

⭐ 7,252 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tbphp/gpt-load) · [官网](https://gpt-load.com) · 个人维护

**自托管 AI 网关：多渠道多凭据统一接入与调度**

以 Go 编写的自托管 AI 网关，将官方 API、云平台、模型服务与订阅账号（OAuth）统一到单一入口。应用侧只需一个 base URL 与 AccessKey，客户端保留 OpenAI/Anthropic/Gemini 原生协议；网关侧提供多凭据调度、权重、重试、冷却、黑名单与会话亲和，配合内嵌管理 UI 查看健康、日志、用量与成本估算。数据存储支持 SQLite/MySQL/PostgreSQL，凭据本地加密；通过 Docker Compose、二进制或 Windows 安装包部署。2.0 为完全重写，不能在原位迁移 1.x 数据。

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

- 多凭据调度与故障隔离：权重、重试、冷却、黑名单、会话亲和
- API key 与订阅账号（Codex/Claude/Antigravity/Grok OAuth）共用一套凭据管理
- 客户端保留 OpenAI、Anthropic、Gemini 原生协议接口
- 内嵌管理 UI，支持 SQLite/MySQL/PostgreSQL 与本地凭据加密

## 适用场景

- 为团队把多个上游账号聚合成一个统一入口
- 在多凭据间做调度与容错，降低单点失效影响
- 集中查看请求日志、用量与成本估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted AI gateway for multi-channel, multi-credential setups**
> L27: - **One gateway, native protocols** — Manage official APIs, cloud platforms, model services, and compatible relays 
> L29: - **Scheduling and failure isolation built in** — Multi-credential scheduling, configurable weights, retries, coold

## 星数曲线

```mermaid
xychart-beta
    title "tbphp/gpt-load 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7160 --> 7261
    line [7168, 7200, 7207, 7209, 7214, 7215, 7218, 7219, 7224, 7228, 7232, 7241, 7243, 7245, 7248, 7252, 7253, 7250, 7247, 7249, 7248, 7249, 7252, 7252]
```

2026-11-07 7,168 → 2026-12-07 7,252（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8acc1ede1018` · [字段定义](../../DATASET.md)*
