# argon-lab/argon

⭐ 187 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/argon-lab/argon) · [官网](https://argonlabs.tech) · 组织维护

**为 AI agent 提供可审查合并的 MongoDB 数据沙箱**

Go 编写的 CLI 工具：每次 agent 运行可从一个 MongoDB 数据源（本地副本集或 Atlas，含免费 M0）fork 出真实数据库沙箱，agent 通过任意驱动写入，产生的变更为可审查的 diff，可按数据 pull request 合并、撤销或丢弃；底层实现 Git 式的 branch/diff/merge/time-travel/pin，依赖用户自备的 MongoDB 副本集，不支持分片集群。提供 MCP server（16 个工具）、REST API、本地 web 控制台及 Python SDK 与 LangGraph 适配器，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次 agent 运行 fork 一个真实 MongoDB 沙箱，源数据在合并前不变
- agent 写入变为 diff，可审查、按计划合并（write-back 带字节级校验）、撤销或丢弃
- Git 式分支/时间旅行/undo/pin，保留期内的历史可查询
- MCP server 提供 16 个工具，支持 --read-only 与禁用个别工具的人审模式

## 适用场景

- 让 AI agent 在隔离沙箱中安全操作生产数据库副本
- 以数据 pull request 流程审查 agent 修改后再写回 Atlas
- 需要数据库级分支、时间旅行查询与撤销的开发工作流

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L15: **Give every agent run its own real MongoDB database, forked from your data.
> L187: claude mcp add argon -- argon mcp        # 16 tools: sandbox, diff, merge, undo, pins

## 星数曲线

```mermaid
xychart-beta
    title "argon-lab/argon 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 179 --> 188
    line [180, 181, 182, 183, 185, 186, 187, 187]
```

2026-12-01 180 → 2026-12-30 187（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `10385cdb29be` · [字段定义](../../DATASET.md)*
