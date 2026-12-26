# PaSympa/discord-mcp

⭐ 52 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PaSympa/discord-mcp) · [官网](https://pasympa.github.io/discord-mcp/) · 个人维护

**让 AI 助手通过 MCP 管理 Discord 服务器的 108 工具集**

一个 Discord MCP server：通过用户自己的 Discord bot，把 Claude、Codex、Cursor、VS Code 等 MCP 客户端接入 Discord 服务器，以自然语言完成读发消息、成员管理、角色/频道/论坛/webhook/活动管理，共 108 个工具。面向 Discord 服务器管理者与社区运营者。关键机制：toolsets 按角色精简暴露的工具以控制上下文占用；guild 白名单限定作用范围；批量删除/封禁等危险操作默认 dry-run 并在客户端支持时要求确认；支持只读模式。需 Node.js 22+，需自建 bot 并授予相应权限。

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

- 108 个工具覆盖消息、成员、角色、频道、论坛、webhook 与活动管理
- toolsets 配置按角色精简工具集（最省约 2k tokens）
- 批量危险操作默认 dry-run，dry_run:false 时可要求表单确认
- guild 白名单、只读模式（37 个 readOnlyHint 工具）与上传目录限制等安全设计

## 适用场景

- 让 Claude/Cursor 等助手代为总结频道动态并发布到 mod-log
- 以对话方式清理垃圾消息，先预览再确认删除
- 用几句提示词搭建并装饰全新 Discord 服务器
- 审计服务器权限配置并自动安排社区活动

## 场景标签

 · 领域:AI 生态/MCP 工具

## 证据(README 行号)

> L17: **discord-mcp** connects Claude, Codex, Cursor, VS Code and any other MCP client to your Discord server through you
> L67: The full set of 108 tools costs about 45k tokens of context when a client loads them all. Most assistants need a fr
> L1: discord-mcp: let your AI assistant run your Discord server

## 星数曲线

```mermaid
xychart-beta
    title "PaSympa/discord-mcp 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 40 --> 53
    line [41, 42, 43, 44, 45, 46, 47, 48, 50, 51, 52, 52]
```

2026-11-27 41 → 2026-12-26 52（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fba80c9e8d25` · [字段定义](../../DATASET.md)*
