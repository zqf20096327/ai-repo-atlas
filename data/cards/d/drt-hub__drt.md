# drt-hub/drt

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/drt-hub/drt) · [官网](https://drt-hub.github.io/drt-web/) · 组织维护

**面向 code-first 数据栈的反向 ETL：仓库数据写回业务工具**

将数据仓库中的数据激活回业务工具（Slack、HubSpot、CRM 等）的反向 ETL 命令行工具：同步以 YAML 声明并版本化在用户自己的仓库中，数据从仓库直达目的地，不经托管中转。与 dbt 工作流衔接，提供 dlt 加载→dbt 转换→drt 激活的定位；`drt plan`/`drt apply` 支持写入前审查与变更守卫（如 max_delete_pct）。提供 16 类源连接器与 38 类目的地连接器、MCP server、Claude Code skills 及 Dagster/Airflow 等调度集成，Apache 2.0 自托管，边界见 OPEN_CORE.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明式同步，版本化在 Git，drt plan/drt apply 写前审查与删除守卫
- 内置 MCP server（18 个工具）与 Claude Code skills（6 个命令）
- 13 种源连接器、38 种目的地连接器，write_policy: fill_empty 等写入策略
- 可从 dbt manifest.json 或 Apache Ossie 语义模型脚手架生成同步文件

## 适用场景

- 把数仓中算好的字段回填到 HubSpot/Pipedrive 等 CRM 空缺字段
- 把数据同步到 Slack/Discord/Google Sheets 供业务团队使用
- 在 GitHub Actions/Dagster 中以 CI 方式调度与审查数据同步
- 通过 Claude/Cursor 等 MCP 客户端管理同步的运行与排错

## 场景标签

 · 领域:数据工程/反向 ETL

## 证据(README 行号)

> L7: dlt loads data in, dbt transforms it, and **drt** activates it back out — reverse ETL from your warehouse to the too
> L40: **LLM-native.** A built-in MCP server and Claude Code skills let AI tools author and run your syncs.

## 星数曲线

```mermaid
xychart-beta
    title "drt-hub/drt 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-12-11"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-12 36 → 2026-12-11 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c7c2b74da40f` · [字段定义](../../DATASET.md)*
