# navbuildz/multi-account-gmail-mcp

⭐ 17 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/navbuildz/multi-account-gmail-mcp) · [官网](https://multi-account-gmail-mcp.vercel.app) · 组织维护

**多账号 Gmail MCP 服务器：让 AI 客户端统一读写管理多个邮箱**

基于 Model Context Protocol 的 Gmail 服务器，接入多个 Gmail 账号，向 Claude、Cursor、Windsurf 等 MCP 兼容客户端暴露 9 个工具：跨账号搜索、归档、打标签、起草、发送、批量处理，以及符合 RFC 8058 的一键退订。采用 OAuth 2.0 认证与 AES-256-GCM 加密存储刷新令牌，MCP 端点以密钥路径保护。可部署于 Vercel、Railway、Docker 或自托管，账号数据可存本地卷或 Upstash Redis。需自行完成 Google Cloud 项目与 OAuth 凭据配置。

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

- 一次调用跨多个 Gmail 账号搜索（account="all"）
- 9 个 MCP 工具覆盖读、写、发送与退订全流程
- RFC 8058 一键退订，仅在发件方确认时报告成功
- OAuth 2.0 + AES-256-GCM 令牌加密，最小 Gmail 权限范围

## 适用场景

- 在 Claude/Cursor 中统一管理个人与工作多个 Gmail 收件箱
- 让 AI 代理批量分拣邮件并退订新闻邮件
- 自托管一个开源邮件工具服务供多个 AI 客户端共用

## 场景标签

 · 领域:邮件工具/MCP 基础设施

## 证据(README 行号)

> L5: A Gmail MCP server for multiple accounts: connect two, five or ten Gmail inboxes and search them all in one call. Th
> L35: Model Context Protocol (MCP) is an open standard that lets AI agents and assistants connect to external tools and d
> L37: This Gmail MCP server turns any MCP-compatible AI client into a full-featured email agent.

## 星数曲线

```mermaid
xychart-beta
    title "navbuildz/multi-account-gmail-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-04 16 → 2026-12-19 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7ef8ed9c2a7c` · [字段定义](../../DATASET.md)*
