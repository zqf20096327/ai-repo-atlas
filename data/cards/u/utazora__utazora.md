# utazora/utazora

⭐ 253 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/utazora/utazora) · [官网](https://utazora.com) · 组织维护 · 中文 README

**本地聊天室聚合多个 AI 编码助手，点名谁谁回答**

在用户电脑上运行的多 AI 聊天室客户端：自动发现本机已装的 AI 应用（Claude Code、Codex、Cursor、Gemini CLI 等，官方列 36 个），用 @提及让指定 AI 回答并互相读取消息。提供密名对比提问、PR 审批、diff 查看、终端、worktree、手机远程与 Slack/GitHub 入口；通过 MCP 与 A2A 协议连接 agent，本地存储会话。需各 AI 应用各自的登录账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @点名多个 AI 同室对话，互相读取并可调用彼此
- 支持 MCP 多版本协议与 A2A v1.0 端点
- 本地运行于 127.0.0.1，无账号，会话存 SQLite
- 提供桌面安装包、npx、brew、Docker、Gemini 扩展与源码多种运行方式

## 适用场景

- 同一问题发给两个 AI 并盲看对比答案
- 让一个 AI 复查另一个 AI 的结论或 PR
- 把失败的 CI check 交给 AI 处理后自行合并
- 通过手机或 Slack 远程跟进 AI 房间的进展

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Put Claude, Codex, Gemini and Cursor in the same chat.** Say who you want by name, and they answer you and each ot
> L42: 1. Open Utazora and press **Add AI**. It finds the AI apps on your computer and connects the ones you pick. Each ke
> L150: Claude Code, Codex, Gemini CLI, Cursor, Claude Desktop, ChatGPT, Grok, VS Code, OpenCode and more: 36 apps. You ca

## 星数曲线

```mermaid
xychart-beta
    title "utazora/utazora 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 252 --> 254
    line [253, 253]
```

2026-12-30 253 → 2026-12-31 253（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b931c4e43047` · [字段定义](../../DATASET.md)*
