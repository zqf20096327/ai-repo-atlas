# pdovhomilja/nextcrm-app

⭐ 755 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/pdovhomilja/nextcrm-app) · [官网](https://nextcrm.app) · 个人维护

**可自托管的开源 CRM，内置 MCP 服务器供 AI agent 读写数据**

NextCRM 是一个自托管 CRM，数据存于用户自己的 PostgreSQL 数据库，除销售管道外覆盖项目管理、开票、文档、邮件与营销活动。AI 相关机制：内置 MCP 服务器使 Claude、Cursor 或自建 agent 通过个人 API token 按相同权限读写 CRM 记录；另含 E2B 沙箱中运行的浏览器调研 agent，可补全公司字段与查找联系人。搜索基于 pgvector 提供关键词与语义检索。通过 docker compose 一条命令启动应用、PostgreSQL、MinIO 与 Inngest，MIT 许可，支持英/捷/德/乌/挪威语。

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

- 内置 MCP 服务器，AI agent 经个人 API token 按权限读写 CRM 记录
- E2B 沙箱中的浏览器调研 agent 自动补全公司字段与联系人
- pgvector 支持的关键词与语义搜索及 Find Similar
- docker compose 一条命令自托管（含 PostgreSQL/MinIO/Inngest）

## 适用场景

- 自托管管理客户、商机、合同与销售管道
- 让 AI agent 通过 MCP 以团队相同权限操作 CRM 数据
- 在 CRM 内直接开票、管理文档与邮件营销活动

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L25: NextCRM is a CRM you run on your own server, with your data in your own PostgreSQL database. Next to the usual sale
> L27: - **MCP server for AI agents.** Claude, Cursor or your own agent can read and update CRM records with a personal AP
> L44: - **MCP server**: tools for every CRM module over streamable HTTP (tools reference).

## 星数曲线

```mermaid
xychart-beta
    title "pdovhomilja/nextcrm-app 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 745 --> 756
    line [746, 749, 750, 752, 754, 755]
```

2026-12-02 746 → 2026-12-13 755（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `e6f829e0aa7f` · [字段定义](../../DATASET.md)*
