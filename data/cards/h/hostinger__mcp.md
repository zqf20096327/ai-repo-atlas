# hostinger/mcp

⭐ 186 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**把 Hostinger API 暴露为 MCP 服务器的 Node 包**

Hostinger 官方的 Model Context Protocol 服务器，将 Hostinger API 的 564 个操作以 MCP 工具形式提供给兼容客户端。提供两种使用路径：托管的远程服务器（OAuth 浏览器登录，无需本地安装）与本地的 npm 包（支持 API Token 或 OAuth 2.0 with PKCE）。包含统一入口及 17 个按产品分组的二进制（VPS、域名、DNS、WordPress 等），每个暴露 search 与按风险分级的 execute 工具，破坏性操作需更高权限工具执行。支持 stdio 与 Streamable HTTP 两种传输模式。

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

- 统一服务器覆盖 564 个 API 操作，另提供 17 个按产品分组的独立二进制
- 七工具设计：search 检索操作，execute 按读/写/破坏性三级风险分层
- 支持 API Token 与 OAuth 2.0 with PKCE 两种认证，凭据本地存储
- 托管远程服务器支持 Claude Code、Codex、Gemini CLI、VS Code、Cursor 客户端接入

## 适用场景

- 在 Claude Code 等 MCP 客户端中用自然语言管理 Hostinger VPS、域名与 DNS
- 在 CI 脚本中通过 API Token 调用 Hostinger 运维操作
- 部署静态站点或 PHP 应用到 Agency 托管方案
- 批量按顺序执行多个操作并在失败时停止

## 场景标签

 · 领域:云计算/主机托管 API 工具

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L205: This server implements the Model Context Protocol (MCP) and can be used with any MCP-compatible consumer.
> L116: Every binary exposes the same seven tools; a scoped binary only searches and executes its own group's operations. 

## 星数曲线

```mermaid
xychart-beta
    title "hostinger/mcp 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 181 --> 187
    line [182, 183, 184, 186, 186]
```

2026-12-13 182 → 2026-12-24 186（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8533b8af7467` · [字段定义](../../DATASET.md)*
