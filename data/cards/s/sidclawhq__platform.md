# sidclawhq/platform

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sidclawhq/platform) · [官网](https://sidclaw.com) · 组织维护

**为 AI agent 工具调用提供审批、策略与审计的治理层**

SidClaw 拦截 agent 的每次工具调用，按策略判定为 allow / approval_required / deny，高风险操作暂缓并交由人类审批，全程记录哈希链审计轨迹。以 Identity→Policy→Approval→Trace 四原语组织，提供 TypeScript/Python SDK、MCP 治理代理、Claude Code Hooks 接入方式，支持 Slack/Teams/Telegram 等通知渠道与 RBAC、租户隔离。SDK 采用 Apache 2.0，平台为 FSL 1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截 agent 工具调用并按 allow/approval_required/deny 三种策略处置
- 哈希链审计轨迹（防篡改）与 SIEM JSON/CSV 导出
- MCP 治理代理可包装任意 MCP server，含 <50ms 评估开销声明
- npx sidclaw-demo 本地演示，无注册、无 Docker、无 API key

## 适用场景

- 为客服/DevOps/医疗等场景中高风险 agent 操作加入人工审批环节
- 满足 FINRA/EU AI Act 等合规要求的人为监督与日志留存
- 通过治理代理约束 Claude Code、Cursor 等 MCP 客户端的工具调用

## 场景标签

 · 领域:AI agent 治理/安全基础设施

## 证据(README 行号)

> L17: Your agents call tools without oversight. SidClaw intercepts every tool call, checks it against your policies, and 
> L284: - **Framework-agnostic** — LangChain, Vercel AI, OpenAI, CrewAI, Pydantic AI, Composio, Claude Agent SDK, Google A

## 星数曲线

```mermaid
xychart-beta
    title "sidclawhq/platform 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e16f8424d927` · [字段定义](../../DATASET.md)*
