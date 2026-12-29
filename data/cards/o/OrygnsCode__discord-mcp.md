# OrygnsCode/discord-mcp

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OrygnsCode/discord-mcp) · [官网](https://orygn.tech/products/discord-mcp) · 组织维护

**让 AI 助手通过 MCP 管理 Discord 服务器的工具服务器**

一个 Model Context Protocol 服务器，通过用户自己的 Discord bot 向 AI 客户端（Claude Desktop、Cursor 等）提供 160+ 个工具，覆盖消息收发、审核、管理、服务器搭建、备份、AutoMod、安全审计与诊断等。内置安全模型：破坏性操作先返回预览与一次性确认令牌，支持撤销，提供只读模式与允许服务器白名单。自身不含 LLM，bot token 存于本地。提供 npx 一键初始化向导、源码构建与托管版本 Orygn。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 160+ 个 Discord 管理工具，覆盖聊天、审核、管理与整服务器搭建
- 破坏性操作先预览并绑定一次性确认令牌，支持撤销
- 支持只读模式（62 个工具）与 DISCORD_MCP_ALLOWED_SERVERS 服务器白名单
- 向导自动检测并写入 Claude Desktop、Cursor、Windsurf、Claude Code 配置

## 适用场景

- 用一句话让 AI 从简报搭建完整的 Discord 社区服务器
- 通过 AI 助手执行审核、封禁、清理与突袭锁定
- 定期备份服务器配置并在事故后恢复
- 以攻击者视角审计服务器权限与安全配置

## 场景标签

 · 领域:开发工具/MCP 生态

## 证据(README 行号)

> L12: discord-mcp is a Model Context Protocol (MCP) server that gives your AI
> L32: AI cannot answer for you. There is no LLM inside it, and nothing sits

## 星数曲线

```mermaid
xychart-beta
    title "OrygnsCode/discord-mcp 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-13", "2026-12-14", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9566e455df88` · [字段定义](../../DATASET.md)*
