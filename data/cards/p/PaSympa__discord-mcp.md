# PaSympa/discord-mcp

⭐ 50 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/PaSympa/discord-mcp) · [官网](https://pasympa.github.io/discord-mcp/) · 个人维护

**让 AI 助手通过 MCP 管理 Discord 服务器的 108 工具服务端**

基于 discord.js 的 MCP 服务器，通过用户自己的 Discord bot 将 Claude、Codex、Cursor、VS Code 等 MCP 客户端接入 Discord：以自然语言读取/发送消息、管理成员、角色、频道、论坛、webhook 和活动，共 108 个工具。通过 DISCORD_MCP_TOOLSETS 工具集配置控制上下文开销，支持只读模式、guild 白名单、批量操作默认 dry-run 预览并需确认，附件上传限定白名单目录。经 npx 运行，需要 Node.js 22+，另提供 Claude Desktop mcpb 包、Claude Code 插件与 Docker 镜像。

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

- 108 个 Discord 管理工具，按工具集配置裁剪上下文（~45k→~2k tokens）
- 六类批量操作默认 dry-run 预览，客户端支持时需确认后才执行
- 只读模式、guild 白名单、上传目录限制等安全机制
- 提供 Claude Desktop mcpb 包、Claude Code 插件、Docker 镜像多种分发方式

## 适用场景

- 用自然语言让 AI 助手总结频道讨论并发布到管理日志
- 让助手预览并清理垃圾消息 raid，确认后按 ID 精确删除
- 一句话搭建新服务器的分类、角色与欢迎公告
- 自动化活动排期、邀请链接与 webhook 通知

## 场景标签

 · 领域:AI 工具/MCP 服务器

## 证据(README 行号)

> L17: **discord-mcp** connects Claude, Codex, Cursor, VS Code and any other MCP client to your Discord server through you
> L61: `npx` downloads and runs the server (Node.js 22 or later); nothing else to install. Per-client instructions are und

## 星数曲线

```mermaid
xychart-beta
    title "PaSympa/discord-mcp 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 37 --> 51
    line [38, 39, 41, 42, 43, 44, 45, 46, 47, 48, 50, 50]
```

2026-11-21 38 → 2026-12-20 50（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `368d267ff422` · [字段定义](../../DATASET.md)*
