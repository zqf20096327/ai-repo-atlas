# thatsme/giulia

⭐ 74 · Elixir · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/thatsme/giulia) · 个人维护

**为 Elixir 开发者的 AI 助手提供持久化代码上下文的本地守护进程**

以 Elixir/OTP 构建的常驻后台守护进程，扫描项目生成 AST 索引、属性图与嵌入，通过 80+ 端点的 REST API 和 MCP 集成对外提供数据；自身不调用 LLM、不编辑代码、不自主运行，推理由外部 LLM 客户端完成。支持多项目隔离、CubDB 持久化免冷启动、分布式 Erlang 运行时内省，以及接入 Credo/Dialyzer/Sobelow/ExCoveralls 等外部工具结果。当前为 pre-1.0，单用户单主机，API 可能在次版本间变更。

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

- AST 级代码智能与属性图查询，毫秒级响应
- MCP 集成使 LLM 客户端可将 82 个端点作为 75 个工具调用
- CubDB 持久化与 Merkle 树完整性校验，重启免重新扫描
- Phoenix LiveView 监控界面，含图、运行时、存储与配置页

## 适用场景

- 让 AI 编程助手跨会话保留 Elixir 项目的代码上下文
- 分析 Phoenix/OTP 代码库的依赖图、耦合度与死代码
- 连接运行中的 BEAM 节点做运行时性能观测

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: > **Giulia is the eyes, not the brain.** It analyzes your codebase and serves structured data over REST and MCP. You
> L9: Giulia is a persistent, local-first code intelligence daemon built in Elixir/OTP. It runs as a long-lived background
> L13: Solo Elixir developers and consultants working on real-world Phoenix / OTP codebases who want their AI assistant to

## 星数曲线

```mermaid
xychart-beta
    title "thatsme/giulia 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-15", "2026-12-18", "2026-12-24"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 74, 74]
```

2026-11-25 73 → 2026-12-24 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2e66299ad65d` · [字段定义](../../DATASET.md)*
