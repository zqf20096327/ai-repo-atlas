# motherduckdb/motherduck-cookbook

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/motherduckdb/motherduck-cookbook) · [官网](http://motherduck.com/docs/cookbook) · 组织维护

**为 MotherDuck 用户提供的即用型示例与模板集合**

MotherDuck 官方示例集：每个示例为自包含文件夹，含可运行代码与结构化 README（YAML front matter + 固定章节），可直接运行，也可通过 MotherDuck MCP server 供 agent 读取与参数化。条目分两类：根目录的独立项目（dbt、数据摄取、应用与边缘集成、监控）与 flight-plans/ 下的单文件 Flight 模板。提供 get-starter 脚本按名称拉取单个示例，CI 发布 catalog.json 供程序化消费。使用需 MotherDuck 账号与 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 示例 README 采用 agent 技能式结构：front matter、运行命令、可调参数表、安全注意事项
- get-starter 脚本经 git sparse checkout 拉取单个示例文件夹
- CI 将 catalog.json 作为 GitHub Release 资产发布，含文件清单
- Flight 模板由 agent 适配后通过 MD_CREATE_FLIGHT/MD_RUN_FLIGHT 部署

## 适用场景

- 用 dbt/dlt 从 S3、API、Postgres 摄取数据到 MotherDuck
- 从 Cloudflare Workers/Vercel/Next.js 查询 MotherDuck
- 定时调度 Flight 刷新表并监控查询与存储指标
- 让 agent 读取模板并按用户场景适配部署

## 场景标签

`精选清单` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A cookbook of opinionated, ready-to-use examples for building with MotherDuck.
> L7: reads like an agent skill: minimal front matter for discovery, plus a body that
> L19: - **Examples** at the repo root are standalone projects: dbt projects, app and

## 星数曲线

```mermaid
xychart-beta
    title "motherduckdb/motherduck-cookbook 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-06", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 73 --> 76
    line [74, 75, 74, 75, 74, 74]
```

2026-11-24 74 → 2026-12-23 74（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `708a84aa8d81` · [字段定义](../../DATASET.md)*
