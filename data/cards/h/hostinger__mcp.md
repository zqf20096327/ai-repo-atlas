# hostinger/mcp

⭐ 184 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**面向 MCP 客户端的 Hostinger API 服务器：用 AI 管理域名/VPS 等**

Hostinger API 的 MCP 服务器实现，提供托管远程服务器与本地 npm 包两种接入方式。本地包含 18 个二进制命令，按 hosting、VPS、DNS、domains、billing、wordpress 等产品域拆分，共 552 个操作，统一暴露 search 与按风险分层的 execute 工具，支持批量执行与 $steps 参数引用。认证支持 OAuth 2.0 with PKCE 浏览器登录或 HOSTINGER_API_TOKEN 环境变量；stdio 与 Streamable HTTP 两种传输模式。需 Node.js 24 及以上。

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

- 提供托管远程服务器（mcp.hostinger.com，OAuth 登录，无需本地安装）
- 本地包含 18 个二进制，覆盖 552 个 Hostinger API 操作
- 7 个工具按 read/write/destructive 风险分层控制执行权限
- 支持 API Token 与 OAuth 2.0 PKCE 两种认证方式

## 适用场景

- 在 Claude Code / Cursor 中用自然语言管理 Hostinger VPS、域名与 DNS
- CI 脚本中用 API Token 调用 Hostinger 操作
- 批量部署静态站点或 PHP 应用到托管主机

## 场景标签

 · 领域:云服务/MCP 服务器

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L98: - `hostinger-api-mcp` — unified server over every operation (552 total)
> L205: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/mcp 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 181 --> 185
    line [182, 183, 184, 184]
```

2026-12-13 182 → 2026-12-18 184（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5d51e7a022ff` · [字段定义](../../DATASET.md)*
