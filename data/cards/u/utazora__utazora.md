# utazora/utazora

⭐ 254 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/utazora/utazora) · [官网](https://utazora.com) · 组织维护 · 中文 README

**让多个 AI 编码代理在同一聊天室互相协作的本地桌面应用**

Utazora 在本机运行一个聊天室，把 Claude Code、Codex、Gemini CLI、Cursor 等 AI 编码应用接入同一房间：用户用 @名字 点名提问，各代理读取同一会话并互相回复。功能包括 @all 群发、隐藏名字的双模型对比、一个代理审查另一个代理的改动、PR 审批流、diff/终端/worktree 视图、手机端接入、Slack/Discord/GitHub 入口。默认监听 127.0.0.1，会话历史存本地 SQLite，需要各应用各自的账号登录。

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

- @点名与 @all 群发，多个 AI 代理共享同一会话上下文
- 接入本机已装的 36 个 AI 应用，支持 Ollama/LM Studio 本地模型或自有 API key
- 内置 MCP 服务器（多版本协议）与 A2A v1.0 端点，可被其他代理调用
- 多窗口房间、PR 审批、worktree、回放导出、手机远程处理

## 适用场景

- 同时向 Claude Code 和 Codex 提问并对比两个回答
- 让一个 AI 检查另一个 AI 的代码改动后再合并 PR
- 在手机上接收 AI 请求批准的提醒并远程处理

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Put Claude, Codex, Gemini and Cursor in the same chat.** Say who you want by name, and they answer you and each ot
> L153: Claude Code, Codex, Gemini CLI, Cursor, Claude Desktop, ChatGPT, Grok, VS Code, OpenCode and more: 36 apps. You ca
> L173: |Agent protocols|MCP stdio · MCP tools · A2A|

## 星数曲线

```mermaid
xychart-beta
    title "utazora/utazora 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 252 --> 255
    line [253, 254]
```

2026-12-30 253 → 2027-01-01 254（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `74bca996a629` · [字段定义](../../DATASET.md)*
