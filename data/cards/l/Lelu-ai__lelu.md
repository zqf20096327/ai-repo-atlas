# Lelu-ai/lelu

⭐ 102 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**给 AI agent 加授权门控的引擎：审查每个动作并留审计记录**

部署在 AI agent 与外部动作之间的授权引擎：agent 执行退款、发邮件、删记录等动作前调用 Lelu，返回 allow/deny/human_review/compute 四种决策，每条决策写入签名哈希链审计日志。策略支持 YAML 角色规则、OPA/Rego 与 CEL 条件，带提示注入筛查、置信度门控与风险模型，人工审批绑定具体调用。Go 引擎 + Next.js 仪表盘，MIT 许可可自托管，单进程运行，自身不做强制执行需调用方遵从决策。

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

- 四种决策输出：allow/deny/human_review/compute，最严格结果生效
- 签名哈希链审计日志，支持重放、导出证据与 SIEM 流式传输
- 人工审批绑定确切调用，支持多审批人仲裁与常设授权
- MIT 开源，npm 一条命令本地启动，提供 TypeScript/Python/Go SDK

## 适用场景

- 给 Claude Code 等编码 agent 加护栏，安装/推送/部署动作需人工审批
- agent 执行退款、删除等敏感操作前引入人工审查环节
- 需要可验证审计记录满足 EU AI Act 等合规场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L36: It's one HTTP call from any language or framework, every decision is written to a signed, hash-chained audit log, a
> L84: Works with OpenAI, Anthropic, LangChain, LangGraph, CrewAI, Strands Agents, Vercel AI SDK and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 76 --> 104
    line [78, 79, 80, 81, 82, 85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 102]
```

2026-11-18 78 → 2026-12-17 102（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `34feb66fbacd` · [字段定义](../../DATASET.md)*
