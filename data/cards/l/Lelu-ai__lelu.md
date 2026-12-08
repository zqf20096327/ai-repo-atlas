# Lelu-ai/lelu

⭐ 95 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**为 AI agent 动作提供授权门控与人工审批的开源引擎**

Lelu 是部署在 AI agent 与真实操作之间的授权引擎：agent 在执行退款、发邮件、删记录等动作前调用它，返回 allow/deny/human_review/compute 四种决策之一。决策经分层管线（注入检测、置信度门控、YAML/Rego 策略、风险模型），全部写入带哈希链签名的审计日志。提供 TypeScript/Python/Go SDK、MCP server、Next.js 仪表盘，Go 引擎可自托管；不支持自行强制执行决策，需 agent 侧配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种决策输出：allow/deny/human_review/compute，最严格结果优先
- 带哈希链签名的可验证审计日志，支持重放、导出证据与 SIEM 流
- 人工审批绑定具体调用，支持多人法定人数、Slack/Teams/PagerDuty 通知
- 一次 HTTP 调用即可从任意语言/框架接入，MIT 许可可自托管

## 适用场景

- 给 Claude Code 等编码 agent 加护栏：安装/推送/部署动作转人工审批
- 企业 agent 执行敏感操作前要求人工审核
- 对 agent 行为留存可审计的决策记录

## 场景标签

 · 领域:AI agent 安全/基础设施

## 证据(README 行号)

> L29: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L36: It's one HTTP call from any language or framework, every decision is written to a signed, hash-chained audit log, a
> L84: Works with OpenAI, Anthropic, LangChain, LangGraph, CrewAI, Strands Agents, Vercel AI SDK and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 70 --> 97
    line [72, 75, 76, 77, 78, 79, 80, 81, 82, 85, 86, 88, 89, 90, 92, 93, 95, 95]
```

2026-11-08 72 → 2026-12-08 95（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c74a95dce13f` · [字段定义](../../DATASET.md)*
