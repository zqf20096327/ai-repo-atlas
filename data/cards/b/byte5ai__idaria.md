# byte5ai/idaria

⭐ 36 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/byte5ai/idaria) · [官网](https://idaria.ai) · 组织维护

**自托管的 agentic OS：在企业自有基础设施上构建并审计多 agent 团队**

以 TypeScript 编写的自托管、多人协作 agentic OS：agent 团队运行在用户自有基础设施上，通过网页聊天、Teams、Slack、Telegram、Discord 或 WhatsApp 与团队共享上下文协作。关键机制包括 Privacy Shield（数据源工具原始结果留在服务器，仅向模型传递去标识摘要）、答案核验（enforce 模式扣留含被驳斥声明的回答）、哈希链收据、确定性工作流引擎与 no-code agent 构建器。提供 30 个插件连接 Microsoft 365、Google Workspace 等数据源。当前为 public preview，1.0 前 API 与数据库模式可能在次版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Privacy Shield：原始数据结果留服务器，模型仅见去标识摘要
- 答案核验：核对金额、日期与发票引用，可扣留被驳斥的回答
- Conductor 确定性工作流：含持久化审批与崩溃安全恢复
- 30 插件 hub，支持 Docker Compose 一键自托管

## 适用场景

- 团队通过 Slack/Teams 等渠道与共享上下文中的 agent 协作
- 在自有服务器上处理客户数据并满足 GDPR 要求
- 用 no-code 构建器生成并通过 hash-pinned ZIP 安装 agent
- 将 agent、动作与人工步骤编排为带审批的工作流

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: **idaria is a self-hostable, multiplayer agentic OS that makes AI dependable
> L71: the agent runtime runs the turn and dispatches its tools. Everything below them is a plugin behind
> L30: - 🧭 **Conductor workflows**: Chain agent, action and human steps into deterministic workflows, with durable approva

## 星数曲线

```mermaid
xychart-beta
    title "byte5ai/idaria 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-25"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 33, 36, 36]
```

2026-11-30 32 → 2026-12-25 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e7dbd743482c` · [字段定义](../../DATASET.md)*
