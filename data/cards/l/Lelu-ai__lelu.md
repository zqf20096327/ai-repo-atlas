# Lelu-ai/lelu

⭐ 102 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**给 AI agent 的开源授权引擎：动作前检查、人审、审计**

Lelu 是运行在自有机器/基础设施上的授权引擎，位于 AI agent 与真实动作之间：agent 执行动作前发起一次 HTTP 调用，返回 allow/deny/human_review/compute 四种决定。核心机制包括提示注入筛查、置信度门控、YAML/Rego/CEL 策略、风险模型、会话污染追踪与哈希链签名的审计日志。它自称与 OPA/Cedar 等策略引擎并存而非替代；仅提供建议而不自行强制执行；单进程，状态存 SQLite。引擎 Go 编写，附 Next.js 仪表盘（Postgres）。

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

- 动作前一次 HTTP 调用返回 allow/deny/human_review/compute 四类决定
- 哈希链签名审计日志，支持验证、策略重放、证据导出与 SIEM 流式输出
- 人工审批绑定确切调用，支持常设授权、多审批人法定人数与升级
- 提供 TypeScript/Python/Go SDK 与 MCP server/proxy

## 适用场景

- 让 coding agent 的安装、推送、部署、密钥类动作进入人工审查
- agent 执行退款、发邮件、删记录等高风险动作前做授权把关
- 将 agent 决策日志导出为审计证据或接入 SIEM

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Authorization engine for AI agents.
> L29: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L36: It's one HTTP call from any language or framework, every decision is written to a signed, hash-chained audit log, a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `605a102bdc7b` · [字段定义](../../DATASET.md)*
