# zhixuli0406/DuDuClaw

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zhixuli0406/DuDuClaw) · [官网](https://duduclaw.dudustudio.monster/) · 组织维护

**把 AI 编码 CLI 接入聊天渠道并自托管管理的网关**

DuDuClaw 将 Claude Code、Codex 等命令行 AI 工具作为后端接入 11 个聊天渠道（Telegram/LINE/Discord/Slack 等），提供渠道路由、多账户轮换、SQLite 记忆、行为护栏、成本记录与 Web 仪表盘。核心是单个 Rust 二进制，通过 MCP（JSON-RPC 2.0）桥接 10 种 CLI 运行时或任意 OpenAI 兼容 API；另可作为独立 MCP memory server 运行。面向想在团队聊天工具中运行 AI agent 的用户，自托管，核心 Apache 2.0，需自备 AI 后端（CLI、API key 或本地模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 11 个聊天渠道接入，每个 agent 独立 bot token
- 通过 MCP 支持 10 个 CLI 运行时加 OpenAI 兼容 API，可切换后端
- 内置 SQLite 记忆与分层 wiki，253 个 MCP 工具
- 本地推理支持（llama-server/Ollama/vLLM/llamafile）与跨提供商 failover

## 适用场景

- 在团队 Telegram/Discord/Slack 中运行执行任务的 AI agent
- 多个 agent 分工处理不同岗位工作并保留上下文
- 通过仪表盘管理 agent、任务板与成本记录
- 不依赖云账户，用本地模型驱动聊天渠道 agent

## 场景标签

`聊天机器人` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: DuDuClaw turns AI command-line tools such as Claude Code and Codex into AI employees who actually deliver: they staf
> L47: The AI runtime is the brain, DuDuClaw is the plumbing, and MCP (JSON-RPC 2.0) is the bridge. Swap the brain, keep t

## 星数曲线

```mermaid
xychart-beta
    title "zhixuli0406/DuDuClaw 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 51 --> 54
    line [52, 53, 52, 53, 53]
```

2026-12-04 52 → 2027-01-02 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a2171df2a1e3` · [字段定义](../../DATASET.md)*
