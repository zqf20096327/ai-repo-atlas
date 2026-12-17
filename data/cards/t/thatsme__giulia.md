# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**面向 Elixir 开发者的常驻代码智能守护进程，为 AI 助手提供持久上下文**

以 Elixir/OTP 编写的本地常驻守护进程，对 Phoenix/OTP 代码库做 AST 级解析、属性图构建、BEAM 运行时内省与语义搜索，通过 93 个 REST 端点和原生 MCP 服务器（80 个工具）向 LLM 客户端提供只读结构化数据；自身不调用 LLM、不修改源码。状态经 ETS/CubDB/ArcadeDB 三层存储持久化，重启免重建索引。单用户单主机设计，无团队鉴权；早期内置的本地推理层已废弃，将于 v0.4.0 移除。Docker Compose 部署，需约 7 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AST 级静态分析：依赖图、爆炸半径、耦合热图、死代码检测
- 通过分布式 Erlang 连接运行中 BEAM 节点做运行时内省
- 三层存储（ETS/CubDB/ArcadeDB）跨会话持久化并支持增量重扫
- 原生 MCP 服务器暴露 80 个只读工具，LLM 客户端可直接接入

## 适用场景

- 让 AI 编码助手跨会话保留 Elixir 项目的代码上下文
- 查询模块爆炸半径与耦合度再决定重构范围
- 在图浏览器里可视化依赖拓扑与高风险模块
- 把 Credo/Dialyzer 告警挂载到图顶点做综合研判

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L13: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived backgroun

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-15", "2026-12-17"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 75]
```

2026-11-18 73 → 2026-12-17 75（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d116fa04c828` · [字段定义](../../DATASET.md)*
