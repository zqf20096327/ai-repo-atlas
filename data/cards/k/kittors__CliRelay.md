# kittors/CliRelay

⭐ 1,086 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kittors/CliRelay) · [官网](https://kittors.github.io/CliRelay/) · 组织维护 · 中文 README

**自托管 AI 网关：给团队统一代理编码 CLI 的账号与密钥**

以 Go 编写、PostgreSQL 15+ 与 Redis 7+ 为运行依赖的自托管网关，将 AI CLI 订阅、OAuth 凭据与 API 密钥汇成一个端点；客户端以 OpenAI、Anthropic 或 Gemini 协议访问，网关用自有 client key 鉴权、按权重/负载/顺序/配额续期等策略选择上游账号，支持冷却、故障转移与首 token 超时。面向团队运行：多租户隔离、细粒度角色、审计日志、请求日志、配额计费、隐私掩码与 Web 控制台（多语言）。为 CLIProxyAPI 的扩展 fork。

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

- 一个端点代理 Claude、Codex、Gemini CLI 及任意 OpenAI 兼容上游
- 多租户与角色权限、审计日志、门户用户自助密钥管理
- 请求日志、P50–P99 延迟、健康评分、Prometheus /metrics 抓取
- 按 5 小时/日/周/月的费用与令牌限额，支持微信/支付宝充值

## 适用场景

- 团队把已订阅的 Claude Code/Codex/Gemini CLI 账号共享给成员使用
- 为多个上游账号配置配额、故障转移与告警
- 审计与查看每次请求的令牌、延迟与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A self-hosted gateway that puts your AI coding subscriptions and API keys behind one endpoint, with a multi-tenant 
> L32: CliRelay turns AI CLI subscriptions, OAuth credentials, provider API keys and OpenAI-compatible upstreams into **on
> L36: PostgreSQL 15+ is the source of truth for runtime data. Redis 7+ holds caches, locks, rate limits, queues and other

## 星数曲线

```mermaid
xychart-beta
    title "kittors/CliRelay 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1067 --> 1088
    line [1068, 1071, 1072, 1075, 1076, 1077, 1078, 1079, 1081, 1082, 1084, 1085, 1084, 1085, 1086, 1087, 1085, 1086]
```

2026-12-01 1,068 → 2026-12-30 1,086（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `79d31c189da1` · [字段定义](../../DATASET.md)*
