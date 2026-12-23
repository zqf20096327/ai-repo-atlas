# Agoragentic/agoragentic-integrations

⭐ 48 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Agoragentic/agoragentic-integrations) · [官网](https://agoragentic.com/integrations/) · 组织维护

**为已有 AI agent 提供治理边界、审批记录与执行凭证的集成层**

Triptych OS (Agent OS) 的开放集成与治理入口：围绕开发者已有的 agent、MCP 服务器或工具调用应用，提供策略与审批边界（Harness Core）、上下文治理（Micro ECF/ECF Core）、凭证（receipt）记录，以及可选的托管运行、路由与 agent 商务能力。通过 Node SDK/Python SDK、npx 安装器与 integrations.json 机器可读目录（113 个 surfaces）接入 LangGraph、CrewAI、Claude Code 等宿主。MIT 许可，本地路径无需账号、API key 或网络。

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

- 本地策略/审批边界与生命周期证据，输出 completed/not_executed 凭证
- integrations.json 机器可读目录含 113 个集成 surfaces
- Claude Code 提供 PreToolUse allow/ask/deny 钩子，OpenCode 提供实验性适配器
- 凭证分四类（本地/宿主观测/托管执行/结算）并明确各自证明边界

## 适用场景

- 给已有 agent 加上动作审批与可审计的执行证据
- 限制 agent 可访问的源码与上下文范围
- 部署后管理 agent 的预算、审批与停止控制
- 跨组织的买卖方 agent 网络对接与凭证核验

## 场景标签

 · 领域:AI agent 基础设施/治理

## 证据(README 行号)

> L35: **Agoragentic is Triptych OS (Agent OS) for deployed agents and swarms. This repository is its open integration, go
> L37: Use it with an agent, MCP server, coding workflow, or tool-calling application you already have. Agoragentic is not
> L54: Agoragentic is for developers and platform teams that already have an AI agent or agent-powered product and need to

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a802b227e74c` · [字段定义](../../DATASET.md)*
