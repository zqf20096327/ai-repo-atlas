# relaticle/relaticle

⭐ 1,970 · PHP · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/relaticle/relaticle) · [官网](https://relaticle.com) · 组织维护

**AI 代理可读写自托管 CRM，内置 MCP 服务器**

Relaticle 是自托管的客户关系管理系统，管理公司、联系人、商机、任务与笔记。仓库内置 MCP 服务器与 REST API，代理连接后可按成员角色在单一工作区内执行增删改查；自定义字段支持文本、日期、货币、选项及记录关联并提供按字段加密；多工作区隔离配合基于角色的权限。技术栈为 Laravel 13/Filament 5/PHP 8.5。内置 AI 助手 Rela 在写入前需用户批准，MCP 写入则即时生效。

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

- MCP 服务器随每次安装发布，支持 Streamable HTTP、OAuth 2.1 或个人访问令牌接入
- 个人访问令牌默认只读，需勾选才开放创建、更新或删除
- 内置 AI 助手 Rela 提议变更并在用户批准后应用
- 自定义字段免迁移、按字段加密，多工作区角色隔离

## 适用场景

- 无销售团队时用 AI 代理维护客户与商机数据
- 通过 Claude 或 ChatGPT 对话式查询和更新 CRM 记录
- 自托管部署以保证客户数据留在自己的服务器上

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L25: Relaticle is a self-hosted CRM your AI agents can work in. Connect Claude, ChatGPT, or an open-source model over MC
> L33: - **Agent-Native Infrastructure** - MCP server and REST API with full CRUD, schema access, activity history, and pi
> L37: - **Privacy-First** - Self-hosted, AGPL-3.0, your data stays on your server

## 星数曲线

```mermaid
xychart-beta
    title "relaticle/relaticle 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1823 --> 1983
    line [1836, 1840, 1844, 1845, 1849, 1850, 1876, 1892, 1910, 1915, 1920, 1922, 1933, 1938, 1942, 1945, 1951, 1954, 1955, 1956, 1955, 1958, 1963, 1970, 1970]
```

2026-11-12 1,836 → 2026-12-11 1,970（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5590854df445` · [字段定义](../../DATASET.md)*
