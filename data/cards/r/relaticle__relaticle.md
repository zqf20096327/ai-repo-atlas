# relaticle/relaticle

⭐ 1,963 · PHP · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/relaticle/relaticle) · [官网](https://relaticle.com) · 组织维护

**自托管 CRM，供 AI agent 通过 MCP 读写客户数据**

基于 Laravel/Filament 的自托管 CRM，管理公司、联系人、商机、任务与笔记，支持自定义字段（含逐字段加密）、REST API 与多工作区隔离。内置 MCP 服务器，可接入 Claude、ChatGPT 或其他支持 MCP 的 agent 读取、写入和分析 CRM 数据；内置 AI 助手 Rela 以提议变更、用户批准后生效的方式操作数据。提供 Docker 六容器部署（应用、队列、调度、WebSocket、PostgreSQL、Redis）与源码安装两种方式，AGPL-3.0 许可（packages/Cloud 除外）。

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

- 内置 MCP 服务器，支持 Claude/ChatGPT/任意 MCP agent 接入
- 自定义字段模型：文本、日期、货币、选项与记录关联，逐字段加密
- REST API 全量 CRUD，含 schema 访问与活动历史
- 多工作区数据隔离与基于角色的权限

## 适用场景

- 没有销售团队的个人或小团队管理固定客户名单
- 让已有 AI agent 直接读取和更新 CRM 数据
- 自托管部署以保证客户数据留在自己服务器上

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L25: Relaticle is a self-hosted CRM your AI agents can work in. Connect Claude, ChatGPT, or an open-source model over MC
> L31: - **Agent-Native Infrastructure** - MCP server and REST API with full CRUD, schema access, activity history, and pi
> L39: Relaticle ships an MCP server, so the agents you already use can work in your CRM.

## 星数曲线

```mermaid
xychart-beta
    title "relaticle/relaticle 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1815 --> 1976
    line [1828, 1833, 1836, 1840, 1844, 1845, 1849, 1850, 1876, 1892, 1910, 1915, 1920, 1922, 1933, 1938, 1942, 1945, 1951, 1954, 1955, 1956, 1955, 1958, 1963]
```

2026-11-10 1,828 → 2026-12-09 1,963（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ce15dec1d594` · [字段定义](../../DATASET.md)*
