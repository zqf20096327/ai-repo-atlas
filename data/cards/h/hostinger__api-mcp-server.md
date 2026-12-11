# hostinger/api-mcp-server

⭐ 181 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/hostinger/api-mcp-server) · [官网](https://developers.hostinger.com) · 组织维护

**让 AI 客户端通过 MCP 执行 Hostinger API 操作的服务器**

Hostinger 官方的 Model Context Protocol 服务器，将 Hostinger API 的 430 个操作（覆盖 VPS、域名、DNS、邮件、WordPress、托管、计费等 14 个分组）暴露给 MCP 兼容客户端，提供 search、execute、multi-execute 三个工具。支持连接 Hostinger 托管的远程服务器（OAuth 授权）或本地安装（npm 全局安装、多平台二进制）；鉴权支持 API Token 与 OAuth 2.0 + PKCE 两种方式；传输支持 stdio 与 Streamable HTTP。要求 Node.js 24+。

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

- 统一服务器暴露 Hostinger API 全部 430 个操作，另有 13 个按分组的二进制
- search / execute / multi-execute 三工具模型，multi-execute 支持最多 20 步顺序执行
- API Token 与 OAuth 2.0 + PKCE 两种鉴权，凭据本地存储并自动刷新
- 提供托管远程服务器（https://mcp.hostinger.com）免本地安装接入方式

## 适用场景

- 在 Claude Code 或 Cursor 中用自然语言管理 Hostinger VPS、域名与 DNS
- 通过 multi-execute 编排多步 API 操作完成部署流程
- 在 CI/脚本中用 API Token 方式调用 Hostinger API

## 场景标签

 · 领域:开发者工具/API 集成

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L73: - `hostinger-api-mcp` — unified server over every operation (430 total)
> L177: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/api-mcp-server 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 170 --> 182
    line [171, 172, 173, 174, 176, 177, 178, 179, 180, 181, 181]
```

2026-11-12 171 → 2026-12-11 181（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ccd88052bb32` · [字段定义](../../DATASET.md)*
