# geek-fun/dockit

⭐ 1,153 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/geek-fun/dockit) · [官网](https://www.geekfun.club/products/dockit/) · 组织维护

**给开发者的多 NoSQL 数据库桌面 GUI 客户端**

基于 Tauri 的原生桌面应用，统一连接管理 Elasticsearch、OpenSearch、DynamoDB、MongoDB 与 EasySearch：提供 Monaco 编辑器查询、集群/索引/表管理、查询历史、JSON/CSV/JSONL 导入导出与监控面板。内置 Agent 可由自然语言生成 ES DSL、PartiQL、MongoDB 查询并执行 CRUD，自带危险操作确认与凭据隔离机制；通过本地 MCP 服务器（127.0.0.1 桥接、分级权限）供外部 MCP 客户端操作数据库。提供 macOS/Windows/Linux 安装包，无遥测、可离线运行。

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

- 自然语言生成 Elasticsearch DSL、PartiQL、MongoDB 查询
- MCP 服务器（@geek-fun/data-studio-mcp）暴露本地桥接与分级权限
- 支持 Elasticsearch 1.x–9.x、OpenSearch 1.x–3.x、DynamoDB Local 离线开发
- 无遥测、凭据存于 OS keychain、可完全离线

## 适用场景

- 用一个桌面客户端管理 Elasticsearch/OpenSearch/MongoDB/DynamoDB
- 在 Kibana、AWS Console 之外进行集群监控与索引管理
- 通过对话让 agent 生成查询、检查 schema、批量操作数据
- 让 Claude Code/Cursor 等 MCP 客户端安全访问本地数据库连接

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Open-source GUI client for Elasticsearch, OpenSearch, DynamoDB and MongoDB — one native desktop app for all your N
> L20: DocKit replaces browser consoles like Kibana and AWS Console with a single native desktop app. Describe what you ne
> L67: Describe what you need in natural language — the agent writes queries, inspects schemas, updates documents, deletes

## 星数曲线

```mermaid
xychart-beta
    title "geek-fun/dockit 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1142 --> 1154
    line [1143, 1144, 1145, 1146, 1145, 1146, 1147, 1149, 1151, 1152, 1153, 1153]
```

2026-11-13 1,143 → 2026-12-12 1,153（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `863e3ee0ad31` · [字段定义](../../DATASET.md)*
