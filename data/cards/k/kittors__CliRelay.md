# kittors/CliRelay

⭐ 1,087 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kittors/CliRelay) · 组织维护 · 中文 README

**自托管 AI 网关：为编码 CLI 汇聚一个多租户托管端点**

用 Go 编写、基于 PostgreSQL 15+ 和 Redis 7+ 的自托管网关，它将 AI CLI 订阅、OAuth 凭证、服务商 API 密钥和 OpenAI 兼容的上游统一在同一个管理的 API 层之后。客户端通过 OpenAI、Anthropic 或 Gemini 协议与单个端点通信；网关使用其自身的客户端密钥进行身份验证，采用轮询/填充优先/会话粘滞调度以及冷却和自动故障转移来路由至健康的上游，并在需要时翻译协议，记录每一次请求的令牌、延迟和成本。它专为团队运行而构建：具备租户、`resource.action` 权限、审计日志、消费配额以及一个位于 `/manage` 的 Web 控制面板，支持英语、简体中文和俄语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个端点支持 OpenAI/Anthropic/Gemini 协议，将多个服务商账户聚合在后面
- 带有配额、RPM/TPM 限制和自动故障转移的通道路由
- 包含健康评分、P50–P99 延迟、故障分析和可搜索请求日志的监控中心
- 具备角色、`resource.action` 权限和审计日志的多租户架构

## 适用场景

- 将 Claude Code、Codex 和 Gemini CLI 路由到团队已订阅的账户池中
- 使用每日/周期/终身配额为团队成员发放 API 密钥
- 审计每一次请求的令牌、延迟和成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A self-hosted gateway that puts your AI coding subscriptions and API keys behind one endpoint — with a multi-tenant
> L29: CliRelay turns AI CLI subscriptions, OAuth credentials, provider API keys and OpenAI-compatible upstreams into **on
> L33: PostgreSQL 15+ is the source of truth for runtime data. Redis 7+ holds caches, locks, rate limits, queues and other

## 星数曲线

```mermaid
xychart-beta
    title "kittors/CliRelay 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1064 --> 1089
    line [1067, 1066, 1068, 1071, 1072, 1075, 1076, 1077, 1078, 1079, 1081, 1082, 1084, 1085, 1084, 1085, 1086, 1087, 1087]
```

2026-11-27 1,067 → 2026-12-26 1,087（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `96bc9ed6a7ec` · [字段定义](../../DATASET.md)*
