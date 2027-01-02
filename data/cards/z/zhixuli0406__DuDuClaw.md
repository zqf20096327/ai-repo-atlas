# zhixuli0406/DuDuClaw

⭐ 53 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/zhixuli0406/DuDuClaw) · [官网](https://duduclaw.dudustudio.monster/) · 组织维护 · 中文 README

**把 AI 编码 CLI 变成聊天应用里的 AI 员工，自托管网关**

DuDuClaw 是一个 Rust 单二进制的自托管网关，将 Claude Code、Codex 等 CLI 接入 Telegram、LINE、Discord、Slack 等 11 个消息渠道，使 AI 能以员工身份接收任务并交付结果。内置独立评审（judge）审核输出、逐笔费用记录、SQLite 记忆与知识库、253 个 MCP 工具、策略内核与沙箱护栏。AI 后端可在 10 个 CLI 或任意 OpenAI 兼容 API 间切换，配置与记忆留在本机；核心为 Apache 2.0。前置条件是必须自备一个 AI 后端（CLI、API key 或本地模型），本身不附带 LLM。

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

- 11 个消息渠道接入，每个 agent 独立 bot token
- 独立 judge 在交付前评审 AI 产出，费用逐笔记录
- 253 个 MCP 工具（stdio/HTTP-SSE），跨 runtime 共享
- 本地模型可经 llama-server/Ollama/vLLM/llamafile 兼容服务器接入

## 适用场景

- 让 AI 常驻公司 LINE/Telegram/Discord 账号处理团队任务
- 多个不同职责的 agent 分工运行并统一审计成本
- 在自托管环境下用本地模型运行 agent，无需云账号

## 场景标签

`聊天机器人` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: DuDuClaw turns AI command-line tools such as Claude Code and Codex into AI employees who actually deliver: they staf
> L47: The AI runtime is the brain, DuDuClaw is the plumbing, and MCP (JSON-RPC 2.0) is the bridge. Swap the brain, keep t
> L64: DuDuClaw doesn't ship its own LLM — you need an AI brain first. Pick one (you can also set this up later in the bro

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6f682003ab93` · [字段定义](../../DATASET.md)*
