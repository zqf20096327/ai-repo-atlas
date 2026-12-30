# drt-hub/drt

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/drt-hub/drt) · [官网](https://drt-hub.github.io/drt-web/) · 组织维护

**数据仓库到业务工具的反向 ETL CLI：以 YAML 管理同步**

定位为数据栈的『反向链路』：从仓库读取数据激活到 Slack、HubSpot、REST API 等目的地，以 YAML 声明式配置、Git 版本化、PR 审查，采用与 dbt 相同的 DX。提供 12 种源连接器与 39 种目的地连接器，CLI 覆盖 init/plan/apply/validate/docs 等；drt plan 输出只读变更集，apply 前校验并带 max_delete_pct 等删除守卫，write_policy 支持仅填充空值。AI 部分：内置 MCP server 供 Claude/Cursor 调用 18 个工具，另提供 Claude Code 技能生成与调试同步配置；Apache 2.0，可自托管。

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

- 12 源 × 39 目的地连接器，YAML 声明式同步定义
- drt plan/apply 写前审查机制与删除百分比守卫
- 内置 MCP server（18 个工具）与 Claude Code 技能集
- plan/apply 流程可在 GitHub Actions PR 评论中落地

## 适用场景

- 把数仓中清洗好的用户属性同步回 HubSpot/Pipedrive 等 CRM
- 在 CI 流水线中以 exit code 与 JSON 输出驱动同步
- 用 Claude Code 对话生成、调试和迁移同步配置
- 向 Slack/Discord 推送仓库数据的 webhook 通知

## 场景标签

 · 领域:数据工程/数据管道

## 证据(README 行号)

> L7: dlt loads data in, dbt transforms it, and **drt** activates it back out — reverse ETL from your warehouse to the too
> L40: **LLM-native.** A built-in MCP server and Claude Code skills let AI tools author and run your syncs.

## 星数曲线

```mermaid
xychart-beta
    title "drt-hub/drt 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-14", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-12-01 37 → 2026-12-30 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `aa5a62153b63` · [字段定义](../../DATASET.md)*
