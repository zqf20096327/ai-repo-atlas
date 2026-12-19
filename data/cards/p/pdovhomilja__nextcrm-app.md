# pdovhomilja/nextcrm-app

⭐ 756 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pdovhomilja/nextcrm-app) · [官网](https://nextcrm.app) · 个人维护

**可自托管的 CRM：内置 MCP 服务器供 AI agent 操作数据**

基于 Next.js 与 PostgreSQL 的自托管 CRM，覆盖销售管道、项目看板、发票、文档、邮件客户端与营销活动等模块，MIT 许可。AI 相关机制包括：内置 MCP 服务器让 Claude、Cursor 等客户端以个人 API token 读写 CRM 记录（Streamable HTTP 传输）；在 E2B 沙箱中运行的 agent 通过真实浏览器调研公司并补全缺失字段与联系人。搜索基于 pgvector 做语义检索。一键 docker compose 启动应用、PostgreSQL、MinIO 与 Inngest。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MCP 服务器，覆盖所有 CRM 模块的工具，经 Streamable HTTP 访问
- E2B 沙箱中的 agent 用真实浏览器调研公司并补全字段与联系人
- keyword 与 pgvector 语义搜索，含 Find Similar
- docker compose 一条命令启动应用、PostgreSQL、MinIO 与 Inngest

## 适用场景

- 自托管管理客户、线索、商机与合同
- 让 AI agent 以与团队相同的权限读写 CRM 数据
- 在同一系统内开票与管理项目任务
- 跨 CRM 记录做语义搜索与相似记录查找

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L25: NextCRM is a CRM you run on your own server, with your data in your own PostgreSQL database. Next to the usual sale
> L27: - **MCP server for AI agents.** Claude, Cursor or your own agent can read and update CRM records with a personal AP
> L34: - **CRM**: accounts, contacts, leads, opportunities, contracts, products, targets and target lists.

## 星数曲线

```mermaid
xychart-beta
    title "pdovhomilja/nextcrm-app 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 745 --> 757
    line [746, 749, 750, 752, 754, 755, 756, 755, 756, 756]
```

2026-12-02 746 → 2026-12-19 756（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d120f030c2af` · [字段定义](../../DATASET.md)*
