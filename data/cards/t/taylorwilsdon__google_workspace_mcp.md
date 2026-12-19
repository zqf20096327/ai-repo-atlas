# taylorwilsdon/google_workspace_mcp

⭐ 3,679 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) · [官网](https://workspacemcp.com) · 个人维护

**让 AI 客户端经 MCP 操作 Google Workspace 十二项服务的服务器**

MCP 服务器与 CLI：通过 OAuth 2.1 多用户认证，将 Gmail、Drive、Calendar、Docs、Sheets、Slides、Forms、Tasks、Contacts、Chat、Custom Search、Apps Script 十二项 Google 服务封装为 120+ 工具，供 Claude Desktop、ChatGPT、Claude Code、Gemini CLI 等 MCP 客户端调用。支持三级渐进工具分层、只读模式、每请求工具集、无状态容器部署、外部 OAuth 网关透传；本地 stdio 与远程 HTTP 均可运行。需自备 Google Cloud OAuth 客户端凭据；Python 3.11+。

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

- 12 项 Google Workspace 服务、120+ 工具，单一 MCP 服务器交付
- OAuth 2.1 多用户认证，支持无状态部署与外部网关身份验证
- core/extended/complete 三级工具分层与只读、禁用工具等细粒度控制
- 附带 workspace-cli 命令行工具与 Code Mode

## 适用场景

- 让 Claude Desktop 或 ChatGPT 直接读写邮件、日历与文档
- 企业自托管无遥测的 Workspace AI 接入，多用户共享一个服务器
- 用 CLI 脚本化批量调用 Workspace 工具

## 场景标签

 · 领域:AI 生态/MCP 工具服务器

## 证据(README 行号)

> L35: Workspace MCP connects AI assistants to all twelve major Google Workspace services - 120+ tools behind a single MCP
> L15: By leveraging native OAuth 2.1, stateless deployment capability and external auth server & gateway passthrough auth

## 星数曲线

```mermaid
xychart-beta
    title "taylorwilsdon/google_workspace_mcp 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3537 --> 3686
    line [3549, 3556, 3560, 3564, 3573, 3585, 3594, 3597, 3598, 3601, 3605, 3614, 3622, 3631, 3632, 3636, 3642, 3649, 3650, 3655, 3656, 3659, 3665, 3668, 3673, 3674]
```

2026-11-20 3,549 → 2026-12-19 3,674（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9c9d42510b07` · [字段定义](../../DATASET.md)*
