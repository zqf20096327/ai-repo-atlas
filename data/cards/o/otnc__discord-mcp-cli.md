# otnc/discord-mcp-cli

⭐ 82 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/otnc/discord-mcp-cli) · 个人维护 · 中文 README

**面向 CLI 与 MCP 的 Discord 操作工具：bot/webhook/OAuth2 认证**

提供两个 npm 包：`discord-cli` 命令行工具与 `discord-mcp` MCP 服务器（支持 stdio 与 Streamable HTTP 传输，也可作为库自托管）。两者共享一个直接调用 Discord REST API 的私有核心，不依赖 Discord 库。认证支持 bot token、webhook、OAuth2 三种命名 profile，通过共享配置文件管理，并可用 allowedGuilds/allowedChannels 限制作用范围；附带 `discord-cli rest` 与可选 `discord_rest` 工具覆盖 OpenAPI 规范之外的其余操作。要求 Node.js >= 22.13。另提供 agent skill 供编码 agent 学习安全用法。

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

- CLI 与 MCP server 两个 npm 包共享同一核心
- 直接调用 Discord REST API，不依赖 Discord 库
- bot/webhook/OAuth2 三种命名 profile，支持 allowedGuilds/allowedChannels 限制
- 提供 agent skill 与 Cloudflare Workers/Vercel 托管示例

## 适用场景

- 在命令行或 MCP 客户端中执行 Discord 服务器与消息操作
- 让编码 agent 通过 skill 安全地使用 Discord 工具
- 用 webhook 无 bot 账号发送频道通知

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > Discord operations from the command line and MCP, with bot, webhook and OAuth2 auth.
> L14: |`@djsk/discord-mcp`|`discord-mcp` MCP server (stdio and Streamable HTTP), and a library to host it|

## 星数曲线

```mermaid
xychart-beta
    title "otnc/discord-mcp-cli 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 31 --> 86
    line [35, 73, 76, 78, 82, 82]
```

2026-12-12 35 → 2026-12-17 82（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2850304bf903` · [字段定义](../../DATASET.md)*
