# otnc/discord-mcp-cli

⭐ 87 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/otnc/discord-mcp-cli) · 个人维护

**从命令行与 MCP 操作 Discord，支持 bot/webhook/OAuth2 认证**

提供两个共享同一私有核心的 npm 包：`@djsk/discord-cli` 命令行工具与 `@djsk/discord-mcp` MCP 服务器（stdio 与 Streamable HTTP，可作库托管）。核心直接调用 Discord REST API，不依赖 Discord 客户端库。支持三种主要认证档案（bot token、webhook、OAuth2），配置文件含 allowedGuilds/allowedChannels 限制；用户 token（selfbot）默认禁用并提示违反 Discord ToS。文档列出 MCP 工具对 Discord OpenAPI 规格的覆盖情况，未覆盖路由可用 `discord-cli rest` 与可选 `discord_rest` 工具触达。附带供编码 agent 使用的 skill 与 Cloudflare Workers/Vercel 托管示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 MCP 服务器共享同一核心，直接调用 Discord REST API，不依赖 Discord 库
- MCP 服务器支持 stdio 与 Streamable HTTP，可托管到 Cloudflare Workers/Vercel
- bot/webhook/OAuth2 三种认证档案，配置文件支持 guild/channel 白名单限制
- 提供 skills CLI 安装的 agent skill，说明各档案权限与安全规则

## 适用场景

- 在编码 agent 会话中通过 MCP 工具执行 Discord 管理操作
- 用命令行脚本发送通知或管理服务器消息
- 把 MCP 服务器部署到 Cloudflare Workers/Vercel 供远程调用

## 场景标签

 · 领域:开发者工具/消息平台集成

## 证据(README 行号)

> L17: |`@djsk/discord-mcp`|`discord-mcp` MCP server (stdio and Streamable HTTP), and a library to host it|
> L3: > Discord operations from the command line and MCP, with bot, webhook and OAuth2 auth.
> L25: ## Agent skill

## 星数曲线

```mermaid
xychart-beta
    title "otnc/discord-mcp-cli 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 30 --> 92
    line [35, 73, 76, 78, 82, 84, 85, 86, 87, 87]
```

2026-12-12 35 → 2026-12-26 87（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f1fb9fc09814` · [字段定义](../../DATASET.md)*
