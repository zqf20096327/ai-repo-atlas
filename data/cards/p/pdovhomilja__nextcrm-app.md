# pdovhomilja/nextcrm-app

⭐ 761 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pdovhomilja/nextcrm-app) · [官网](https://nextcrm.app) · 个人维护

**可自托管的开源 AI CRM：销售流程+发票+AI代理接入**

自托管 CRM，数据存于用户自己的 PostgreSQL 数据库，覆盖销售管线及配套工作：项目看板、发票/信用票据/形式发票、文档存储（MinIO/S3）、IMAP/SMTP 邮箱接入、邮件营销、报表与审计日志。AI 相关机制：内置 MCP 服务器让 Claude、Cursor 等代理经个人 API token 读写 CRM 记录（Streamable HTTP 传输），E2B 沙箱中的代理可浏览器调研公司并补全字段；pgvector 提供语义搜索。docker compose 一条命令启动应用及全部依赖，MIT 许可，支持多语言界面。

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

- 内置 MCP 服务器：AI 代理经 API token 按权限读写各 CRM 模块
- E2B 沙箱代理浏览器调研公司、补全字段与联系人
- 发票/信用票据/形式发票/收款凭证与多币种、PDF 导出
- pgvector 关键词+语义搜索与 Find Similar

## 适用场景

- 团队自托管 CRM 并管理销售管线、客户与合同
- 用 CRM 账户直接开票，省去独立计费工具
- 让 AI 代理以与团队相同的权限操作 CRM 数据
- 对客户与商机做语义搜索和相似记录查找

## 场景标签

`语义搜索` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The open-source, AI-native CRM you can self-host
> L25: NextCRM is a CRM you run on your own server, with your data in your own PostgreSQL database. Next to the usual sale
> L30: - **Self-host with one command.** `docker compose up` starts the app, PostgreSQL with pgvector, MinIO and Inngest.

## 星数曲线

```mermaid
xychart-beta
    title "pdovhomilja/nextcrm-app 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 745 --> 762
    line [746, 749, 750, 752, 754, 755, 756, 755, 756, 758, 759, 760, 761]
```

2026-12-02 746 → 2026-12-24 761（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3b91b82c4230` · [字段定义](../../DATASET.md)*
