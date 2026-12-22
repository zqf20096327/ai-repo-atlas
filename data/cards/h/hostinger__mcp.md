# hostinger/mcp

⭐ 186 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hostinger/mcp) · [官网](https://developers.hostinger.com) · 组织维护

**面向 MCP 客户端的 Hostinger API 服务器**

将 Hostinger API 暴露为 Model Context Protocol 服务器的 npm 包，提供托管远程服务器（mcp.hostinger.com，OAuth 登录）与本地运行两种方式。本地版支持 API Token 与 OAuth 2.0 + PKCE 两种认证、stdio 与 Streamable HTTP 两种传输，安装后提供统一服务器及 17 个按产品分组的二进制（共 561 个操作），统一暴露 search 与按风险分层的 execute/multi-execute 七个工具。需要 Node.js 24 或更高版本。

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

- 托管远程服务器（OAuth 浏览器登录，无需本地安装）与本地 npm 包两种使用方式
- 17 个按产品分组的 MCP 二进制，覆盖 hosting/VPS/dns/domains/mail 等 561 个操作
- search + execute 按读/写/破坏性风险分层执行，批量执行最多 20 步并在失败处停止
- API Token 与 OAuth 2.0 PKCE 双认证，凭证在本地以 0600 权限存储

## 适用场景

- 在 Claude Code、Codex、Gemini CLI、Cursor 等 MCP 客户端中用自然语言管理 Hostinger 主机与域名
- 在 CI 脚本中用 API Token 调用 Hostinger 操作
- 批量执行多步 Hostinger 运维操作（如部署静态站点）

## 场景标签

 · 领域:开发者工具/MCP 生态

## 证据(README 行号)

> L3: Model Context Protocol (MCP) server for Hostinger API.
> L98: - `hostinger-api-mcp` — unified server over every operation (561 total)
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9c3adf06b0c9` · [字段定义](../../DATASET.md)*
