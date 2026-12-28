# pdovhomilja/nextcrm-app

⭐ 764 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pdovhomilja/nextcrm-app) · [官网](https://nextcrm.app) · 组织维护

**可自托管的开源 CRM：内置 MCP 服务器供 AI agent 访问数据**

NextCRM 是部署在自有服务器上的 CRM，数据存于用户自己的 PostgreSQL 数据库；除销售管线外覆盖项目、发票、文档与邮件。AI 相关机制包括内置 MCP 服务器（Streamable HTTP 传输，配合个人 API token，权限与团队一致），以及 E2B 沙箱中的 agent 浏览器调研并补全公司字段。通过 docker compose 一条命令启动应用、PostgreSQL/pgvector、MinIO 与 Inngest；MIT 许可，基于 Next.js 可自由修改扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，AI agent 可用个人 API token 读写 CRM 记录
- E2B 沙箱 agent 通过真实浏览器调研公司、补全字段与联系人
- docker compose up 一键自托管（含 pgvector、MinIO、Inngest）
- pgvector 语义搜索与跨模块 Find Similar

## 适用场景

- 在自己服务器上管理客户、商机、合同与发票
- 让 Claude/Cursor 等 agent 以与团队相同的权限操作 CRM 数据
- 自动化公司信息补全与联系人查找
- 在 CRM 内直接开具多币种发票而无需独立计费工具

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L25: NextCRM is a CRM you run on your own server, with your data in your own PostgreSQL database. Next to the usual sale
> L27: - **MCP server for AI agents.** Claude, Cursor or your own agent can read and update CRM records with a personal AP
> L44: - **MCP server**: tools for every CRM module over streamable HTTP (tools reference).

## 星数曲线

```mermaid
xychart-beta
    title "pdovhomilja/nextcrm-app 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 745 --> 765
    line [746, 749, 750, 752, 754, 755, 756, 755, 756, 758, 759, 760, 761, 762, 764, 764]
```

2026-12-02 746 → 2026-12-28 764（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `55987f7c70fe` · [字段定义](../../DATASET.md)*
