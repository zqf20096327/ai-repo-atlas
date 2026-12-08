# PaSympa/discord-mcp

⭐ 45 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/PaSympa/discord-mcp) · [官网](https://pasympa.github.io/discord-mcp/) · 个人维护

**让 AI 助手经 MCP 管理你的 Discord 服务器的 108 工具服务**

一个 MCP server，通过用户自己的 Discord bot，把读取/发送消息、成员管理、角色、频道、论坛、webhook、活动等操作以 108 个工具暴露给 Claude、Codex、Cursor、VS Code 等 MCP 客户端。提供 toolset 配置（DISCORD_MCP_TOOLSETS）按场景裁剪工具数与上下文占用，支持只读模式；批量操作默认 dry-run 并在支持的客户端上要求确认；可用 DISCORD_ALLOWED_GUILDS 限定作用范围。通过 npx 运行，或 npm 全局安装、Claude Desktop bundle、Claude Code 插件、Docker 与源码构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 108 个 Discord 管理工具，按 toolset 配置裁剪上下文占用（默认约 44k tokens）
- 批量删除/封禁等操作默认 dry-run 预览，支持确认机制
- 只读模式与 guild 白名单限制作用范围
- 提供 npx、npm 全局安装、Claude Desktop bundle、Claude Code 插件、Docker、源码多种运行方式

## 适用场景

- 用自然语言总结频道动态并发布管理日志
- 预览并确认后批量清理垃圾消息
- 通过对话搭建服务器分类、角色与欢迎公告
- 限定 bot 只能在指定 guild 内执行操作

## 场景标签

 · 领域:开发者工具/MCP 生态

## 证据(README 行号)

> L14: **discord-mcp** connects Claude, Codex, Cursor, VS Code and any other MCP client to your Discord server through you
> L89: - **Confirm before it happens.** Over stdio, when the client supports form elicitation, a call with `dry_run: false
> L185: The OpenAI Responses API, Codex and n8n can reach an MCP server by URL instead of starting it. For them, the serve

## 星数曲线

```mermaid
xychart-beta
    title "PaSympa/discord-mcp 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 31 --> 46
    line [32, 33, 34, 37, 38, 39, 41, 42, 43, 44, 45, 45]
```

2026-11-08 32 → 2026-12-08 45（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0f866b9fb127` · [字段定义](../../DATASET.md)*
