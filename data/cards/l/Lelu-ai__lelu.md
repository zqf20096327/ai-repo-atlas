# Lelu-ai/lelu

⭐ 104 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**为 AI agent 工具调用提供策略、人工审批与审计的授权引擎**

Lelu 是部署在 AI agent 与真实操作之间的开源授权引擎：agent 执行动作（退款、发邮件、删记录）前发起一次 HTTP 授权调用，返回 allow/deny/human_review/compute 四种决定，决定写入签名的哈希链审计日志。管道含提示注入筛查、置信度门控、YAML/Rego/Cedar 策略、风险模型与会话污染追踪，人工审批绑定具体调用，支持多审批人法定人数。引擎自托管（Go + SQLite，单进程），亦提供托管云版。README 明确限制：引擎只建议不自行强制执行，需 agent 侧组件遵守决定。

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

- 每次动作前一次 HTTP 授权调用，返回 allow/deny/human_review/compute 四种决定
- 签名哈希链审计日志，支持验证、按新策略重放、导出与 SIEM 流式输出
- 分层管道：提示注入筛查、置信度门控、YAML/OPA/Cedar 策略、风险模型、会话污染追踪
- 提供 MCP server/proxy、编码 agent 钩子及 TypeScript/Python/Go SDK

## 适用场景

- 在编码 agent 执行删除、部署等破坏性动作前拦截并转人工审批
- 为企业 agent 的退款、发邮件等敏感操作加策略与审计
- 在 MCP 工具调用前统一加 guardrails 并留存可验证证据

## 场景标签

 · 领域:AI agent 安全/基础设施

## 证据(README 行号)

> L5:  Authorization engine for AI agents.
> L30: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L45: - **It advises; it does not enforce on its own.** Something on the agent's side must obey the decision. `lelu-mcp p

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 78 --> 106
    line [80, 81, 82, 85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 104]
```

2026-11-23 80 → 2026-12-22 104（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `377b99fe94af` · [字段定义](../../DATASET.md)*
