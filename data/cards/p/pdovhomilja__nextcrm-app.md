# pdovhomilja/nextcrm-app

⭐ 755 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/pdovhomilja/nextcrm-app) · [官网](https://nextcrm.app) · 个人维护

**可自托管的开源 CRM，内置 MCP 服务器供 AI agent 操作**

基于 Next.js 与 PostgreSQL 的自托管 CRM，覆盖销售管道、项目看板、发票、文档、邮件客户端、营销活动、报表与审计日志。AI 相关机制：内置 MCP 服务器让 Claude、Cursor 等客户端以个人 API token 读写 CRM 记录，权限与团队一致；另有一个在 E2B 沙箱中运行浏览器调研的 agent，自动补全公司字段与联系人。语义搜索依赖 pgvector，支持六种语言。通过 docker compose 一条命令部署，MIT 许可。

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

- 内置 MCP 服务器，agent 可通过个人 API token 读写 CRM 记录
- E2B 沙箱中的浏览器调研 agent 自动补全公司信息与联系人
- 发票、项目、文档、邮件客户端等模块一体集成
- pgvector 关键词与语义搜索及 'Find Similar' 功能

## 适用场景

- 团队自托管 CRM 并管理销售管道、发票与项目
- 让 AI agent 以与团队相同的权限读写 CRM 数据
- 自动调研潜在客户公司信息并补全联系方式

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L25: NextCRM is a CRM you run on your own server, with your data in your own PostgreSQL database. Next to the usual sale
> L27: - **MCP server for AI agents.** Claude, Cursor or your own agent can read and update CRM records with a personal AP

## 星数曲线

```mermaid
xychart-beta
    title "pdovhomilja/nextcrm-app 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 745 --> 756
    line [746, 749, 750, 752, 754, 755, 755]
```

2026-12-02 746 → 2026-12-14 755（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2169cbc1944c` · [字段定义](../../DATASET.md)*
