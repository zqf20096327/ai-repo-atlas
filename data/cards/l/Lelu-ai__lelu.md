# Lelu-ai/lelu

⭐ 102 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**给 AI agent 提供操作授权引擎：动作检查、人工审核、审计**

Lelu 是一个部署在 AI agent 与外部动作之间的开源授权引擎：agent 执行退款、发邮件、删记录等动作前先查询引擎，返回 allow/deny/human_review/compute 四种决策；决策写入带签名的哈希链审计日志，可通过 verify/replay/evidence 命令验证并导出到 SIEM。引擎为 Go 编写，状态存于 SQLite，单进程运行，支持 YAML 角色、OPA/Rego、CEL 条件；提供 TypeScript/Python/Go SDK、MCP server 与编码 agent 预设，人工审核对接 Slack/Teams/PagerDuty。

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

- 四类决策：allow/deny/human_review/compute，每条决策入签名的哈希链审计日志
- 分层管道：注入筛查、置信度门控、策略（YAML/Rego/CEL）、风险模型、会话污染追踪
- MCP 代理模式可将审核强制置于被代理 server 之前
- 提供 TypeScript/Python/Go SDK、MCP server、Next.js 仪表盘与自托管

## 适用场景

- 为 agent 的退款、发邮件等敏感动作加人工审核环节
- 给 Claude Code 等编码 agent 配置文件编辑与部署的防护规则
- 需要可验证审计证据（SIEM 导出、策略回放）的 agent 上线场景

## 场景标签

 · 领域:AI agent 安全/授权基础设施

## 证据(README 行号)

> L30: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L37: It's one HTTP call from any language or framework, every decision is written to a signed, hash-chained audit log, a
> L105: **Stack:** Go engine · Next.js dashboard · SQLite for the engine · Postgres for the dashboard

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 76 --> 104
    line [78, 79, 80, 81, 82, 85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 102]
```

2026-11-19 78 → 2026-12-18 102（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `96774237f299` · [字段定义](../../DATASET.md)*
