# taylorwilsdon/google_workspace_mcp

⭐ 3,665 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) · [官网](https://workspacemcp.com) · 个人维护

**连接 AI 助手与 Google Workspace 十二项服务的 MCP 服务器**

一个 MCP 服务器，通过 120+ 工具将 AI 客户端接入 Gmail、Drive、Calendar、Docs、Sheets、Slides、Forms、Tasks、Contacts、Chat、Custom Search、Apps Script 十二项 Google Workspace 服务。支持 OAuth 2.1 多用户认证、PKCE 模式、三级工具分层（core/extended/complete）、只读模式与每请求工具集；本地以 stdio 运行，远程走 streamable HTTP，提供无状态容器部署、服务账号域级委托与可选 OTel 追踪。附带 CLI 工具，需 Python 3.11+ 与自建 Google OAuth 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 120+ 工具覆盖十二项 Google Workspace 服务
- OAuth 2.1 多用户认证与 PKCE 无密钥客户端连接
- 三级工具分层（core/extended/complete）与只读模式
- 支持 stdio 本地运行与 streamable HTTP 远程部署

## 适用场景

- 让 Claude Desktop、ChatGPT 等 MCP 客户端操作 Gmail 与日历
- 企业自托管多用户 Workspace 访问，凭据留在自己环境内
- 通过 CLI 脚本化调用 Workspace 工具（如列出未读邮件）
- 锁定环境下以无状态容器模式部署

## 场景标签

 · 领域:AI 生态/工具集成

## 证据(README 行号)

> L10: *Full natural language control over Google Calendar, Drive, Gmail, Docs, Sheets, Slides, Forms, Tasks, Contacts, an
> L35: Workspace MCP connects AI assistants to all twelve major Google Workspace services - 120+ tools behind a single MCP

## 星数曲线

```mermaid
xychart-beta
    title "taylorwilsdon/google_workspace_mcp 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3517 --> 3678
    line [3530, 3538, 3544, 3549, 3556, 3560, 3564, 3573, 3585, 3594, 3597, 3598, 3601, 3605, 3614, 3622, 3631, 3632, 3636, 3642, 3649, 3650, 3655, 3656, 3659, 3665]
```

2026-11-17 3,530 → 2026-12-16 3,665（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0ce939c33482` · [字段定义](../../DATASET.md)*
