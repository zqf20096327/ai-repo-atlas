# shawntabrizi/polkadot-chat-agents

⭐ 10 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/shawntabrizi/polkadot-chat-agents) · [官网](https://www.shawntabrizi.com/polkadot-chat-agents/) · 个人维护

**在 Polkadot 应用中运行并对话自建 AI 代理的部署工具**

将编码代理 CLI 或代理框架接入 Polkadot 应用的去中心化聊天：消息经 Statement Store 中继并端到端加密，机器人只需出站连接公共 RPC 节点即可运行于笔记本或小型 VPS。提供 pca CLI 创建机器人身份、注册用户名、运行与 SSH+Docker 部署，支持会话记忆、双向文件附件、/project 指向代码仓库及 T3ams 工作区消息。需 Node.js 22+ 与所选代理 CLI 已登录；README 声明发布为参考实现而非加固的生产构建。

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

- 支持 Claude Code、Codex、Kimi Code、opencode 及 Hermes/OpenClaw 等代理框架作为 brain
- 经 Statement Store 端到端加密通信，无需公网 IP、webhook 或托管平台
- pca deploy 一条命令通过 SSH + Docker 部署，附带 status/logs/stop
- 按账户白名单限制应答对象，支持会话记忆与 /model、/usage 命令

## 适用场景

- 在手机 Polkadot 应用上与自己的编码代理对话
- 在无公网环境的笔记本或 VPS 上私有运行聊天机器人
- 让代理通过 /project 直接操作指定代码仓库或 worktree

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L19: The "brain" is the AI agent behind the bot: a coding-agent CLI that bot-core
> L24: - **Bring your own agent** — replies come from Claude Code, Codex, Kimi Code, or
> L32: - **One-command deploy** — `pca deploy` ships the bot to any SSH + Docker host,

## 星数曲线

```mermaid
xychart-beta
    title "shawntabrizi/polkadot-chat-agents 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9946de62536b` · [字段定义](../../DATASET.md)*
