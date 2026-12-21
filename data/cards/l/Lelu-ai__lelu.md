# Lelu-ai/lelu

⭐ 104 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**给 AI agent 动作加授权门禁的引擎：审查、人审、全审计**

位于 AI agent 与外部动作之间的授权引擎：动作执行前调用引擎，返回 allow/deny/human_review/compute 四种决定。机制包括分层管线（提示注入筛查、置信度门、YAML/Rego/Cedar 策略、风险模型、会话污染追踪）、绑定到具体调用的人工审批（Slack/Teams/PagerDuty 通知）以及哈希链签名的可验证审计日志。引擎自托管于本地或自有基础设施，单进程运行，状态存于 SQLite；自身只给建议不强制执行，需 agent 侧组件遵从决定。MIT 许可，官网另提供托管版。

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

- 四种决定：allow/deny/human_review/compute
- signed 哈希链审计日志，支持验证、重放、SIEM 导出
- 人工审批绑定到具体调用，支持多审批人 quorum 与常设授权
- 策略支持 YAML 角色、OPA/Rego、Cedar 与 CEL 参数条件

## 适用场景

- 让 agent 执行退款、发邮件、删记录等敏感动作前经人工审批
- 给编码 agent 加护栏：编辑测试放行，安装部署转人工审查
- 将 agent 决策日志导出为合规审计证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Authorization engine for AI agents.
> L30: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L90: Works with OpenAI, Anthropic, LangChain, LangGraph, CrewAI, Strands Agents, Vercel AI SDK and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 78 --> 106
    line [80, 81, 82, 85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104]
```

2026-11-22 80 → 2026-12-21 104（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d2a0306c276b` · [字段定义](../../DATASET.md)*
