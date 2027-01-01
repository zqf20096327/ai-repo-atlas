# wippyai/runtime

⭐ 19 · Go · MPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/wippyai/runtime) · [官网](https://wippy.ai/) · 组织维护

**开源 AI 代理与应用运行时：以 Lua 和 WASM actor 构建应用**

Wippy 是一个 actor 模型运行时，用于构建复杂应用与 agent 系统，免去自行组装多套基础设施。内置持久化工作流、队列、调度、缓存、向量搜索与集群能力；代码以带类型检查的 Lua 编写，以隔离、受监督的进程运行，通过消息传递通信且无共享状态；进程按授予的能力沙箱化，变更版本化可回滚，可经 MCP 由 AI agent 在运行时更新而无需重新部署。当前为 Go 实现，作者声明属过渡版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置持久化工作流、队列、调度、向量搜索与集群，无需外部拼装服务
- Lua 进程隔离 + 消息传递，可按能力沙箱授权
- 支持应用在运行时更新（含经 MCP 由 AI agent 更新），无需重新部署
- 提供 Raft/SWIM 集群模式、分布式锁与进程组

## 适用场景

- 构建多 agent 系统而无需自建队列、调度与缓存等基础设施
- 在自有基础设施上运行数据不出域的 agent 应用
- 需要进程隔离、故障恢复与版本回滚的后端服务开发

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Wippy is an open-source, actor-model runtime for building complex applications and agent systems - without the stac
> L18: Durable workflows, queues, scheduling, caching, vector search, and clustering are part of the runtime, so the accid

## 星数曲线

```mermaid
xychart-beta
    title "wippyai/runtime 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-17", "2026-12-22", "2027-01-01"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-12-03 16 → 2027-01-01 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f833e7acf0c3` · [字段定义](../../DATASET.md)*
