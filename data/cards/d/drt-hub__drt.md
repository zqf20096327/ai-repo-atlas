# drt-hub/drt

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/drt-hub/drt) · [官网](https://drt-hub.github.io/drt-web/) · 组织维护

**面向代码优先数据栈的反向 ETL：从数仓激活数据到业务工具**

定位为数据栈的第三段（dlt 加载、dbt 转换、drt 激活），以 YAML 声明式定义数据同步，从数仓/数据库读取数据写回 Slack、HubSpot 等 SaaS 工具，全部在用户自有仓库与运行环境中执行，无托管中介。关键机制：drt plan 只读预览变更集、drt apply 校验后写入、max_delete_pct 删除护栏、fill_empty 写入策略。提供 CLI、MCP 服务器与 Claude Code 技能；Apache 2.0 开源，核心边界见 OPEN_CORE.md；plan 需目标端可回读，目前限于 SQL 数据库与数仓。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- drt plan / drt apply 的先审后写机制与删除护栏
- 内置 MCP 服务器（18 个工具）可接入 Claude、Cursor 等客户端
- 13 个数据源、39 个目标端连接器，pip extras 按需安装
- 提供 Claude Code 技能生成同步 YAML、调试与从其他工具迁移

## 适用场景

- 把数仓中算好的字段回填到 CRM 等业务系统
- 用 GitHub Actions/Dagster 调度数据激活流水线
- 在 PR 中评审同步计划后再应用到生产
- 让 AI 工具通过 MCP 代为运行和检查同步

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: dlt loads data in, dbt transforms it, and **drt** activates it back out — reverse ETL from your warehouse to the too
> L40: **LLM-native.** A built-in MCP server and Claude Code skills let AI tools author and run your syncs.
> L42: **Free and open source.** Every connector, the CLI, the MCP server, and the sync engine — Apache 2.0, self-hosted, 

## 星数曲线

```mermaid
xychart-beta
    title "drt-hub/drt 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-12-04 37 → 2027-01-02 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2d8e471a9dba` · [字段定义](../../DATASET.md)*
