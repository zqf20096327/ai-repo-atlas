# relaticle/relaticle

⭐ 1,986 · PHP · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/relaticle/relaticle) · [官网](https://relaticle.com) · 组织维护

**自托管开源 CRM，供 AI 代理经 MCP 读写客户数据**

基于 Laravel 13、Filament 5 与 PHP 8.5 的自托管 CRM，管理公司、联系人、商机、任务与笔记。内置 MCP 服务器随每次安装附带，支持接入 Claude、ChatGPT 或任意 MCP 代理对单一工作区执行搜索、创建、更新与删除；连接以成员角色权限为准，个人访问令牌可按读/写粒度授权。提供自定义属性（含字段级加密）、REST API、多工作区隔离，AGPL-3.0 许可，支持 Docker 自托管或托管云版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，代理可对 CRM 数据执行完整 CRUD
- 连接按成员角色与令牌权限控制，写操作可要求审批（内置 Rela 助手）
- 自定义属性数据模型，支持字段级加密，无需迁移
- Docker 六容器部署：应用、队列、调度、WebSocket、PostgreSQL、Redis

## 适用场景

- 让 Claude/ChatGPT 等代理直接读取和更新客户与商机数据
- 无销售团队的个人或小团队跟踪指定客户名单
- 自托管部署以保持客户数据留在自有服务器

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L25: Relaticle is a self-hosted CRM your AI agents can work in. Connect Claude, ChatGPT, or an open-source model over MC
> L33: - **Agent-Native Infrastructure** - MCP server and REST API with full CRUD, schema access, activity history, and pi
> L131: Relaticle is open-source software licensed under the AGPL-3.0 license. The one exception is `packages/Cloud`, the 

## 星数曲线

```mermaid
xychart-beta
    title "relaticle/relaticle 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1934 --> 1990
    line [1938, 1942, 1945, 1951, 1954, 1955, 1956, 1955, 1958, 1963, 1970, 1971, 1972, 1973, 1977, 1978, 1980, 1981, 1983, 1985, 1986, 1986]
```

2026-11-27 1,938 → 2026-12-26 1,986（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `612acf162e17` · [字段定义](../../DATASET.md)*
