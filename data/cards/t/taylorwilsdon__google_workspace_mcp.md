# taylorwilsdon/google_workspace_mcp

⭐ 3,688 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) · [官网](https://workspacemcp.com) · 个人维护

**让 AI 客户端通过 MCP 操作 Google Workspace 十二项服务的服务器**

MCP 服务器兼 CLI 工具，将 Gmail、Drive、Calendar、Docs、Sheets、Slides、Forms、Tasks、Contacts、Chat、Custom Search、Apps Script 共 120+ 工具暴露给 MCP 客户端。支持 OAuth 2.1 多用户认证、三级工具分层（core/extended/complete）、只读模式、无状态容器部署；本地以 stdio 运行，远程以 streamable HTTP 提供。MIT 许可，声明默认无遥测，需用户自建 Google Cloud OAuth 凭据。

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

- 12 项 Google Workspace 服务、120+ 工具经由单一 MCP 服务器提供
- OAuth 2.1 多用户认证与 PKCE 客户端接入模式
- 三级工具分层与 --tools/--read-only/--disabled-tools 精细控制
- 无状态容器模式与 Dockerfile 部署

## 适用场景

- 在 Claude Desktop 或 ChatGPT 中用自然语言收发邮件、管理日历
- 团队自托管多用户 Google Workspace 的 AI 接入网关
- 用 workspace-cli 在脚本中调用已认证的 Workspace 工具
- 在受限容器环境中以无状态模式运行服务

## 场景标签

 · 领域:AI 工具集成/办公自动化

## 证据(README 行号)

> L10: *Full natural language control over Google Calendar, Drive, Gmail, Docs, Sheets, Slides, Forms, Tasks, Contacts, an
> L35: Workspace MCP connects AI assistants to all twelve major Google Workspace services - 120+ tools behind a single MCP

## 星数曲线

```mermaid
xychart-beta
    title "taylorwilsdon/google_workspace_mcp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3552 --> 3700
    line [3564, 3573, 3585, 3594, 3597, 3598, 3601, 3605, 3614, 3622, 3631, 3632, 3636, 3642, 3649, 3650, 3655, 3656, 3659, 3665, 3668, 3673, 3674, 3679, 3685, 3687, 3688]
```

2026-11-24 3,564 → 2026-12-23 3,688（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4982c238eda1` · [字段定义](../../DATASET.md)*
