# devxdh/tokrim

⭐ 118 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/devxdh/tokrim) · [官网](https://medium.com/@devdhanadiya07/your-ai-agent-is-wasting-90-of-its-tokens-on-gh-and-curl-51e53bbe0d96) · 个人维护

**给 AI 编码代理精简终端输出的本地 CLI，省 token 降成本**

本地运行的 Rust CLI，位于 49 种常用命令（cargo test、git log、gh api、curl 等）与编码代理之间，剥离机器人评论、重复编译错误、空 JSON 字段等噪音，保留错误、行号、代码、diff 与合法 JSON。tkr init --hook 可为 Claude Code、Cursor、Codex 等 11 种代理安装自动改写钩子，无钩子的 MCP 客户端走内置只读 MCP 服务器。所有裁剪结果备份到本地 .raw 文件，24 小时后删除；无账号、无代理服务器、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 49 种常用工具输出的自动裁剪，保留错误/行号/代码/合法 JSON
- tkr init --hook 为 11 种编码代理配置自动改写钩子
- 无钩子客户端可通过内置 tkr mcp 服务器（4 个只读工具）使用
- 每次裁剪保存 .raw 本地备份（0600 权限），可完整恢复

## 适用场景

- 让 Claude Code/Cursor 等代理会话消耗更少 token
- 长任务里防止代理上下文被重复报错刷满
- 接入无钩子的 MCP 客户端做输出压缩

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: Coding agents waste your token limit on passing tests, repeated compiler errors, bot comments, and raw web pages. *
> L19:  tkr init --hook sets up AI agents, Claude Code runs cargo test, git log, and gh api through tkr automatically, and
> L73: tkr init --hook   # also installs auto-rewrite hooks/plugins (see table below)

## 星数曲线

```mermaid
xychart-beta
    title "devxdh/tokrim 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 119
    line [7, 14, 18, 24, 37, 51, 57, 73, 91, 106, 109]
```

2026-12-16 7 → 2026-12-27 109（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e4451cdb6997` · [字段定义](../../DATASET.md)*
