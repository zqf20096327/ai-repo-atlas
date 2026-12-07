# motherduckdb/motherduck-cookbook

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/motherduckdb/motherduck-cookbook) · [官网](http://motherduck.com/docs/cookbook) · 组织维护

**给 MotherDuck 用户提供可直接运行的示例项目集**

MotherDuck 官方示例集（cookbook），包含两类条目：仓库根目录的独立示例项目（dbt 转换、数据摄取、应用/边缘集成、可观测性等）与 flight-plans/ 下的单文件 Flight 模板。每个示例为自包含文件夹，README 采用带 YAML front matter 的固定结构（工作原理、运行命令、安全注意事项等），可通过 get-starter 脚本拉取单个示例，也可经 MotherDuck MCP server 供 agent 读取。运行多数示例需要 MotherDuck 账号与 token。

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

- 示例带结构化 front matter 与统一章节，供 agent 与人类阅读
- get-starter 脚本用 git sparse checkout 拉取单个示例
- CI 发布 catalog.json，含每个示例的文件清单与元数据
- 示例覆盖 dbt、dlt、Cloudflare Workers、Vercel、Grafana 等集成

## 适用场景

- 按场景找 MotherDuck 数据摄取、转换、可视化的可运行起点
- 让 agent 读取示例并通过 Flight 模板适配部署
- 搭建 MotherDuck 的监控与可观测性仪表板

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: A cookbook of opinionated, ready-to-use examples for building with MotherDuck.
> L90: Every example README starts with YAML front matter holding these nine keys,
> L213: - **MotherDuck account** - sign up (free tier available)

## 星数曲线

```mermaid
xychart-beta
    title "motherduckdb/motherduck-cookbook 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-25", "2026-12-06", "2026-12-07"]
    y-axis "stars" 71 --> 76
    line [72, 73, 74, 75, 74, 74]
```

2026-11-07 72 → 2026-12-07 74（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2b252d4c13f6` · [字段定义](../../DATASET.md)*
