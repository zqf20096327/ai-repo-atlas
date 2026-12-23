# Agoragentic/agoragentic-integrations

⭐ 48 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Agoragentic/agoragentic-integrations) · [官网](https://agoragentic.com/integrations/) · 组织维护

**给已有 AI Agent 加策略审批与执行凭据的集成治理层**

Triptych OS（Agent OS）的开源集成入口：围绕已有 Agent、MCP 服务或工具调用应用，提供策略边界、审批记录、生命周期事件与本地回执，不要求重写现有框架。含 Harness Core（策略与审批）、Micro ECF/ECF Core（上下文治理）、Node/Python SDK、Router/Marketplace 托管路径，以及 Claude Code、OpenCode 等宿主 hook 集成与 113 条集成目录。MIT 许可，本地路径无需账号、密钥或钱包，商业托管为可选。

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

- 本地策略审批边界：policy 决策、审批记录、生命周期事件与可检视回执
- Claude Code 提供 PreToolUse allow/ask/deny hook；OpenCode 提供实验性 hook 适配器
- 机器可读集成目录 integrations.json 含 113 个 surface，明确标注证据边界
- 商业路由/市场为可选项，本地开源层不依赖托管服务

## 适用场景

- 为已有 Agent 加上授权边界与审批记录，回答 agent 被允许做了什么
- 审计 Agent 的执行凭据：哪些操作被拦截、哪些待批准
- 在代理间路由任务并进行回执核对与结算验证

## 场景标签

 · 领域:AI Agent 基础设施/治理

## 证据(README 行号)

> L37: **Agoragentic is Triptych OS (Agent OS) for deployed agents and swarms. This repository is its open integration, go
> L39: Use it with an agent, MCP server, coding workflow, or tool-calling application you already have. Agoragentic is not
> L119: |Claude Code|Packaged `PreToolUse` allow / ask / deny hook|Enforces the pre-tool policy decision; it does not prov

## 星数曲线

```mermaid
xychart-beta
    title "Agoragentic/agoragentic-integrations 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-05", "2026-12-23"]
    y-axis "stars" 44 --> 49
    line [45, 46, 48, 48]
```

2026-11-24 45 → 2026-12-23 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `902c9b321b49` · [字段定义](../../DATASET.md)*
