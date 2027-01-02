# kittors/CliRelay

⭐ 1,089 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kittors/CliRelay) · [官网](https://kittors.github.io/CliRelay/) · 组织维护 · 中文 README

**自托管 AI 网关：统一管理编程 CLI 的账号、密钥与用量**

以 Go 编写、PostgreSQL 15+ 为运行时数据源、Redis 7+ 存放缓存与限流状态的自托管网关，是 CLIProxyAPI 的扩展分支。它把 AI CLI 订阅账号、OAuth 凭据、API key 与 OpenAI 兼容上游汇成一个受管理的 API 层：客户端用 OpenAI、Anthropic 或 Gemini 协议访问单端点，网关用自有客户端 key 鉴权、按权重/负载/配额轮换选健康上游、必要时翻译协议，并记录请求日志、成本与延迟。面向团队运行，提供多租户隔离、角色权限、审计日志、门户用户自助页、消费配额与计费模板。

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

- 单端点支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 协议及图像/视频生成
- 多租户与细粒度角色权限，安全敏感操作入审计日志
- 按 5 小时/日/周/月的成本、请求数、令牌配额与计费折扣模板
- 监控中心含健康评分、实时流量、P50–P99 延迟与请求日志，支持 Prometheus /metrics

## 适用场景

- 团队把已付费的 Claude Code、Codex、Gemini CLI 订阅账号汇成一个端点共用
- 为多个用户分发 API key 并设置消费与速率上限
- 账号配额耗尽时自动故障转移到其他上游
- 通过网页控制台查看每个请求的令牌、延迟与成本明细

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A self-hosted gateway that puts your AI coding subscriptions and API keys behind one endpoint, with a multi-tenant 
> L30: > **A heavily extended fork of CLIProxyAPI**, rebuilt around a production management layer, a web control panel and
> L32: CliRelay turns AI CLI subscriptions, OAuth credentials, provider API keys and OpenAI-compatible upstreams into **on

## 星数曲线

```mermaid
xychart-beta
    title "kittors/CliRelay 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1071 --> 1090
    line [1072, 1075, 1076, 1077, 1078, 1079, 1081, 1082, 1084, 1085, 1084, 1085, 1086, 1087, 1085, 1086, 1088, 1089, 1089]
```

2026-12-04 1,072 → 2027-01-02 1,089（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c6a98e4c1bad` · [字段定义](../../DATASET.md)*
