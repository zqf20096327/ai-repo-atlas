# ontomato-ai/OntoPlato

⭐ 59 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ontomato-ai/OntoPlato) · [官网](https://github.com/ontomato-ai/OntoPlato/blob/develop/README.md#branches-and-releases) · 组织维护 · 中文 README

**企业本体与 Agent 平台：统一业务语义与权限治理**

基于已有数据源定义对象、指标、动作与访问策略的企业本体（语义层）与 Agent 平台，让人员、Agent 和应用共享同一套业务含义与权限。运行时由 gateway、workbench、data-engine、agent-runtime 及可选 praxis 工作流服务组成，通过 Docker Compose 单主机部署（PostgreSQL 18 + pgvector）。数据检索 Agent 提交 DSL/Python 配方进行正式重跑，产出数据集与执行回执供核查；行/列级权限在服务端集中执行。使用前必须配置模型服务，模型调用可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本体层集中管理对象、指标、动作与访问策略，供人/Agent/应用复用
- 数据检索 Agent 正式重跑产出执行回执，可核查来源与计算口径
- 域隔离与行/列数据权限在服务端集中强制，外部接口遵循同一规则
- 通过技能、SDK、插件与 MCP 扩展，提供关系/文档/搜索/图数据库适配器

## 适用场景

- 让 Agent 在企业数据上回答问题并执行受控动作，同时遵守权限
- 统一管理业务指标定义，避免在多个入口重复实现
- 对 Agent 产出做来源与计算过程的追溯核查
- 在聊天、仪表盘和应用中复用本体与业务能力

## 场景标签

`知识图谱` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L19: **OntoPlato** is an open-source enterprise ontology (semantic layer) and agent platform. It organizes business obje
> L53: |Queries and metrics|Natural-language queries, formal datasets, metric reuse and candidate review|Query and metrics
> L71: |`agent-runtime`|Agent execution, isolated sandbox, model calls, sessions and file artifacts|

## 星数曲线

```mermaid
xychart-beta
    title "ontomato-ai/OntoPlato 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 63
    line [10, 13, 15, 16, 22, 33, 35, 36, 37, 38, 40, 41, 42, 43, 44, 46, 47, 50, 51, 52, 53, 57, 59]
```

2026-12-03 10 → 2027-01-01 59（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a06be9056b4a` · [字段定义](../../DATASET.md)*
