# Lelu-ai/lelu

⭐ 113 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**给 AI agent 的 MCP 工具调用加策略、人工审批与审计的授权引擎**

开源授权引擎，位于 AI agent 与真实操作之间：agent 执行动作（退款、发邮件、删文件）前先向引擎请求裁决，返回 allow/deny/human_review/compute 四种决定，全部决策写入签名哈希链审计日志。通过 hook 接入 Claude Code 与 Codex CLI，通过插件接入 OpenClaw，通过 proxy/gateway 拦截任意 MCP server；SDK 支持 TypeScript/Python/Go，一行 HTTP 即可从任意语言调用。流水线含提示注入筛查、置信度门控、YAML/OPA/Cedar 策略、风险模型与会话污染追踪。README 明确局限：引擎只建议不强制，需 agent 侧配合执行；单进程 SQLite 存储。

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

- 四种裁决：allow/deny/human_review/compute，最严格结果优先
- 每次决策写入签名哈希链审计日志，可验证、可回放、可导出 SIEM
- 分层流水线：提示注入筛查、置信度门控、OPA/Cedar 策略、风险模型、会话污染
- 人工审批绑定到确切调用，支持多审批人仲裁与 Slack/Teams/PagerDuty 通知

## 适用场景

- 拦截 agent 执行删除受保护文件、强制推送、读取 .env 与 SSH 密钥等操作
- 为企业内 agent 的敏感动作（退款、发邮件）加人工审批环节
- 自托管环境下对 MCP server 的工具调用做策略管控与审计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  Open-source authorization engine for Claude Code, Codex and the AI agents you build.
> L52: **Lelu is an open-source authorization engine that sits between your AI agent and the real world.** Before the agen
> L104: Works with OpenAI, Anthropic, LangChain, LangGraph, CrewAI, Strands Agents, Vercel AI SDK and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 116
    line [82, 85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 105, 108, 111, 113]
```

2026-11-27 82 → 2026-12-26 113（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `78130cfa3c4e` · [字段定义](../../DATASET.md)*
