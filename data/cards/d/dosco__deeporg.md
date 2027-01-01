# dosco/deeporg

⭐ 3,267 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dosco/deeporg) · [官网](https://deeporg.io) · 个人维护

**面向企业的 AI agent，统一查询操作数据库、API、文件与代码**

DeepORG（前身为 GraphJin）是一个 AI agent，用自然语言回答问题并对企业已有系统（数据库、数仓、API、文件、源码）执行变更。机制上不为每个系统手写工具，而是给 agent 一张可搜索的连接地图，由 agent 自行生成查询；底层 GraphJin 引擎把查询编译为单条数据库查询，并按用户访问规则校验，变更默认等待批准。提供安装脚本、npm、brew、Windows 包与 Docker 镜像，内置 SQLite/PostgreSQL/MySQL/MariaDB 元数据存储，可通过 MCP 接入 Claude Code 等客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 自主生成查询，底层引擎编译为单条数据库查询
- 按访问规则校验，变更默认等待批准
- MCP 服务器接口，支持 Claude Code 客户端接入
- 同一套机制可将组织系统转为带评分的 agent 训练环境

## 适用场景

- 用自然语言直接查询公司数据库、数仓与文件
- 让 agent 在访问规则约束下对系统执行变更并审批
- 在自己的系统上对 agent 做基准测量或强化学习训练
- 从 Claude Code 中调用组织内部数据能力

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: DeepORG is an AI agent that answers questions and makes changes across the
> L41: Underneath is GraphJin, the open-source engine that compiles each query into a
> L88: claude mcp add --transport http --scope user deeporg http://127.0.0.1:8080/api/v1/mcp

## 星数曲线

```mermaid
xychart-beta
    title "dosco/deeporg 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3254 --> 3269
    line [3255, 3256, 3259, 3260, 3262, 3263, 3264, 3265, 3266, 3267, 3268, 3267, 3267]
```

2026-12-03 3,255 → 2027-01-01 3,267（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a11b20683c35` · [字段定义](../../DATASET.md)*
