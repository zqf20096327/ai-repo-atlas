# stripe/ai

⭐ 2,115 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/stripe/ai) · [官网](https://docs.stripe.com/agents) · 组织维护

**给开发者在 Stripe 上构建 AI 产品的 agent 插件与技能集**

Stripe 官方仓库，包含 agent 插件与技能（skills）及基准，用于在 Stripe 之上构建 AI 产品与业务。提供托管远程 MCP 服务器（OAuth 接入），并为 Claude Code、Codex、Cursor、Grok Build、Gemini 等 agent 客户端提供官方插件安装命令；旧包（agent-toolkit、mcp、ai-sdk、token-meter）已弃用，不再更新含安全修复，仅保留源码供参考，用户可通过邮件咨询迁移。许可证为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供托管远程 MCP 服务器（mcp.stripe.com，OAuth 接入）
- 面向 Claude Code/Codex/Cursor/Grok Build/Gemini 的官方插件与技能
- Agent skills 提供 Stripe 最佳实践指令集
- 旧版 SDK 包已弃用并保留源码供参考

## 适用场景

- 让 AI agent 在应用中调用 Stripe 支付能力
- 为编码 agent 安装 Stripe 最佳实践技能
- 通过 MCP 构建可操作 Stripe 的自治 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: This repository contains Stripe agent plugins and skills, and benchmarks for building AI-powered products and busine
> L20: Stripe hosts a remote MCP server at `https://mcp.stripe.com`. This allows secure MCP client access via OAuth. View 
> L26: Agent skills are instructions that agents can use to build faster and more accurately. Stripe offers a collection o

## 星数曲线

```mermaid
xychart-beta
    title "stripe/ai 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1950 --> 2130
    line [1965, 2050, 2053, 2055, 2059, 2062, 2063, 2068, 2072, 2073, 2075, 2076, 2077, 2085, 2092, 2096, 2101, 2100, 2101, 2102, 2107, 2110, 2114, 2115, 2115]
```

2026-11-07 1,965 → 2026-12-07 2,115（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f3a5e34dc310` · [字段定义](../../DATASET.md)*
