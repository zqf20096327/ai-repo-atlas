# geek-fun/dockit

⭐ 1,152 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/geek-fun/dockit) · [官网](https://www.geekfun.club/products/dockit/) · 组织维护 · 中文 README

**NoSQL 桌面 GUI 客户端：管理 ES/DynamoDB/Mongo 并自然语言查询**

基于 Tauri 的原生桌面应用，为 Elasticsearch、OpenSearch、DynamoDB、MongoDB、EasySearch 提供统一 GUI：连接管理、Monaco 编辑器查询、集群/索引/表管理、监控、查询历史与 JSON/CSV 导入导出。AI 部分：自然语言生成 ES DSL/PartiQL/MongoDB 查询、agent 执行 CRUD 与建索引、破坏性操作确认门，凭据不暴露给 LLM；另通过 @geek-fun/data-studio-mcp 让 MCP 客户端操作数据库。隐私方面无遥测、本地存储、系统钥匙串加密。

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

- 自然语言到 Elasticsearch DSL、PartiQL、MongoDB 查询的生成
- MCP 服务器（@geek-fun/data-studio-mcp）供 Claude Code/Cursor 等客户端连接
- 无遥测、本地存储、OS 钥匙串加密，支持完全离线
- 支持 Elasticsearch 1.x–9.x、OpenSearch 1.x–3.x，DynamoDB Local 离线开发

## 适用场景

- 用一个桌面客户端管理多个 Elasticsearch/OpenSearch/MongoDB/DynamoDB 连接
- 用自然语言生成并执行数据库查询与文档增删改
- 通过 MCP 让 AI 编码助手查询和操作本地数据库
- 无遥测的内网/离线环境下做集群运维与数据迁移

## 场景标签

`代码生成` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Open-source GUI client for Elasticsearch, OpenSearch, DynamoDB and MongoDB — one native desktop app for all your N
> L20: DocKit replaces browser consoles like Kibana and AWS Console with a single native desktop app. Describe what you ne
> L67: Describe what you need in natural language — the agent writes queries, inspects schemas, updates documents, deletes

## 星数曲线

```mermaid
xychart-beta
    title "geek-fun/dockit 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1140 --> 1153
    line [1141, 1143, 1144, 1145, 1146, 1145, 1146, 1147, 1149, 1151, 1152, 1152]
```

2026-11-02 1,141 → 2026-12-05 1,152（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `7df183058159` · [字段定义](../../DATASET.md)*
