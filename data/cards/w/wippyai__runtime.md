# wippyai/runtime

⭐ 19 · Go · MPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wippyai/runtime) · [官网](https://wippy.ai/) · 组织维护

**面向开发者的 AI agent 与应用开源 actor 运行时**

基于 Lua 与 WASM actor 的开源运行时，用于构建复杂应用与 agent 系统。内置持久化工作流、队列、调度、缓存、向量搜索（SQLite/Postgres）与集群（Raft/SWIM）；进程以沙箱化 Lua 编写，通过消息传递通信，支持监督树、版本化组件注册表与回滚。应用可由团队或经 MCP 的 AI agent 在运行时更新而无需重新部署。安装方式为克隆源码后用 Go 编译，需 Go 1.27.4+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Erlang 风格监督树与消息传递的进程系统
- 版本化组件注册表：热更新、事务更新与任意版本回滚
- SQLite/Postgres 向量搜索支持 embeddings 与 RAG
- 集群模式：Raft 共识、SWIM 成员管理、分布式锁

## 适用场景

- 构建多 agent 系统而无需拼装多套基础设施
- 需要持久化工作流、队列与调度引用用
- 运行时热更新组件并支持版本回滚
- 跨节点部署分布式应用与集群通信

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Wippy is an open-source, actor-model runtime for building complex applications and agent systems - without the stac
> L17: Each process is sandboxed to the capabilities you grant it, your data stays on infrastructure you own, and every ch

## 星数曲线

```mermaid
xychart-beta
    title "wippyai/runtime 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-24 15 → 2026-12-23 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f08355e70d15` · [字段定义](../../DATASET.md)*
