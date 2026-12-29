# ashev87/propstack-mcp

⭐ 13 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ashev87/propstack-mcp) · [官网](https://www.npmjs.com/package/propstack-mcp-server) · 个人维护

**把 Claude/ChatGPT 等 AI 助手接入 Propstack 房产 CRM 的 MCP 服务器**

以 MCP 服务器形式运行于 Propstack CRM 与 AI 助手之间，提供 64 个工具覆盖联系人管理、房源检索与更新、交易流水线、买家搜索画像匹配、任务与日历、邮件、文档与图片读写及 webhook 管理；附 lead 录入、360 度联系人档案等复合工作流。支持本地 stdio 与远程 Streamable HTTP（带 token 认证）两种模式，可通过 npx/npm 安装或以 docker compose 一键自托管。需 Propstack API key（V1 为主，部分工具走 V2 beta）；README 提示数据会被发送至所连接的 LLM，用户须自行承担 DSGVO 责任。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 64 个 MCP 工具覆盖 Propstack CRM 的联系人、房源、交易、任务、邮件、文档、图片与 webhook
- 支持本地 stdio 与远程 HTTP（token 认证）双模式，可接入桌面、Web 与移动端 Claude
- 复合工作流：lead 一键录入、360 度联系人档案、买卖匹配、降价房源转收购线索
- deploy/ 目录提供含 n8n 与 Caddy HTTPS 的 docker compose 团队自托管方案

## 适用场景

- 通过对话管理房产 CRM 的联系人、房源与交易流水线
- 用自然语言建立买家搜索画像并自动匹配合适房源
- 把外部降价的在售房源一键录入为收购线索
- 团队自托管远程 MCP 服务器供 Claude 网页/移动端使用

## 场景标签

 · 领域:房地产 CRM / AI 助手集成

## 证据(README 行号)

> L1: # Propstack MCP Server
> L3: Connect AI assistants (Claude, ChatGPT) to your Propstack real estate CRM.
> L121: ## Available Tools (64)

## 星数曲线

```mermaid
xychart-beta
    title "ashev87/propstack-mcp 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-16", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4152bef8382e` · [字段定义](../../DATASET.md)*
