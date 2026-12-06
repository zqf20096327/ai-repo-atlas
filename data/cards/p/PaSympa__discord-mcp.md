# PaSympa/discord-mcp

⭐ 44 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/PaSympa/discord-mcp) · [官网](https://pasympa.github.io/discord-mcp/) · 个人维护

**让 AI 助手通过 MCP 管理与审核 Discord 服务器的服务器**

discord-mcp 是一个 MCP server，将 Claude、Codex、Cursor、VS Code 等 MCP 客户端通过用户自己的 Discord bot 接入服务器，提供 108 个工具，覆盖读取与发送消息、成员审核、角色/频道/论坛/webhook/事件管理。支持 DISCORD_MCP_TOOLSETS 工具集分组以控制上下文占用、DISCORD_MCP_READ_ONLY 只读模式、DISCORD_ALLOWED_GUILDS 服务器白名单，批量操作默认 dry-run 预览并支持确认机制。安装方式包括 npx、npm 全局安装、Claude Desktop bundle（.mcpb）、Claude Code 插件、Docker 及源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 108 个 Discord 管理工具，支持工具集 profile 控制上下文占用
- 批量操作默认 dry-run 预览，支持客户端确认后执行
- 只读模式（37 个 readOnlyHint 工具）与 guild 白名单限制
- 提供 Claude Desktop .mcpb bundle 与 Claude Code 插件安装

## 适用场景

- 用自然语言让 AI 助手总结频道动态并发布公告
- 预览并确认后批量清理垃圾消息或封禁
- 通过对话创建角色、论坛、webhook 与社区活动

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L7: discord-mcp MCP server
> L14: **discord-mcp** connects Claude, Codex, Cursor, VS Code and any other MCP client to your Discord server through you
> L112: Anthropic's official `discord` plugin for Claude Code is a channel, in research preview. It lets you chat with you

## 星数曲线

```mermaid
xychart-beta
    title "PaSympa/discord-mcp 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-06"]
    y-axis "stars" 28 --> 45
    line [29, 32, 33, 34, 37, 38, 39, 41, 42, 43, 44]
```

2026-11-06 29 → 2026-12-06 44（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c601f3560ff6` · [字段定义](../../DATASET.md)*
