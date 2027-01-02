# ravenwits/mcp-server-arangodb

⭐ 46 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ravenwits/mcp-server-arangodb) · 个人维护

**给 AI 客户端接入 ArangoDB 的 MCP 服务器**

基于 TypeScript 的 Model Context Protocol 服务器，为 MCP 客户端提供 ArangoDB 数据库操作工具集，覆盖 AQL 查询、集合/文档/索引管理、ArangoSearch 视图与分析器、图遍历与最短路径、JSON 备份等 30 余个工具。内置查询防护：只读查询有 64 MiB 内存、30 秒运行时上限，写入操作需确认参数。通过环境变量配置连接。README 声明仅用于本地开发环境，明确不建议连接生产数据库。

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

- 提供查询、集合、文档、索引、ArangoSearch、图、备份等分类的 30+ 个 MCP 工具
- 只读查询内置内存与运行时上限、并发限制与结果体积限制
- 备份路径含防绝对路径、目录穿越与符号链接逃逸的校验
- 给出 VSCode/Claude Desktop/OpenCode/Cline 等客户端的配置方法

## 适用场景

- 在 Claude Desktop 或 VSCode 中用自然语言查询和操作 ArangoDB
- 让 AI 客户端浏览数据库结构、执行只读分析查询
- 通过 AI 助手管理集合、索引与 ArangoSearch 视图

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A Model Context Protocol server for ArangoDB
> L7: This is a TypeScript-based MCP server that provides database interaction capabilities through ArangoDB. It implement
> L47: All tools return JSON text and `structuredContent` when successful. Read-heavy tools expose bounded `limit` paramet

## 星数曲线

```mermaid
xychart-beta
    title "ravenwits/mcp-server-arangodb 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-04 46 → 2027-01-02 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d679cd46d513` · [字段定义](../../DATASET.md)*
