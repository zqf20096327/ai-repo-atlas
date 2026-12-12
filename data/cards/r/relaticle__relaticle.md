# relaticle/relaticle

⭐ 1,971 · PHP · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/relaticle/relaticle) · [官网](https://relaticle.com) · 组织维护

**给无销售团队的自雇者：AI 代理可直接读写的开源自托管 CRM**

自托管 CRM，内置 MCP 服务器随每次安装分发：通过个人访问令牌或 OAuth 2.1 接入 Claude、ChatGPT 或自有代理，按工作区成员角色对公司、联系人、商机、任务、笔记做增删改查与流水线分析。数据模型支持自定义字段与逐字段加密，多工作区隔离，另提供 REST API。Docker 六容器部署（应用、队列、调度、WebSocket、PostgreSQL、Redis），源码运行需 PHP 8.5+ 与 PostgreSQL 17+。主体 AGPL-3.0，packages/Cloud 另有许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，代理可按成员角色读写单个工作区的全部 CRM 实体
- 个人访问令牌默认只读，写入需逐项勾选 create/update/delete
- 自定义字段（文本/日期/货币/选择/关联）免迁移，支持逐字段加密
- 提供托管云与自托管两种形态，REST API 与 MCP 双通道

## 适用场景

- 让 Claude 或 ChatGPT 通过 MCP 代为查询和更新客户与商机数据
- 一个人维护指定客户名单，无需销售团队
- 自托管 CRM 且数据不出自有服务器

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L25: Relaticle is a self-hosted CRM your AI agents can work in. Connect Claude, ChatGPT, or an open-source model over MC
> L27: The MCP server is part of this repository and ships in every install, hosted or self-hosted. An agent can search, c
> L33: - **Agent-Native Infrastructure** - MCP server and REST API with full CRUD, schema access, activity history, and pi

## 星数曲线

```mermaid
xychart-beta
    title "relaticle/relaticle 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1827 --> 1984
    line [1840, 1844, 1845, 1849, 1850, 1876, 1892, 1910, 1915, 1920, 1922, 1933, 1938, 1942, 1945, 1951, 1954, 1955, 1956, 1955, 1958, 1963, 1970, 1971]
```

2026-11-13 1,840 → 2026-12-12 1,971（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `94e1aee32a19` · [字段定义](../../DATASET.md)*
