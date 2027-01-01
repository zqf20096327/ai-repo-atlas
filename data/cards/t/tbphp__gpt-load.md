# tbphp/gpt-load

⭐ 7,273 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tbphp/gpt-load) · [官网](https://gpt-load.com) · 个人维护 · 中文 README

**自托管 AI 网关：为应用统一接入多渠道多凭据**

自托管的 AI 网关服务，应用侧只需一个 base URL 和 AccessKey，即可经由它访问多类上游：官方 API、云平台、模型服务、订阅账号与兼容中转，客户端保留 OpenAI、Anthropic、Gemini 原生协议接口。内置多凭据调度、权重配置、重试、冷却、黑名单与会话亲和等容错机制；提供嵌入式管理 UI、请求日志、用量与成本估算，后端支持 SQLite/MySQL/PostgreSQL，凭据本地加密存储。部署走 Docker Compose、平台二进制或 Windows 安装包。2.0 为重写版本，不能原地迁移 1.x 数据。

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

- 统一网关下保留 OpenAI/Anthropic/Gemini 原生客户端协议
- API key 与订阅账号共用一套凭据调度与健康处理
- 多凭据调度、重试、冷却、黑名单与会话亲和的故障隔离
- 内置管理 UI，支持 SQLite/MySQL/PostgreSQL 与凭据本地加密

## 适用场景

- 为多个上游账号和渠道建立统一接入入口
- 对 API key 和订阅账号做调度与故障容错
- 查看请求日志、用量统计和成本估算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted AI gateway for multi-channel, multi-credential setups**
> L23: Your application only needs one base URL and one AccessKey. Providers, accounts, credentials, models, and routing p
> L116: - **Official and cloud** — OpenAI, Anthropic, Gemini, xAI, Azure OpenAI, AWS Bedrock, Google Vertex AI

## 星数曲线

```mermaid
xychart-beta
    title "tbphp/gpt-load 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7246 --> 7279
    line [7249, 7248, 7249, 7252, 7250, 7253, 7260, 7262, 7266, 7267, 7272, 7274, 7275, 7274, 7277, 7275, 7274, 7277, 7276, 7273, 7274, 7273, 7273]
```

2026-12-03 7,249 → 2027-01-01 7,273（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `58d26aa46821` · [字段定义](../../DATASET.md)*
