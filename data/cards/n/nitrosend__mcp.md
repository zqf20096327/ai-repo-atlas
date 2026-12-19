# nitrosend/mcp

⭐ 169 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/nitrosend/mcp) · [官网](https://nitrosend.com) · 组织维护

**为无 HTTP 传输的 MCP 客户端提供 Nitrosend 邮件营销远程服务器的 stdio 桥**

Nitrosend 是面向 AI agent 的邮件营销平台，远程 MCP 服务器地址为 api.nitrosend.com/mcp（Streamable HTTP + OAuth 2.1）。本仓库额外提供 @nitrosend/mcp stdio 桥接包，供仅支持 stdio 传输的客户端通过 API key 连接，并打包 Claude Desktop 一键扩展。agent 可通过工具撰写/审批/发送营销邮件、构建自动化流程、发送事务邮件、管理联系人与列表、验证域名与查看分析；发送需显式 approve 步骤，支持 Safe Mode。需 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个 MCP 工具覆盖邮件营销全流程：撰写、测试、审批、发送、排程、暂停
- 自动化流程构建（触发器/等待/条件分支）与事务邮件（幂等重试）
- 从 Mailchimp、Klaviyo 等平台迁移列表、退订状态与自动化流程
- OAuth 2.1 登录，远程连接无需 API key；发送前提供垃圾邮件与就绪检查

## 适用场景

- 让 Claude/Cursor 等 agent 帮我撰写并定时发送 newsletter
- 为 Shopify 店铺搭建弃购提醒自动化流程
- 把旧邮件平台的订阅列表迁移过来并重建自动化

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Nitrosend MCP Server: email marketing for AI agents
> L3: Nitrosend is an email marketing platform built for AI agents. Connect it to Claude, ChatGPT, Cursor, Codex, VS Code,
> L9: This repository also ships `@nitrosend/mcp`, an optional stdio bridge for clients that cannot connect to a remote se

## 星数曲线

```mermaid
xychart-beta
    title "nitrosend/mcp 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-19"]
    y-axis "stars" 161 --> 173
    line [162, 163, 168, 169, 171, 172, 171, 170, 169, 169]
```

2026-11-20 162 → 2026-12-19 169（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `84b54acb4ad0` · [字段定义](../../DATASET.md)*
