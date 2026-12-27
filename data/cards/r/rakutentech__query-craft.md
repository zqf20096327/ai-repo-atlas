# rakutentech/query-craft

⭐ 23 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rakutentech/query-craft) · 组织维护

**自然语言查询数据库的 SQL 生成 Web 工具**

QueryCraft 是一个 Web 应用：用户连接自己的数据库（默认 SQLite，可选 MySQL），以自然语言输入问题，应用生成 SQL 并执行、展示查询结果，附带查询历史管理。基于 Next.js 构建，通过 npm 安装依赖后以开发服务器运行；可选接入 GitHub Enterprise 做 OAuth 登录，未登录场景可直接使用。README 未说明所用 LLM 的配置方式，仅预留 .env 环境变量配置。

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

- 自然语言输入生成 SQL 并执行展示结果
- 支持 SQLite（默认）与 MySQL 连接
- 可选 GitHub Enterprise OAuth 认证
- 查询历史与管理功能

## 适用场景

- 不熟 SQL 的团队成员直接用中文/英文提问查数据库
- 给内部数据库加一层带登录的自然语言查询入口
- 管理并复用历史查询记录

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A powerful database query tool that supports natural language to SQL conversion.
> L7: - Natural language to SQL conversion
> L83:  - Type your question in natural language

## 星数曲线

```mermaid
xychart-beta
    title "rakutentech/query-craft 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-26 23 → 2026-12-27 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fd531eef3530` · [字段定义](../../DATASET.md)*
