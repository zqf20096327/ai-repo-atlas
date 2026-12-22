# hostinger/mcp

⭐ 186 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**把 Hostinger API 封装为 MCP server 供 AI 客户端调用**

Hostinger 官方发布的 Model Context Protocol server，把 Hostinger API 的 555 个操作以 MCP 工具形式暴露给 Claude Code、Codex、Gemini CLI、Cursor 等 MCP 兼容客户端。提供托管远程服务器（OAuth 浏览器登录，无需本地安装）与本地 npm 包两种方式；本地支持 stdio 与 HTTP 两种传输、API Token 或 OAuth 2.0 + PKCE 认证，并按产品域（域名、VPS、DNS、WordPress 等）提供多个范围化二进制。工具按 read/write/destructive 风险分级执行，支持批量执行与步骤间参数引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管远程服务器支持 OAuth 浏览器登录，无需本地安装
- 统一 server 覆盖 555 个 API 操作，另按域名/VPS/WordPress 等 16 个域提供范围化二进制
- 工具按 read/write/destructive 三级风险分层，读可一次批准、破坏性操作单独确认
- 支持 stdio 与 Streamable HTTP 传输及批量执行（最多 20 个操作按序运行）

## 适用场景

- 在 Claude Code 或 Cursor 中用自然语言管理我的 Hostinger 域名、VPS 与网站部署
- 在 CI 脚本中用 API Token 调用 Hostinger 操作
- 通过 MCP 客户端批量执行 DNS、邮箱、WordPress 等 Hostinger 资源配置

## 场景标签

 · 领域:开发者工具/云服务 API 接入

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L98: - `hostinger-api-mcp` — unified server over every operation (555 total)
> L205: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/mcp 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-22"]
    y-axis "stars" 181 --> 187
    line [182, 183, 184, 186, 186]
```

2026-12-13 182 → 2026-12-22 186（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b7302f089c2c` · [字段定义](../../DATASET.md)*
