# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**面向 Elixir 开发者的持久化本地代码智能守护进程，为 AI 助手提供上下文**

以 Elixir/OTP 编写的常驻后台守护进程，对 Phoenix/OTP 代码库做 AST 级静态分析、构建属性图、通过分布式 Erlang 做运行时 BEAM 内省，并提供语义搜索；所有结果经 80+ 个 REST 端点与 MCP 服务器（75 个工具）暴露给 LLM 客户端。自身不调用 LLM、不编辑源码、不自主运行，仅提供结构化数据。状态经 CubDB 持久化实现重启免重扫，并为单用户、单主机设计，无团队认证。预 1.0 阶段，API 可能跨版本变动。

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

- AST 级代码智能与属性图查询（依赖图、影响面、耦合度、死代码检测）
- 经分布式 Erlang 连接运行中 BEAM 节点做运行时内省
- REST API（82 端点）与 MCP 集成（75 个工具）两种接入方式
- CubDB 持久化与增量重扫，重启无需重建索引

## 适用场景

- 让 AI 编码助手跨会话保留 50k+ 行 Elixir 项目的上下文
- 为 LLM 客户端提供代码库的依赖图与影响面分析工具
- 在 Phoenix/OTP 项目中做耦合度、死代码与 OTP 进程风险分析
- 通过 Phoenix LiveView 监控面板查看项目图与运行时状态

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L9: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived background
> L82: Set `GIULIA_MCP_KEY` in your env / compose before starting; the MCP server only loads if it's set. Once wired, your

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 74, 74]
```

2026-11-22 73 → 2026-12-21 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f4a3c11a476c` · [字段定义](../../DATASET.md)*
