# rakutentech/query-craft

⭐ 23 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/rakutentech/query-craft) · 组织维护

**自然语言转 SQL 的查询工具：懂 schema、能执行并展示结果**

基于 Next.js 的 Web 应用：用户连接数据库后，用自然语言提问，应用生成 SQL 并执行、展示查询结果。默认使用 SQLite，可选配置 MySQL 连接；查询历史与连接管理由应用内置保存。支持可选的 GitHub Enterprise OAuth 登录，未认证时有相应的访问处理界面。安装需 Node.js 22.x 以上，通过 clone 仓库、npm install、配置 .env 环境变量后以开发或生产模式运行于 localhost:3000。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言转 SQL，并直接执行查询、展示结果
- 默认 SQLite 零配置，支持 MySQL 连接（提供 schema 初始化脚本）
- 可选 GitHub Enterprise OAuth 认证
- 查询历史与多个数据库连接的管理功能

## 适用场景

- 不写 SQL 直接用中文/英文提问查询数据库
- 为团队内部数据查询工具配置企业登录
- 在本地同时管理多个数据库连接的即席查询

## 场景标签

`数据分析` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L7: - Natural language to SQL conversion
> L83:  - Type your question in natural language
> L84:  - View the generated SQL
> L85:  - Execute the query and see results

## 星数曲线

```mermaid
xychart-beta
    title "rakutentech/query-craft 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-26 23 → 2026-12-31 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d134ccb8130c` · [字段定义](../../DATASET.md)*
