# taylorwilsdon/google_workspace_mcp

⭐ 3,711 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/taylorwilsdon/google_workspace_mcp) · [官网](https://workspacemcp.com) · 个人维护

**通过 AI 助手控制 12 项 Google Workspace 服务的 MCP 服务器**

连接 AI 客户端与 Google Workspace 的 MCP 服务器，覆盖 Gmail、Drive、Calendar、Docs、Sheets、Slides、Forms、Tasks、Contacts、Chat、Custom Search、Apps Script，共 120+ 工具；支持 OAuth 2.1 多用户认证、三级工具分层（core/extended/complete）、只读模式、每请求工具集选择，可经 stdio 或 streamable HTTP 运行，提供无状态容器部署与外部 OAuth 网关透传。附带 workspace-cli 命令行工具与面向 Claude Code 等编码代理的 Code Mode。需自建 Google Cloud OAuth 客户端，Chat 服务需 Workspace 账号。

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

- 12 项 Google Workspace 服务、120+ 工具接入单一 MCP 服务器
- OAuth 2.1 多用户认证与 PKCE 客户端接入、域级委派服务账号
- 三级工具分层与 --read-only/--tools/--disabled-tools 上下文控制
- 无状态容器模式与 Valkey/Redis 分布式凭证存储后端

## 适用场景

- 让 Claude/ChatGPT 等 AI 客户端读写邮件、日历与文档
- 企业自托管无遥测的 Workspace AI 接入
- 用 CLI 脚本化调用 Gmail/Drive 工具
- 为团队提供多用户隔离的远程 MCP 部署

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L35: Workspace MCP connects AI assistants to all twelve major Google Workspace services - 120+ tools behind a single MCP
> L15: By leveraging native OAuth 2.1, stateless deployment capability and external auth server & gateway passthrough auth

## 星数曲线

```mermaid
xychart-beta
    title "taylorwilsdon/google_workspace_mcp 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3590 --> 3722
    line [3601, 3605, 3614, 3622, 3631, 3632, 3636, 3642, 3649, 3650, 3655, 3656, 3659, 3665, 3668, 3673, 3674, 3679, 3685, 3687, 3688, 3690, 3691, 3698, 3699, 3702, 3711]
```

2026-12-01 3,601 → 2026-12-30 3,711（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `948062a0fb4b` · [字段定义](../../DATASET.md)*
