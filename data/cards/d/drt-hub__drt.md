# drt-hub/drt

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/drt-hub/drt) · [官网](https://drt-hub.github.io/drt-web/) · 组织维护

**代码优先数据栈的反向 ETL CLI：仓库数据回写业务工具**

定位为数据栈的反向链路：dlt 负责加载、dbt 负责转换、drt 负责把数仓数据激活到 Slack、HubSpot、REST API 等目的地，同步以 YAML 定义并纳入 Git 与 PR 评审。核心机制包括 plan/apply 评审流（写入前展示变更、delete 守卫、fill_empty 写入策略）、列契约、Dagster/Airflow 等调度集成。内置 MCP 服务器与 Claude Code 技能用于生成和运行同步；同步引擎、CLI 与连接器为 Apache 2.0 开源，边界见 OPEN_CORE.md。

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

- YAML 声明式同步，drt plan/drt apply 评审式写入与删除守卫
- 内置 MCP 服务器，可接入 Claude/Cursor 等 MCP 客户端运行与校验同步
- 提供 Claude Code 官方技能（生成 YAML、调试、从 Census 迁移）
- 17 个数据源连接器与 39 个目的地连接器，经 PyPI extras 安装

## 适用场景

- 把数仓中的模型结果回写到 CRM/营销/SaaS 工具
- 在 GitHub Actions 或 Dagster 中以 CI 方式定时运行同步
- 让 AI 助手通过 MCP 工具生成、校验和执行同步配置

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: dlt loads data in, dbt transforms it, and **drt** activates it back out — reverse ETL from your warehouse to the too
> L40: **LLM-native.** A built-in MCP server and Claude Code skills let AI tools author and run your syncs.
> L42: **Free and open source.** Every connector, the CLI, the MCP server, and the sync engine — Apache 2.0, self-hosted, 

## 星数曲线

```mermaid
xychart-beta
    title "drt-hub/drt 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-14", "2026-12-21"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-22 37 → 2026-12-21 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9dcb5f119753` · [字段定义](../../DATASET.md)*
