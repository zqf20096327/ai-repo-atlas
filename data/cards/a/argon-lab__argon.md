# argon-lab/argon

⭐ 187 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/argon-lab/argon) · [官网](https://argonlabs.tech) · 组织维护

**给 AI agent 提供可审查合并的 MongoDB 数据沙箱**

Argon 为每次 agent 运行创建一个从真实 MongoDB 数据分叉出的沙箱数据库，支持 Atlas（含免费 M0）与自建副本集作为数据源。底层以 Git 类模型管理文档：branch、diff、merge、undo、时间旅行查询与 pin；agent 写入的内容以变更计划形式呈现，经人工审查后回写源库或丢弃。通过 CLI、本地 Web 控制台、REST API、MCP 服务器（16 个工具）及 Python SDK/LangGraph 适配器提供接口；不支持分片集群，MCP 与 REST API 不提供回写功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次 agent 运行一个真实 MongoDB 沙箱，源数据在合并前保持不变
- agent 写入以数据 PR 形式审查、合并或丢弃
- MCP 服务器提供 16 个工具，支持 --read-only 与按工具禁用实现人在回路
- 支持 Atlas M0/M10 与在线导入（2.6.0 起默认可用）

## 适用场景

- 让 agent 操作数据库副本而源数据不被直接改动
- 审查并按计划回写 agent 对生产数据的变更
- 用时间旅行与 undo 恢复被 agent 写坏的数据状态

## 场景标签

 · 领域:开发者工具/数据库/Agent 基础设施

## 证据(README 行号)

> L15: **Give every agent run its own real MongoDB database, forked from your data.
> L187: claude mcp add argon -- argon mcp        # 16 tools: sandbox, diff, merge, undo, pins
> L216: The full agent workflow: docs/AGENTS.md.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `edb7f8c5944d` · [字段定义](../../DATASET.md)*
