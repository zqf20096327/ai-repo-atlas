# infaton/MCP35

⭐ 49 · 1C Enterprise · MIT · 推送 2026-12-07 · [GitHub](https://github.com/infaton/MCP35) · [官网](https://infaton.ru) · 组织维护

**给 AI 助手提供 94 个工具以访问 1C:Enterprise ERP 数据的 MCP 服务器**

部署在 1С:Предприятие 侧的 MCP 服务器（JSON-RPC 2.0），提供 94 个工具让 AI 客户端读写 1С 数据库：元数据查询、数据读取、CRUD、代码执行、报表（СКД）、管理、集成与会计审计等分组。以 1С 扩展（由 Module.bsl 构建 .cfe）运行于 HTTP Basic Auth，另附 Node.js stdio 包装供 Claude Desktop/Cursor 等客户端接入。要求 1С 平台 8.3.20+，适配 ERP 2.5、УПП 1.3、Бухгалтерия 3.0、УТ 11、КА 2。MIT 许可，是 INFATON 平台（数字孪生/ChatMCP）的组成部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 94 个工具覆盖元数据、CRUD、代码执行、报表、权限审计等 8 个分组
- 双传输方式：1С HTTP 服务（Basic Auth）与 Node.js stdio 包装（index.mjs）
- 支持按工具白名单过滤（ONEC_ALLOWED_TOOLS）与批量执行、变更获取（CDC）
- 兼容 MCP 协议 2024-11-05，可从源码构建 .cfe 扩展

## 适用场景

- 让 AI 助手查询和操作公司 1С:ERP 中的账务与业务数据
- 通过 Claude Desktop 或 Cursor 以自然语言管理 1С 文档与 справочник
- 为 ERP 数据生成报表、审计权限与查找重复记录

## 场景标签

 · 领域:企业 ERP / LLM 工具接入

## 证据(README 行号)

> L5: **Model Context Protocol (MCP)** — сервер на стороне 1С:Предприятие, предоставляющий **94 инструмента** для взаимоде
> L14: INFATON MCP Server — движок доступа AI к 1С в продуктах платформы INFATON:

## 星数曲线

```mermaid
xychart-beta
    title "infaton/MCP35 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-21", "2026-12-23"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-24 48 → 2026-12-23 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ce1d9414895e` · [字段定义](../../DATASET.md)*
