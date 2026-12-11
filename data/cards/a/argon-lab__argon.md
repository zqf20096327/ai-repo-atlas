# argon-lab/argon

⭐ 183 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/argon-lab/argon) · [官网](https://argonlabs.tech) · 组织维护

**为 AI agent 提供可分支、可合并的 MongoDB 沙盒数据库**

以 Go 编写的 MongoDB 沙盒工具：每次 agent 运行可从本地副本集或 MongoDB Atlas（含免费 M0）fork 出真实数据库沙盒，agent 通过任意驱动读写，产生的写入以 diff 形式记录为历史，可按数据 pull request 评审、合并、撤销或丢弃。底层实现类似 Git 的分支/diff/merge/time travel/pin 机制。提供 CLI、本地 Web console、MCP server（14 个工具）、REST API 及 Python SDK 与 LangGraph adapter；不支持 sharded 集群。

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

- 每次 agent 运行 fork 出真实 MongoDB 沙盒，支持 pymongo/mongoose/mongosh/事务
- agent 写入转为 diff，可评审、合并、撤销或丢弃，源数据合并前不变
- MCP server 暴露 14 个工具，可禁用工具或只读以保留人工审核
- 类 Git 机制：branch/diff/merge/time-travel/undo/pin

## 适用场景

- 让 agent 在沙盒数据库中试写，合并前人工评审变更
- 对 MongoDB Atlas 上的数据做安全实验与回滚
- 通过 MCP 把数据库沙盒接入 Claude 等 agent 工作流
- 用 time-travel 查询和 pin 保护历史数据状态

## 场景标签

 · 领域:开发工具/AI agent 基础设施

## 证据(README 行号)

> L15: **Give every agent run its own real MongoDB database, forked from your data.
> L187: claude mcp add argon -- argon mcp        # 14 tools: sandbox, diff, merge, undo, pins
> L189: python3 -m pip install 'argon-agents[langgraph]==0.4.1'

## 星数曲线

```mermaid
xychart-beta
    title "argon-lab/argon 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-11"]
    y-axis "stars" 176 --> 184
    line [177, 178, 179, 180, 181, 182, 183, 183]
```

2026-11-12 177 → 2026-12-11 183（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6d1788e39567` · [字段定义](../../DATASET.md)*
