# kittors/CliRelay

⭐ 1,086 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kittors/CliRelay) · [官网](https://kittors.github.io/CliRelay/) · 个人维护 · 中文 README

**自托管 AI 网关：为编码 CLI 提供统一多租户端点与用量管控**

用 Go 编写的自托管网关，把 AI CLI 订阅账号、OAuth 凭据、API key 与 OpenAI 兼容上游聚合成一个受管理的 API 层，客户端以 OpenAI、Anthropic 或 Gemini 协议访问单端点。内置 Web 控制面板与请求日志，支持多租户隔离、角色权限、审计日志、按 5 小时/日/周/月的消费与 token 限额、故障转移路由与隐私脱敏。运行依赖 PostgreSQL 15+（运行时数据）与 Redis 7+（缓存、限流、队列），面向团队运营场景，支持多节点共享同一数据库。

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

- 单端点兼容 OpenAI/Anthropic/Gemini 协议，聚合多种上游账号与 API key
- 多租户与角色权限、审计日志，面向团队运营
- 请求日志与监控中心：延迟分布、成本、缓存命中率、配额窗口用量
- 消费限额（5 小时/日/周/月/总量）、失败转移与渠道冷却调度

## 适用场景

- 把团队已付费的 Claude Code、Codex、Gemini CLI 订阅集中到一个自托管端点
- 给团队成员分发 API key 并限制各自的消费与用量
- 查看每个请求的通道、token、延迟与成本日志
- 某账号配额耗尽时自动切换到其他上游账号

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L32: CliRelay turns AI CLI subscriptions, OAuth credentials, provider API keys and OpenAI-compatible upstreams into **on
> L34: It is built to be **run by a team**. Tenants keep their accounts, keys and data apart; users get roles with fine-gr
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5333daac091a` · [字段定义](../../DATASET.md)*
