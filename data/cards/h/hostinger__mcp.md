# hostinger/mcp

⭐ 184 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**把 Hostinger API 暴露为 MCP 服务器的官方 npm 包**

Hostinger 官方的 Model Context Protocol 服务器，将 Hostinger API 的 503 个操作（VPS、域名、DNS、邮件、托管、计费、WordPress 等 17 个分组）暴露给 MCP 兼容客户端。提供托管远程服务器（OAuth 浏览器登录、免本地安装）与本地 npm 包两种路径，后者支持 API Token 用于 CI/脚本场景。每个服务器暴露 7 个工具：按关键词搜索操作、按读/写/破坏性风险分层执行、以及最多 20 步的批量顺序执行。需要 Node.js 24 及以上。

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

- 17 个分组二进制，共 503 个 API 操作可被 MCP 客户端搜索与执行
- 按 read/write/destructive 三层风险分级执行并强制确认更高风险操作
- 支持 OAuth 2.0 with PKCE 与 API Token 两种认证方式
- 提供托管远程服务器（Streamable HTTP + OAuth），本地无需安装

## 适用场景

- 在 Claude Code、Cursor 等 MCP 客户端中用自然语言管理 VPS、域名与 DNS
- 在 CI 脚本中用 API Token 调用 Hostinger API 操作
- 批量部署 Agency Plan 静态网站或 PHP 应用

## 场景标签

 · 领域:AI 工具集成/主机服务 API

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L98: - `hostinger-api-mcp` — unified server over every operation (503 total)
> L205: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/mcp 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 181 --> 185
    line [182, 183, 184]
```

2026-12-13 182 → 2026-12-17 184（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ab6083f61d99` · [字段定义](../../DATASET.md)*
