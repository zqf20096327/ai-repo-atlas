# sleepinginsummer/agent-database-cli

⭐ 40 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sleepinginsummer/agent-database-cli) · [官网](https://www.npmjs.com/package/agent-database-cli) · 个人维护 · 中文 README

**给 AI Agent 用的本地多数据库 CLI：安全查库与读元信息**

用 Rust 将 MySQL、PostgreSQL、Redis、Oracle、MongoDB 统一封装为一套本地 CLI，供 AI Agent 调用执行查询、读取表/列/keys 等元信息。通过本地 daemon 常驻连接池复用连接（Unix Socket/命名管道），具名参数顺序不限以提升 AI 调用成功率；支持按库粒度只读模式与命令黑名单，密码自动加密存储。提供本地网页可视化配置编辑器与 Skill 安装。需要 Node.js >= 20 运行 npm 分发的二进制；Oracle 默认驱动需本机另装 SQLcl 与 Java 21。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 CLI 统一连接 MySQL/PostgreSQL/Redis/Oracle/MongoDB
- daemon 常驻连接池复用，支持只读模式与命令黑名单
- 本地网页可视化配置编辑器（仅监听 127.0.0.1）
- 提供 Skill 安装命令供 AI Agent 接入

## 适用场景

- 让 AI Agent 查表结构、跑只读 SQL、看 Redis key
- 统一管理多种数据库连接并复用连接提速
- 限制 AI 只能执行安全命令，避免误删改数据

## 场景标签

 · 领域:开发者工具/数据库

## 证据(README 行号)

> L3: 给 AI 用的本地多数据库工具：自带可视化配置网页、Rust 原生驱动 + 连接池常驻提速、参数顺序不限、只读保护与命令黑名单。
> L22: `agent-database-cli` 用 Rust 把 MySQL、PostgreSQL、Redis、Oracle、MongoDB 统一封装成一套本地 CLI，专门给 AI Agent 安全、快速地查库和读元信息。
> L30: |**AI 工具调用成功率**|底层解析器已**解除具名参数顺序限制**（`--format`、`--db`、`--type`、`--limit` 放子命令前或后都行），配合清晰的 Skill，双模型（DeepSeek + Qwe

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-database-cli 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 41
    line [36, 37, 39, 40, 40]
```

2026-12-03 36 → 2027-01-02 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4ee8ff3e1477` · [字段定义](../../DATASET.md)*
