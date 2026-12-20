# huanyingtianhe/agents-chat

⭐ 28 · TypeScript · 推送 2026-11-23 · [GitHub](https://github.com/huanyingtianhe/agents-chat) · [官网](https://wljytt.japaneast.cloudapp.azure.com/) · 个人维护

**多 agent 聊天 UI：编排调度多个 ACP 兼容编码 agent**

基于 Next.js/React/SQLite 的独立多 agent 聊天界面，通过 ACP（Agent Client Protocol）直连 GitHub Copilot CLI、Claude Code 等 ACP 兼容 CLI 工具。提供 @mention 路由、Auto/Discussion/Pipeline 三种编排模式、cron 定时调度、文件附件与工作目录浏览、Azure Relay 远程 relay agent、SQLite 会话持久化与共享链接，认证支持 Azure AD SSO、GitHub OAuth 或本地账号。前置要求 Node.js >= 20 与至少一个已安装的 ACP 兼容 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 协议直连 GitHub Copilot CLI、Claude Code 等兼容 agent
- Auto（调度器决策）、Discussion（并行多轮）、Pipeline（顺序传递）三种编排模式
- cron 表达式定时运行任意 agent，支持超时与本地时区展示
- Azure AD SSO / GitHub OAuth / 本地账号三种认证与 admin/user 角色

## 适用场景

- 在一个界面里同时使用多个编码 agent 并切换或并行对话
- 让多个 agent 按流水线或讨论模式协作完成任务并汇总结果
- 通过 cron 定时让 agent 周期性执行任务
- 通过 Azure Relay 连接远程机器上的 agent 并浏览其工作目录文件

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: A standalone multi-agent chat UI for **ACP (Agent Client Protocol)** agents. Direct communication with ACP-compatibl
> L171: - **Multi-agent chat** — Talk to one ACP agent or mention multiple agents in one message.
> L173: - **Auto agent orchestration** — A scheduler agent decides which agent should act next, evaluates results, and pro

## 星数曲线

```mermaid
xychart-beta
    title "huanyingtianhe/agents-chat 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-06", "2026-12-20"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-21 26 → 2026-12-20 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fea0946ea28b` · [字段定义](../../DATASET.md)*
