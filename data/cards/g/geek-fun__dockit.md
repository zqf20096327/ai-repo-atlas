# geek-fun/dockit

⭐ 1,152 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/geek-fun/dockit) · [官网](https://www.geekfun.club/products/dockit/) · 组织维护 · 中文 README

**多 NoSQL 数据库桌面 GUI 客户端，支持自然语言查询与管理**

基于 Tauri (Rust) 与 Vue 3 构建的原生桌面应用，为 Elasticsearch、OpenSearch、DynamoDB、MongoDB、EasySearch 提供统一的 GUI 客户端，覆盖集群管理、索引/表管理、Monaco 编辑器、查询历史、导入导出（JSON/CSV/JSONL，批量百万级记录）。AI 部分：自然语言生成查询（ES DSL/PartiQL/MongoDB）、schema 检查、对话式 CRUD，破坏性操作有确认门与按源权限控制；凭据经 OS keychain 加密，不外发遥测。提供 MCP Server 供外部 AI 客户端接入，含五级权限配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个桌面应用管理 Elasticsearch/OpenSearch/DynamoDB/MongoDB，支持 ES 1.x–9.x、OpenSearch 1.x–3.x
- 自然语言生成 Elasticsearch DSL、PartiQL、MongoDB 查询，agent 可执行 CRUD 与索引管理
- 通过 @geek-fun/data-studio-mcp 向 MCP 客户端暴露数据库工具，本地 127.0.0.1 桥接且凭据不暴露给 LLM
- 隐私设计：无遥测、本地存储、OS keychain 加密、可完全离线

## 适用场景

- 替代浏览器控制台集中管理多个 ES/OpenSearch/DynamoDB/MongoDB 集群
- 用自然语言生成并执行数据库查询
- 通过 MCP 让 Claude Code/Cursor 等 agent 操作本地数据库
- 集群迁移、备份与开发环境数据填充

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Open-source GUI client for Elasticsearch, OpenSearch, DynamoDB and MongoDB — one native desktop app for all your N
> L20: DocKit replaces browser consoles like Kibana and AWS Console with a single native desktop app. Describe what you ne
> L65: ### Agentic Data Studio

## 星数曲线

```mermaid
xychart-beta
    title "geek-fun/dockit 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1140 --> 1153
    line [1141, 1143, 1144, 1145, 1146, 1145, 1146, 1147, 1149, 1151, 1152]
```

2026-11-01 1,141 → 2026-12-04 1,152（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `9e35248138f5` · [字段定义](../../DATASET.md)*
