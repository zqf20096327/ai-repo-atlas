# hostinger/mcp

⭐ 187 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**让 MCP 客户端操作 Hostinger API 的协议服务器**

Hostinger API 的 MCP 服务器：提供托管远程服务器（OAuth 浏览器登录，本地无需安装）与本地 npm 包两种使用方式。包内含统一服务器及 16 个按产品分组的子命令，共 569 个操作（域名、VPS、DNS、WordPress、邮件等），对外暴露 search 与按风险分层的 execute 系列七个工具，支持 stdio 与 Streamable HTTP 两种传输、API Token 与 OAuth 2.0 with PKCE 两种认证，适配 Claude Code、Codex、Gemini CLI、VS Code、Cursor 等 MCP 客户端。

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

- 托管远程服务器（mcp.hostinger.com）经 OAuth 登录即可使用，本地无需安装
- 统一服务器覆盖 569 个操作，另提供 16 个按产品分组的子命令
- 七个工具按 read/write/destructive 风险分层，批量执行支持步骤间参数引用
- 支持 API Token 与 OAuth 2.0 with PKCE，凭据本地存储并自动刷新

## 适用场景

- 在 Claude Code 或 Cursor 中用自然语言管理 Hostinger 域名、VPS 与网站部署
- CI 脚本中通过 API Token 调用 Hostinger 操作
- 托管机构批量管理客户的 WordPress 与虚拟主机资源

## 场景标签

 · 领域:开发工具/API 集成

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L116: Every binary exposes the same seven tools; a scoped binary only searches and executes its own group's operations. 
> L205: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/mcp 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 181 --> 188
    line [182, 183, 184, 186, 187, 187]
```

2026-12-13 182 → 2026-12-27 187（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `597349e774a6` · [字段定义](../../DATASET.md)*
