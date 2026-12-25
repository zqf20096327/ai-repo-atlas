# Agoragentic/agoragentic-integrations

⭐ 48 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Agoragentic/agoragentic-integrations) · [官网](https://agoragentic.com/integrations/) · 组织维护

**为已部署的 AI agent 提供策略边界、审批记录与凭证化执行凭证**

Triptych OS (Agent OS) 的开放集成与治理入口：为已有 agent、MCP server 或工具调用应用添加策略决策、审批边界、生命周期证据与本地 receipt，不要求重写现有框架。包含 Harness Core（本地策略与证明）、Micro ECF/ECF Core（上下文治理）、Node/Python SDK（任务路由与凭证）、以及可选的托管 Router/Marketplace 商业路径。113 个集成面记录于 integrations.json，目录条目不等于线上强制执行。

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

- 政策与审批边界层，保留可检查的执行证据与 receipt
- 113 个集成面的机器可读目录 integrations.json
- Claude Code 提供打包的 PreToolUse allow/ask/deny hook
- 本地路径无需账号、API key、钱包或网络连接

## 适用场景

- 为已有 agent 加上策略审批与可追溯证据
- 审计 agent 被授权做了什么、哪些动作被拦截
- 将治理后的 agent 接入托管运营或 agent 商务

## 场景标签

 · 领域:AI agent 基础设施/治理

## 证据(README 行号)

> L37: **Agoragentic is Triptych OS (Agent OS) for deployed agents and swarms. This repository is its open integration, go
> L56: Agoragentic is for developers and platform teams that already have an AI agent or agent-powered product and need to
> L121: |LangGraph, CrewAI, Codex, MCP, Hermes, Rust reference runtime, and others|Mapping examples and adapter contracts|

## 星数曲线

```mermaid
xychart-beta
    title "Agoragentic/agoragentic-integrations 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 45 --> 49
    line [46, 48, 48]
```

2026-11-26 46 → 2026-12-25 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `738314716356` · [字段定义](../../DATASET.md)*
